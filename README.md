# oasis-claw

Vanilla [openclaw](https://github.com/openclaw/openclaw) is a capable AI gateway, but it ships without answers to four production concerns: **what happens when the model is manipulated**, **where credentials go when the user pastes them**, **how you audit what the agent actually did**, and **what stops a malicious skill from the registry running before you ever look at it**. oasis-claw is a thin plugin layer that fills exactly those gaps — no fork of the openclaw source, and 18 extensions under `extensions/` on top of the standard plugin SDK. The security and observability extensions are `prompt-injection-reporting`, `secrets-vault`, `approval-gate`, `session-history`, `clawhub-skill-audit`, `oasis-reviewer` (tool-call reviewer) and `operating-system-sandbox` (withholds gitignored and secret-shaped file contents from tool results). The other extensions supply capability: shared state (`dot-swarm`), voice (`oasis-voice`, `oasis-voice-control`), LLM routing (`model-switcher`, `genconfig`), headless browser (`browser`), web search (`oasis-brave-search`, plugin id `brave`), local embeddings (`oasis-semantics`), file search (`oasis-find`), inter-bot mail (`oasis-reach`), and the session lifecycle (`sleep-cycle` — waking summary after the daily session reset, and the `sleep_deep` tool for a manual reset). Private long-term memory is the bundled upstream `memory-core` plugin, enabled and configured (not forked) with nightly dreaming consolidation on by default. Anything we vendor in from upstream (currently just `browser`) is pinned, audited, and refresh-gated — see [AUDIT_LOG.md](./AUDIT_LOG.md).

## Concepts — the mental model

New to this repo? Read this section first. Everything below assumes it.

**Gateway.** One long-running process per bot. It owns the model connection, the
channels, the plugins, and the session state. Nothing talks to the model
directly — everything goes through the gateway. When a bot "is down", this is
what is down.

**Bot (agent).** An identity: a name, a workspace, a model, a set of channels,
and a policy. Each bot in this fleet is one container running its own gateway.
Bots share the runtime *image* but never share state.

**Channel.** How a human reaches a bot — Telegram, Microsoft Teams, a terminal,
the browser Control UI. A bot can have several at once. Channels are pluggable;
`openclaw channels list --all` shows what is installable.

**Session.** One conversation thread, keyed by name (`main` by default). Sessions
carry history and compact themselves when they approach the context ceiling.

**Workspace.** The bot's own files at `~/.openclaw/workspace` inside its
container. `IDENTITY.md` and `SOUL.md` define who it is; `.swarm/` holds
coordination state it manages itself.

**Plugin (extension).** A capability, loaded at boot. The 18 in this repo are
in `extensions/`, and the section "Plugins" below describes them. A plugin's agent tools are silently uncallable unless
they are also declared in the manifest's `contracts.tools` — a real and
easy-to-miss trap.

**Sidecar.** A separate container the bot depends on: `oasis-voice` (speech),
`oasis-semantics` (embeddings), `oasis-egress-proxy` (the only way out to the
internet). Sidecars are reached by container name over a private network.

**Reviewer.** The gate between the agent deciding to run something and it
actually running. Layer 1 is deterministic regex; Layer 2 is a model judging the
call against a written constitution. Verdicts are allow, deny, or escalate —
where escalate means a human is asked and a timeout means no. The reviewer is the
`oasis-reviewer` extension. `OASIS_REVIEWER_MODE` sets the reviewer mode:
`shadow` (the default, audit only) or `enforce`. `OASIS_REVIEWER_L2` sets the
Layer 2 mode: `off` (the default), `shadow`, or `enforce`.

**Role file.** `role.yaml`, the declarative per-bot policy: which commands are
allowed, which hosts are reachable, which directories are mounted.

### How one message flows

```
  you ──▶ channel ──▶ gateway ──▶ agent turn ──▶ model (via provider)
                          │                          │
                          │                          ▼
                          │                    wants a tool
                          │                          │
                          │                          ▼
                          │                     REVIEWER ──▶ deny
                          │                          │        escalate ──▶ you approve
                          │                          ▼ allow
                          │                     tool runs
                          ▼                          │
  you ◀── reply ◀─────────┴──────────────────────────┘
```

Every step above is logged. That is the point of the security layer: the
transcript exists whatever the model claims it did.

## What this adds over vanilla openclaw

| Gap in vanilla openclaw | oasis-claw plugin | What it does |
|---|---|---|
| No agent-side injection reporting | `prompt-injection-reporting` | Agent calls `report_injection` when it detects manipulation; signed JSONL entry + Telegram operator alert |
| Credentials land in plaintext in LLM context | `secrets-vault` | AES-256-GCM at-rest vault; agent gets an opaque handle, not plaintext; redaction hook strips secrets before any JSONL write |
| Sensitive actions execute without human sign-off | `approval-gate` | `forward_captcha` tool routes CAPTCHA images through Telegram and returns the operator's typed solution; API approval policy hooks for HTTP requests |
| No immutable session transcript | `session-history` | Append-only JSONL at `session_start`, `session_end`, `llm_input`, `llm_output`, `before_tool_call`, and `after_tool_call` events; sandbox invariant tests verify the writer never escapes its `logDir` |
| Agent loses all context on session reset | `dot-swarm` | Shared `.swarm/` stigmergy: injects a size and staleness status line for `state.md` + `queue.md` (not their content) into every session's memory section via `registerMemoryPromptSupplement`, provides the `swarm_read` + `compact` tools, and registers the `swarm-compact` CompactionProvider so context-ceiling compaction resumes from the agent's own handoff note |
| Memory never consolidates — agent forgets recent work | `memory-core` (bundled, configured) | Vanilla openclaw ships `memory-core` with `dreaming` off; oasis-claw enables it by default — a nightly light→REM→deep sweep promotes recent recalls into durable `MEMORY.md` and writes a Dream Diary |
| Clawhub skills install with zero security review | `clawhub-skill-audit` | Auto-fires an Opus 4.7 audit on every newly installed skill (SKILL.md + bundled scripts), writes an immutable JSON trail, and optionally quarantines `block`-verdict skills before they're loaded by an agent |
| LLM provider is hardcoded per session | `model-switcher` | `switch_model`, `current_model` and `list_model_tiers` agent tools + `/setmodel` slash command for hot-swapping the active model without a recreate; optional `allowedProviders` lock-down (env `OASIS_MODEL_SWITCHER_ALLOWED_PROVIDERS`) |
| No native voice (TTS / streaming STT) | `oasis-voice` | Registers as openclaw `SpeechProvider` + `RealtimeTranscriptionProvider` + media-understanding provider; lite tier is Piper TTS + Moonshine STT, runnable on a laptop CPU |
| No headless browser tool — vendored from upstream | `browser` | Chromium via Playwright with control-auth, SSRF guards, and `evaluateEnabled` forced off-by-default at our config layer; pinned + audited per [AUDIT_LOG.md](./AUDIT_LOG.md) |

### Security

openclaw's upstream `external-content.ts` runs regex patterns on inbound content passively. `prompt-injection-reporting` adds the complementary agent-side layer: when the model recognises an attempt, it calls `report_injection`, which writes a tamper-evident signed entry to the attack log and fires an operator alert. Both layers run simultaneously — they target different failure modes.

`secrets-vault` ensures the gateway is never an accidental credential exfiltration path. Plaintext never appears in tool-call history, JSONL transcripts, or memory supplements. The only path to re-materialization is through tool calls that explicitly request the secret, scoped to the plugin's stateDir.

`clawhub-skill-audit` closes the supply-chain gap. Every newly installed skill in the workspace is fed to Opus 4.7 via a forced-tool-use call and graded against a concrete catalogue of malicious patterns: prompt-injection in SKILL.md, credential exfiltration, exfil over curl/webhooks, persistence backdoors, supply-chain `curl|sh`, sandbox-evasion, and explicit attempts to disable other oasis-claw plugins. Verdicts are `pass` / `warn` / `block`; `block` can optionally move the skill to a quarantine directory. The audit trail is one immutable JSON file per skill at `~/.openclaw/logs/skill-audits/YYYY/MM/DD/<auditId>.json`.

### Explainability

Every LLM input, output, and tool call is written to an append-only JSONL file by `session-history`. This is structural transparency: the transcript exists regardless of what the model says it did or didn't do.

### Auditability

`dot-swarm` makes cross-session coordination state observable. `.swarm/state.md` and `.swarm/queue.md` are human-readable files you can inspect, diff, and version-control. The agent reads and writes them via structured tools (`swarm_read`, `compact`) — there is no hidden state. Combined with `session-history`'s JSONL transcripts and `memory-core`'s durable `MEMORY.md`, you have a full audit trail: what the agent knew (memory supplement + memory-core recall), what it did (tool calls + transcript), and what it decided to carry forward (compact handoff note).

---

## Running the fleet: Docker, Podman, or Colima

The runtime image copies all 18 extension directories in at build time. At boot, `scripts/runtime-entrypoint.sh` links 16 of them with `openclaw plugins install --link`. The image build bundles `operating-system-sandbox` into the openclaw install instead. The entrypoint does not link `genconfig`. Credentials come from `.env`. The build also pulls in pinned Chromium + Playwright via the `browser` plugin (~400MB on top of bookworm-slim). See [AUDIT_LOG.md](./AUDIT_LOG.md) for the per-plugin audit verdicts that gate every release.

```sh
cp .env.example .env
# Fill in ANTHROPIC_API_KEY (or another provider — see below),
# OASIS_TELEGRAM_BOT_TOKEN, OASIS_TELEGRAM_CHAT_ID

make rebuild        # first boot: builds image, starts the oasis-claw-runtime container
make healthz        # → {"ok":true}
make logs           # tail gateway logs
make smoke          # plugin registration smoke test (mock API, no live LLM)
```

### Container engines

The fleet runs on Docker, Podman, or Colima. [`scripts/container-engine.mk`](scripts/container-engine.mk) is the one place that decides which, and every `make` target agrees with it. The compose files are engine-neutral, so nothing else changes.

| Host | Engine | Starting the daemon |
|---|---|---|
| Linux | rootless `podman`, or `docker` | already running as a service |
| macOS, Apple Silicon | `podman`, or `docker` via Colima | `podman machine start` / `colima start` |
| macOS, Intel | `docker` via Colima | `colima start … --vm-type qemu --mount-type 9p` |

```sh
make engine                 # what this host resolved, and whether the daemon answers
make ENGINE=podman up       # override for one run
```

**Colima** gives macOS a `dockerd` without Docker Desktop. It is a Lima virtual machine running the daemon, driven by the ordinary `docker` CLI — so `ENGINE` stays `docker` and no compose file changes:

```sh
brew install colima docker docker-compose
colima start --cpu 4 --memory 6 --disk 60
```

On an **Intel** Mac add `--vm-type qemu --mount-type 9p`; the `vz` backend and virtiofs are Apple Silicon features. Podman is not an alternative there — Podman 6.0 (July 2026) dropped Intel Mac support and Homebrew ships the 6.x line, so `brew install podman` fails with an arm64 requirement. `make engine` prints the correct start command for the host it runs on.

**Licences**, since that is usually what picks the engine. Docker Desktop is the licensed product: commercial use needs a paid subscription above a company-size threshold. Nothing else here does. The `docker` CLI and `dockerd` are Apache-2.0, Compose v2 is Apache-2.0, Podman is Apache-2.0, and Colima is MIT.

**Bind mounts** need attention on both non-Docker paths, for different reasons: rootless Podman maps the host user to container UID 0 (`PODMAN_KEEPID` fixes it), and Colima crosses a virtual machine boundary (adjust the UID on the service or the mount). Both have the same symptom — the container starts, and only the first write fails. Prove the fix with a real write into the mount; an `inspect` field will lie to you. See the header of `container-engine.mk` for the detail.

### Running behind a corporate proxy

Three things bite in a locked-down environment. All three are measured here, not assumed.

**TLS interception.** A re-signing proxy makes every external host present a corporate-issued certificate. The runtime image trusts the Mozilla bundle, so the symptom is every model call failing with `CERTIFICATE_VERIFY_FAILED: unable to get local issuer certificate` — *after* the container starts, reports healthy, and passes every other check. Export the host's own corporate root to a PEM, mount it read-only, and point both runtimes at it:

```yaml
environment:
  SSL_CERT_FILE: /etc/ssl/corp/corp-ca.crt       # python, curl, anything on OpenSSL
  NODE_EXTRA_CA_CERTS: /etc/ssl/corp/corp-ca.crt # node keeps its own store
volumes:
  - ./corp-ca.crt:/etc/ssl/corp/corp-ca.crt:ro
```

Both variables **add** trust rather than replacing it. Measured in this image: OpenSSL consults `SSL_CERT_FILE` *and* the hashed system directory, so a corporate-roots-only file leaves the Mozilla roots in place — pointing only `SSL_CERT_FILE` at an empty file still validates a public host, and only pointing `SSL_CERT_DIR` away as well reproduces the failure. `NODE_EXTRA_CA_CERTS` is additive by design. An empty file is inert, so this wiring is safe to leave in place unconditionally.

This changes only whether certificates validate. It does not widen reach — an egress allowlist still decides which hosts are reachable.

**`read_only: true` and package caches.** The compose files run containers with a read-only rootfs and a small tmpfs. `~/.npm` therefore does not exist and cannot be created, so `npm install` fails before it reaches the network — and `pip`'s cache competes for a tmpfs sized for temp files, not downloads. Redirect both onto a writable bind mount instead of enlarging the tmpfs, which costs VM memory and is lost on restart:

```yaml
environment:
  PIP_CACHE_DIR: /work/.cache/pip
  npm_config_cache: /work/.cache/npm
```

**A fresh named volume is owned by root.** An image that sets a non-root `USER` cannot write one on first use. Seeding a volume — model weights, a state directory — needs `--user 0` explicitly:

```sh
gunzip -c weights.tar.gz | $CONTAINER run --rm -i --user 0 --entrypoint sh \
  -v my_weights:/w oasis-claw-runtime:local -c 'tar -C /w -xf - && chmod -R a+rX /w'
```

Streaming over stdin, rather than bind-mounting the source directory, also removes any dependency on the host path being visible inside the VM.

### Make targets

| Target | What it does | When to use |
|---|---|---|
| `make engine` | Print the resolved engine, compose front end, VM, and daemon state | Before a first run, or when a container command fails |
| `make restart` | Restart gateway process | After `openclaw config set` changes |
| `make recreate` | Recreate container | After `.env` changes (creds, cortex swap) |
| `make rebuild` | Rebuild image + recreate | After Dockerfile or entrypoint changes |
| `make smoke` | Plugin smoke test | After plugin code changes |
| `make token` | Print gateway auth token | Needed for direct API calls |
| `make healthz` | Authenticated healthz probe | Verify gateway is up |
| `make assets-list` | Per-bot avatar inventory (size, dims, hash) | Checking which face each bot wears |
| `make assets-set BOT=x AVATAR=f.png` | Swap a bot's avatar + reload | Giving a bot a new face (add `RELOAD=0` to defer) |
| `make assets-show BOT=x` | Open a bot's current avatar | Eyeballing before/after a swap |

The root `Makefile` controls the `openclaw` service in `docker-compose.runtime.yml` (container `oasis-claw-runtime`). `make help` lists every target with its description.

### Managing bot avatars

Each bot's face is an image under `workspace/avatars/`, referenced from the
`- **Avatar:** avatars/<file>` line in its `IDENTITY.md`. The
[`scripts/claw-assets`](scripts/claw-assets) CLI (wrapped by the `assets-*`
targets above) keeps the three copies of that fact consistent:

- **Running bot** — writes the image into the live volume *as the `node` user*
  (the container drops `CAP_DAC_OVERRIDE`, so a plain `docker cp` lands files
  the gateway can't read), repoints `IDENTITY.md` if the file extension
  changed, and restarts the gateway so the persona reload takes effect.
- **Stopped persona bot** — stages the image + `IDENTITY.md` edit into the
  gitignored `bots/<name>/workspace/` overlay instead; the next
  `make -C bots up BOT=<name>` / `seed` applies it. Orion has no overlay —
  its volume is the source of record.
- **Telegram profile photo** — `scripts/claw-assets telegram-photo <bot>`
  validates the current avatar against Telegram's limits (square, ≥512px,
  <5 MB, static) and hands off to BotFather `/setuserpic`; the Bot API cannot
  set a bot's own photo, so that last click stays manual.

`scripts/claw-assets theme <bot>` probes the pinned openclaw build for
theme/appearance config keys and reports honestly when there are none (the
current pin exposes no UI theming — personality lives in the avatar plus
`IDENTITY.md`/`SOUL.md`).

---

## Talking to your bots: terminal and browser

Two interfaces ship with the runtime. Neither needs a messaging account, so both
work when a chat channel is unavailable — on a locked-down corporate host, for
example.

### The terminal interface (TUI)

`openclaw chat` opens a terminal UI against the gateway. It is a full two-way
conversation: the same agent, sessions, tools, and reviewer prompts you get from
a chat channel.

Sandboxed bots publish **no host port** — they sit on an internal
network with the egress proxy as their only exit. So run the TUI *inside* the
container. For the base runtime container in this repo:

```bash
docker exec -it oasis-claw-runtime openclaw chat
```

Podman is identical — swap the command:

```bash
podman exec -it oasis-claw-runtime openclaw chat
```

A bot from a per-host `bots/` overlay uses its own container name, for example `oasis-claw-<name>`.

Useful flags (`openclaw tui --help` for the rest):

| Flag | Use |
|---|---|
| `--session <key>` | Pick a conversation thread. Defaults to `main`. |
| `--message "<text>"` | Send one message on connect — good for scripting. |
| `--history-limit <n>` | How much backlog to load. Defaults to 200. |
| `--thinking <level>` | Override the reasoning effort for this session. |
| `--url` / `--token` | Attach to a *remote* gateway rather than the local one. |
| `--local` | Bypass the gateway and run an embedded agent. Rarely what you want. |

Leave with `Ctrl-C`. The session persists — reconnecting resumes it.

### The browser Control UI

`openclaw dashboard` prints the Control UI URL and opens a browser:

```bash
docker exec oasis-claw-runtime openclaw dashboard --no-open
```

The gateway serves it at `http://localhost:<published-port>/`, and it is
**token-authenticated**. Inside a container there is no browser to hand the token
to, so append it yourself as a URL fragment:

```
http://localhost:18789/#token=<gateway-token>
```

`docker-compose.runtime.yml` publishes port 18789 on the loopback interface only. Get the token with `make token`, or read
`/home/node/.openclaw/.gateway-token` in the container.

The Control UI gives you chat, session history, channel status, model and plugin
configuration, and the approval queue — approving a reviewer escalation here is
usually easier than over a chat channel.

**Only bots with a published port are reachable this way.** In this fleet that
is deliberate: sandboxed bots publish nothing, so their Control UI is
unreachable from the host by design. Use the TUI for those, or publish a
loopback port for that bot if you want the browser.

## Everyday operations

A cookbook for the tasks that come up most. The root `Makefile` targets below
act on the base runtime container, `oasis-claw-runtime`. `make fleet` lists every
bot. A per-host `bots/Makefile` (gitignored, not in this repo) can add
per-bot targets in the form `make -C bots BOT=<name> <target>`.

| Task | Command |
|---|---|
| Start the runtime | `make up` |
| Restart the gateway | `make restart` |
| Pick up an `.env` or `role.yaml` change | `make recreate` |
| Pick up a Dockerfile or extension change | `make rebuild` |
| Watch what the bot is doing | `make logs` |
| Health and plugin count | `make status` |
| Shell inside the bot | `make shell` |
| Talk to the bot | `docker exec -it oasis-claw-runtime openclaw chat` |
| Stop and remove the container, keep data | `make down` |
| Which engine am I on? | `make engine` |

Reading further:

- **Model not answering?** `make logs` first. A provider error, an
  expired key, and a reviewer denial look nothing alike in the log.
- **Tool calls all failing?** Check the reviewer. With `OASIS_REVIEWER_L2=enforce`,
  a judge model that does not answer in `OASIS_REVIEWER_L2_TIMEOUT_MS` (default
  12000) counts as unavailable. For a bot that requires constitutional review, the
  reviewer then fails *closed* and denies the call. For other bots, the Layer 1
  verdict applies.
- **Bot can't reach a host?** It is the egress proxy allowlist, not DNS. Each
  sandboxed bot exits through one proxy with an explicit host list.
- **Changed a plugin?** `rebuild`, not `recreate`. Extensions are baked into the
  image at build time.
- **Changed the reviewer policy?** It is baked in too. If you iterate on it
  often, bind-mount the host copy read-only over the baked path instead — same
  file, no image rebuild, and the agent gains no extra reach.

## The operator's name

The source text calls the person who runs an instance "the operator". Each instance chooses the name that its prompts, tool text, cards and pages show. The first value found is used:

1. `OASIS_OPERATOR_NAME` in the `.env` of the bot, or in the `.env` of the instance. The autoreviewer reads `autoreviewer/.env`.
2. The bot's own `USER.md`, in the "What to call them" line and then the "Name" line. The bot or the Fleet Observatory settings can write these lines.
3. The text "the operator".

The host-side scripts read the environment, then the `.env` at the repo root, then the Fleet Observatory settings. A change to a `.env` value takes effect when the container is recreated.

The reviewer reads only the `.env` value, so a bot cannot change the text of its own reviewer. A name is a label and gives no authority. A value must be 1 to 40 characters: letters, spaces, dots, hyphens and apostrophes. Any other value is ignored.

Tracked files stay generic. `scripts/git-hooks/censor_check.py --install .` adds a hook that refuses the private terms in a commit. The terms are in a private file that the script describes.

## Language cortex hot-swapping

The gateway is provider-agnostic. The active language model is a single config value — swap it without touching plugin code, rebuilding the image, or rewriting prompts. Works the same whether you're running locally on a MacBook or deployed to EC2.

Set `OPENCLAW_DEFAULT_MODEL` in `.env` and run `make recreate`. The entrypoint (`scripts/runtime-entrypoint.sh`) uses a seed-once rule:

1. The entrypoint writes the `.env` value into `agents.defaults.model.primary` in `openclaw.json`. It records the seeded value in `oasis-model-seed.json` beside `openclaw.json`.
2. On a later boot, the entrypoint applies a changed `.env` value only if the current model still equals the seeded value.
3. If someone changed the model from chat (for example with `/setmodel`), the entrypoint keeps that model.
4. Set `OPENCLAW_DEFAULT_MODEL_FORCE=1` to apply the `.env` value in all cases.

With no `OPENCLAW_DEFAULT_MODEL` and no configured model, the entrypoint uses `oasis-generation/claude-sonnet-5-5`. That provider needs an oasis-generation gateway, so set `OPENCLAW_DEFAULT_MODEL` for a standalone install.

The model strings below come from the `model-switcher` tier table (`extensions/model-switcher/index.ts`).

```bash
# Anthropic
ANTHROPIC_API_KEY=sk-ant-...
OPENCLAW_DEFAULT_MODEL=anthropic/claude-sonnet-4-6
# also: anthropic/claude-haiku-4-5  anthropic/claude-opus-4-7

# Google Gemini
GEMINI_API_KEY=...
OPENCLAW_DEFAULT_MODEL=google/gemini-3.1-flash-lite
# also: google/gemini-3.6-flash  google/gemini-3.1-pro-preview

# OpenAI
OPENAI_API_KEY=...
OPENCLAW_DEFAULT_MODEL=openai/gpt-5.5
# also: openai/gpt-5.4-mini  openai/gpt-5.5-pro

# Amazon Bedrock (IAM credentials, no API key)
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1
OPENCLAW_DEFAULT_MODEL=amazon-bedrock/<bedrock-model-id>

# Ollama — fully local, runs on the Mac host
# Pull the model first: `ollama pull llama3.3`
# No API key. docker-compose.runtime.yml maps host.docker.internal to the host
# gateway and sets OLLAMA_HOST (default http://host.docker.internal:11434).
OPENCLAW_DEFAULT_MODEL=ollama/llama3.3
# also: ollama/qwen3  ollama/mistral  ollama/deepseek-r1
```

**Live swap** (no recreate needed if the API key is already in the container). Use `/setmodel` in chat, or:

```sh
make shell
openclaw config set agents.defaults.model.primary "google/gemini-3.1-flash-lite"
exit
make restart
```

The repo root also has `.env.example` as a template for `.env`.

---

## Auditing the openclaw plugins we vendor in

Most of what we ship is our own code. But for capabilities that already exist upstream (the `browser` plugin is the canonical example — Chromium+Playwright with auth, SSRF guards, profiles, ~39k LOC), forking is the wrong shape and an unaudited `npm install` is worse. Our policy:

1. **Vendor, don't fork.** We `cp -R` the upstream plugin into `extensions/<id>/` and record the source commit in `extensions/<id>/UPSTREAM`. The vendored tree is buildable as-is; any local modifications live as numbered patches in `extensions/<id>/patches/` and are also applied to `src/` so there's a single working tree.
2. **Three layered pins, separately bumpable.** For plugins with binary dependencies, we pin (a) the openclaw plugin source SHA, (b) any JS library version (e.g. `playwright-core`), and (c) the binary blob revision (e.g. Chromium revision). A CVE at any one layer can be addressed without touching the others. The Dockerfile asserts the pinned binary path exists at build time so a silently-republished build trips the build, not a deploy.
3. **Audit before merge.** Every vendored plugin is fed to `clawhub-skill-audit` in `--inspect` mode (Opus 4.7, multi-turn, with budgeted file inspection from the plugin source tree). Verdicts of `pass` / `warn` / `block` and the full inspection trail are written under `vendor/sandbox-skill-audit/_meta/<id>.audit-verdict.json`. Server-side rule: any high-severity unaudited path or medium+ auditability finding caps the verdict at `warn` and blocks `pass`. For the `browser` plugin we ran one broad audit and four targeted slices (auth / SSRF / evaluate / AI-loop) to drive `pct_visible` above 70% on the security-sensitive surface. The verdict files and the runbook are in [AUDIT_LOG.md](./AUDIT_LOG.md).
4. **Findings become entrypoint config, not aspirational docs.** The browser audit found that upstream defaults `evaluateEnabled = true`. The fix isn't a doc note; it's a literal line in [`scripts/runtime-entrypoint.sh`](scripts/runtime-entrypoint.sh) that writes `browser.evaluateEnabled = false` into `openclaw.json` on every boot. Removing that line requires writing the per-session opt-in + audit-log patches first.
5. **Refresh, don't auto-merge.** The weekly refresh job (`scripts/refresh-browser-plugin.sh`) `rsync`s upstream into a scratch tree, replays our patches, re-runs the audit, and either opens a PR (success) or an issue (conflict / new high-severity finding). The refresh job is the **only** mechanism by which upstream code reaches a deployed image — until the PR merges, our `extensions/browser/` stays at the pinned SHA. That property is load-bearing: it converts "supply-chain drift" into "a normal commit on top, gated by an audit."
6. **Upstream-bumps publish to the same log.** Every audit verdict, refresh PR, and CVE response gets a timestamped row in [AUDIT_LOG.md](./AUDIT_LOG.md). It's the single place to see what's been audited, when, by what model, with what verdict, and what mitigations are in force.

When a Chromium CVE drops in the gap window between Google's patch and Playwright's release, our mitigations in priority order are: (a) tighten `navigation-guard` allowlist via patch + rebuild, (b) flip `enabledByDefault: false` as a kill switch (voice/messaging stay up; only browser-tool agents are affected), (c) build our own Chromium tarball as escalation. The runbook lives in [extensions/browser/UPSTREAM](./extensions/browser/UPSTREAM).

---

## Plugins

### `extensions/prompt-injection-reporting`

Agent-callable `report_injection` tool. The model invokes it when it detects what it believes is a prompt-injection attempt. The plugin:

- Appends a signed JSONL entry to the attack log (`~/.openclaw/logs/attacks/`)
- Emits a Telegram alert to the operator chat (if configured)
- Returns acknowledgement to the model so it can continue with hardened behaviour

The cross-cutting `src/adversarial.test.ts` (27 test cases) lives here as the end-to-end backstop for the security feature set.

### `extensions/secrets-vault`

AES-256-GCM at-rest secrets store. The agent never sees the plaintext after deposit — it gets an opaque handle that re-materializes only inside tool calls that explicitly request it:

- `deposit_secret` tool — the model invokes this when the user pastes a credential
- Redaction hook — runs before any history write so plaintext can't slip into JSONL transcripts
- Optional Telegram deposit confirmations

### `extensions/approval-gate`

Human-in-the-loop approval surface:

- `forward_captcha` agent tool — sends CAPTCHA images via Telegram and returns the operator's typed solution

Library code awaiting core integration (re-exported from the plugin entry):

- `loadApiApprovalPolicy`, `checkApiApproval`, `requestApiApproval`, `handlePotentialApiApprovalResponse` — utility functions for HTTP request approval policy. These need to be invoked from openclaw's HTTP middleware layer; that integration point doesn't yet exist in vanilla upstream.

Browser navigation approvals are handled entirely by upstream's `approvals.exec` infrastructure — no plugin code required, just configuration. See [`extensions/approval-gate/README.md`](./extensions/approval-gate/README.md) for the config recipe.

### `extensions/session-history`

Append-only JSONL session transcripts hooked at `session_start`, `session_end`, `llm_input`, `llm_output`, `before_tool_call`, and `after_tool_call` events. The entrypoint sets `hooks.allowConversationAccess: true` for this plugin, because a non-bundled plugin needs it to receive `llm_input` and `llm_output`. Includes the `src/sandbox-isolation.test.ts` invariant suite which verifies the JSONL writer never escapes its configured `logDir` even under adversarial path inputs.

### `extensions/dot-swarm`

Memory prompt supplement that injects a size and staleness status line for `.swarm/state.md`, `.swarm/queue.md`, and any other configured peer files into the agent's memory section at session start. The supplement does not inject the file content. The agent reads the content with `swarm_read` or `memory_search`. Registers via `api.registerMemoryPromptSupplement` — **non-exclusive**, so it coexists cleanly with `memory-core`, `memory-lancedb`, `memory-wiki`, and `active-memory` rather than competing for the `kind: "memory"` slot.

Also registers the `swarm_read` and `compact` agent tools. `swarm_read` reads the files mid-session (when stigmergic state has been updated by a sibling agent or the operator).

Configuration:

```json
{
  "plugins": {
    "entries": {
      "dot-swarm": {
        "config": {
          "swarmDir": "/path/to/repo/.swarm",
          "includeFiles": ["state.md", "queue.md", "memory.md"],
          "maxBytes": 24576,
          "registerSwarmReadTool": true
        }
      }
    }
  }
}
```

The plugin defaults are `includeFiles: ["state.md", "queue.md"]` and `maxBytes: 32768`. If `swarmDir` is omitted, the plugin probes `$PWD/.swarm` first and falls back to `~/.openclaw/.swarm`.

The runtime entrypoint sets `swarmDir` from `OASIS_SWARM_DIR` and `maxBytes` from `OASIS_SWARM_MAX_BYTES` (default 24576). If `OASIS_SWARM_DIR` is empty, the entrypoint disables `dot-swarm`.

### `extensions/clawhub-skill-audit`

Auto-runs a security audit against every newly installed clawhub skill. The plugin subscribes to openclaw's `registerSkillsChangeListener` (so it fires the moment `clawhub install` finishes) and also performs a debounced periodic filesystem scan (so first-boot skills and out-of-band installs aren't missed). Each newly-seen `(skillId, contentHash)` pair triggers a single Opus 4.7 audit:

- The skill's `SKILL.md` and all bundled `.sh`/`.py`/`.js`/`.ts`/`.md`/etc. files are wrapped in `<<<FILE>>>` sentinels and sent to the auditor as untrusted data
- The auditor is forced to call an `emit_audit` tool, returning structured JSON (`verdict`, `risk_score`, `summary`, `findings[]`)
- One immutable JSON record per audit is written to `~/.openclaw/logs/skill-audits/YYYY/MM/DD/<auditId>.json` — never overwritten, never deleted by the plugin
- `warn`/`block` verdicts trigger an operator Telegram alert if the bot creds are configured
- `block` verdicts optionally move the skill directory to `quarantineDir` (with a `QUARANTINED.txt` marker pointing to the audit id)

The threat model targets recent supply-chain incidents in agent-skill registries: hidden prompt-injection in `SKILL.md`, credential harvesting (`~/.ssh`, `~/.aws`, env dumps), exfiltration over webhooks/pastebin/DNS, persistence via cron/launchctl/rc files, destructive ops, `curl|sh` typosquats, and explicit attempts to disable other oasis-claw plugins (`approval-gate`, `secrets-vault`, `prompt-injection-reporting`).

Configuration:

```json
{
  "plugins": {
    "entries": {
      "clawhub-skill-audit": {
        "config": {
          "anthropicApiKey": "...",
          "auditModel": "claude-opus-4-7",
          "skillsDirs": ["./skills", "~/.openclaw/skills"],
          "auditLogDir": "~/.openclaw/logs/skill-audits",
          "quarantineDir": "~/.openclaw/quarantine/skills",
          "telegramBotToken": "...",
          "telegramAlertChatId": "...",
          "pollIntervalMs": 30000
        }
      }
    }
  }
}
```

`anthropicApiKey` falls back to the `ANTHROPIC_API_KEY` env var if unset (so you don't have to copy the key into `openclaw.json`). The Telegram keys fall back to `OASIS_TELEGRAM_BOT_TOKEN` and `OASIS_TELEGRAM_CHAT_ID`. The schema also accepts `maxBytesPerFile` and `maxFilesPerSkill`. The entrypoint sets `quarantineDir` from `OASIS_SKILL_AUDIT_QUARANTINE_DIR` when that variable is set. `auditModel` defaults to `claude-opus-4-7` — the strong audit model is the point of the plugin, only override for cost-trial. With `quarantineDir` unset, the plugin is audit-only: it will log and alert but never move files.

### Other extensions

Each directory has an `openclaw.plugin.json` manifest with the full description and config schema.

| Extension | What it does | Boot control |
|---|---|---|
| `oasis-reviewer` | `before_tool_call` reviewer: Layer 1 policy rules and Layer 2 constitution judge | `OASIS_REVIEWER_MODE`, `OASIS_REVIEWER_L2` |
| `operating-system-sandbox` | Withholds gitignored and secret-shaped file contents from Read and Bash tool results; file metadata still passes | `OASIS_SHROUD_ROOTS`, `OASIS_SHROUD_ENFORCE` |
| `oasis-reach` | Inter-bot mail tools (`reach_send`, `reach_inbox`, `reach_read`, `reach_thread`, `reach_help`, `reach_grant_request`) and an unread-count supplement | `OASIS_REACH_ENABLE=1` |
| `oasis-find` | Root-confined read-only search tools (`fs_glob`, `fs_grep`, `fs_help`, `deep_search`) | `OASIS_FIND_ROOTS` |
| `oasis-brave-search` | Registers the Brave `web_search` provider that openclaw ships but does not register (plugin id `brave`) | `BRAVE_API_KEY` |
| `oasis-semantics` | Memory-core embedding provider backed by the `oasis-semantics` sidecar (see `vendor/oasis-semantics/README.md`) | — |
| `oasis-voice-control` | `voice_list` and `voice_set` tools for the `oasis-voice` sidecar | — |
| `sleep-cycle` | `before_reset` hook and memory supplement that carry a waking summary across openclaw's daily session reset; `sleep_deep` tool for a manual reset | `OASIS_SLEEP_ENABLED`, `OASIS_SLEEP_TZ` |
| `genconfig` | `/genconfig` command and read-only tools for per-model inference profiles on an oasis-generation gateway. The entrypoint does not link this extension. | — |

### Memory & lifecycle — `memory-core` + `dot-swarm`

Private memory and shared coordination are deliberately separate concerns.

**Private memory** is the bundled upstream `memory-core` plugin — openclaw's default `memory` slot. It indexes `MEMORY.md` + `memory/*.md` and exposes `memory_search` / `memory_get`. oasis-claw enables its `dreaming` sweep (off in vanilla openclaw) so consolidation actually runs:

```json
{
  "plugins": {
    "entries": {
      "memory-core": {
        "config": {
          "dreaming": { "enabled": true, "frequency": "20 22 * * *", "timezone": "America/New_York" }
        }
      }
    }
  }
}
```

The entrypoint sets these values with setdefault semantics, so an edit in `openclaw.json` survives the next boot. The nightly (22:20) light→REM→deep sweep ranks recent recalls, promotes durable ones into `MEMORY.md`, and writes a Dream Diary. Without it, recall works but memory never grows — the agent "forgets" recent work.

**Shared coordination** is `dot-swarm` — the `.swarm/` stigmergy surface. Beyond the `state.md` + `queue.md` status line in the memory prompt, it provides the `compact` tool and the `swarm-compact` `CompactionProvider`: the agent writes a handoff note into `.swarm/state.md`, and at the context ceiling openclaw's compaction serves that note back instead of a generic summary. Activated by `agents.defaults.compaction.provider: "swarm-compact"`, which the runtime entrypoint pins.

### Configuration reference

Each plugin reads its own block under `plugins.entries.<id>.config` in `~/.openclaw/openclaw.json`. The runtime entrypoint (`scripts/runtime-entrypoint.sh`) merges these defaults on each boot — you don't edit the JSON directly. Most keys use setdefault semantics, so a manual edit survives a reboot.

The entrypoint does not write Telegram credentials into `openclaw.json`. The four alerting plugins (`prompt-injection-reporting`, `secrets-vault`, `approval-gate`, `clawhub-skill-audit`) read `OASIS_TELEGRAM_BOT_TOKEN` and `OASIS_TELEGRAM_CHAT_ID` from the environment. The `telegramBotToken` and chat-id config keys stay valid as a manual override.

```json
{
  "plugins": {
    "entries": {
      "prompt-injection-reporting": { "config": { "attackLogDir": "~/.openclaw/logs/attacks" } },
      "secrets-vault": { "config": { "secretsDir": "~/.openclaw/state/secrets" } },
      "approval-gate": { "config": {} },
      "session-history": {
        "config": { "logDir": "~/.openclaw/logs/history" },
        "hooks": { "allowConversationAccess": true }
      },
      "clawhub-skill-audit": {
        "config": {
          "auditLogDir": "~/.openclaw/logs/skill-audits",
          "skillsDirs": ["~/.openclaw/skills", "~/.openclaw/workspace/skills"]
        }
      }
    }
  }
}
```

### Upstream features we deliberately do not duplicate

| Upstream | What it does | Our relationship |
|---|---|---|
| `src/infra/approval-handler-*` | Generic exec-approval routing (Telegram, Discord, Slack delivery channels) | `approval-gate` configures it via `approvals.exec`; previously had a stub `browser-approvals.ts` here that has been pruned |
| `src/security/external-content.ts` `SUSPICIOUS_PATTERNS` | Regex-based prompt injection detection on inbound external content | Complementary to `prompt-injection-reporting` (voluntary agent self-report); both run simultaneously |
| `extensions/active-memory/` | Bounded blocking memory sub-agent that injects relevant memory into context | Adjacent to `dot-swarm` (which targets static `.swarm/` file injection rather than sub-agent recall) |
| `extensions/memory-core/`, `memory-lancedb/`, `memory-wiki/` | Pluggable memory backends | `dot-swarm` registers via `registerMemoryPromptSupplement`, not `kind: "memory"`, so it's a peer not a competitor |
| `extensions/diagnostics-otel/` | OpenTelemetry diagnostics export | Complementary to `session-history` JSONL writer; runs together |
| `extensions/telegram/` | Full Telegram channel plugin (user conversations) | Different from our slim `telegram.ts` HTTP wrappers (operator alerts only) |

If upstream ships something that subsumes one of our extensions, prune ours when bumping the pin.

---

## Why a wrapper, not a fork

We tried the fork pattern twice (`hyperclaw`, `oasis-claw-archive-2026-03`). Both drifted thousands of commits behind upstream within a few months. The actual IP — a security plugin and an adversarial test suite — is small (≈7 commits of substance) and already plugin-shaped: it imports `openclaw/plugin-sdk` and registers via the standard `register(api)` surface. The fork was scaffolding around the plugin, not substance.

By keeping openclaw as a submodule and our plugins as first-class code in this repo:

- Upstream upgrades are a version bump (`OPENCLAW_VERSION` in `Dockerfile.runtime`) plus a submodule pointer bump — no merge conflicts on 7,000+ commits of unrelated changes
- Upstream security fixes (gateway secret redaction, hello-ok auth, hook fallback bypass, session identity scoping) are inherited automatically on the next bump
- Our plugins are standard openclaw plugin packages that load on a compatible openclaw release
- The container-native deployment story is cleaner: one runtime Dockerfile. `Dockerfile.runtime` does apply four small build-time patches to the installed openclaw (`scripts/patch-openclaw-*.mjs`); each script header explains its patch

## Upstream pin

`vendor/openclaw/` is pinned to **`v2026.7.1-2`** (commit `0790d9f593a`). The runtime image does not build from this submodule: `Dockerfile.runtime` installs `openclaw@${OPENCLAW_VERSION}` from npm (`OPENCLAW_VERSION=2026.7.1-2`). The submodule is the source tree for audits, and it must match `OPENCLAW_VERSION`. The pin is deliberate: we bump it on a schedule, never automatically, so we control when upstream changes land.

### Bumping the openclaw pin

```sh
cd vendor/openclaw
git fetch --tags
git checkout v2026.X.Y          # the tag that matches the new OPENCLAW_VERSION
cd ../..
# set ARG OPENCLAW_VERSION in Dockerfile.runtime to the same version
git add vendor/openclaw Dockerfile.runtime
git commit -m "chore: bump openclaw to v2026.X.Y"
```

Before bumping, audit the upstream changelog at `vendor/openclaw/CHANGELOG.md` for changes that affect:

- Plugin SDK surface (`packages/plugin-sdk/`, `src/plugins/hook-types.ts`) — would require updates to our plugins' `register()` signatures
- `src/security/external-content.ts` — adjacent to `prompt-injection-reporting`
- `src/infra/approval-handler-*` — what `approval-gate` re-exports as library code targets
- Any new extensions that overlap with what we ship; prune ours if upstream is now better

## Layout

```
oasis-claw-core/
  vendor/
    openclaw/                  # git submodule, pinned to v2026.7.1-2 (source for audits)
    oasis-voice/               # git submodule: the oasis-voice sidecar (Piper TTS + Moonshine STT)
    oasis-semantics/           # the oasis-semantics embeddings sidecar (Python, FastAPI)
    sandbox-skill-audit/       # audit inputs and verdicts (_meta/*.audit-verdict.json); static audit only
  extensions/                  # 18 openclaw plugins (see "Plugins")
    browser/                   # VENDORED: openclaw browser plugin (Chromium/Playwright); evaluate off-by-default
  packages/openclaw-stub/      # type stub for openclaw/plugin-sdk, used by the pnpm workspace
  patches/openclaw-6.11/       # dist patches for openclaw 2026.6.11, bind-mounted read-only per bot (see its README.md)
  sandbox/                     # egress proxy (Go), vetter, decider, sandbox compose files, tests
  autoreviewer/                # Telegram bot for fleet-wide intents (Node, node --test)
  scripts/
    runtime-entrypoint.sh      # links plugins, merges config, execs gateway
    smoke-runner.mjs           # plugin-registration smoke test (mock API, no live gateway)
    container-engine.mk        # Docker / Podman / Colima resolution for every make target
    claw-*                     # host-side operator tools (assets, creds, git, mail, observatory, ...)
    tests/                     # tests for the host-side scripts
  AUDIT_LOG.md                 # per-plugin audit verdict log; gates every release
  Dockerfile.runtime           # full runtime image: openclaw + tsx + sharp + Chromium + our extensions
  Dockerfile.sandbox           # exec sandbox sidecar for the SSH sandbox pilot (built FROM the runtime image)
  Dockerfile.smoke             # smoke-test image (make smoke)
  docker-compose.runtime.yml   # gateway + oasis-semantics + oasis-voice; loopback-only ports, cap_drop ALL, non-root
  docker-compose.smoke.yml     # smoke test (make smoke)
  Makefile                     # make help lists every target
  .env.example                 # template for .env
  README.md
  LICENSE                      # MIT, matching upstream openclaw
```

## Local development

```sh
git clone --recurse-submodules https://github.com/oasis-main/oasis-claw-core.git
cd oasis-claw-core
pnpm install
pnpm test                 # pnpm -r run test (vitest in each workspace extension)
pnpm smoke                # plugin-registration smoke test, no container
make autoreviewer-test    # autoreviewer tests (node --test), no container
```

The pnpm workspace (`pnpm-workspace.yaml`) is `extensions/*` and `packages/*`, without `extensions/browser`. The vendored `browser` plugin resolves its dependencies through the global openclaw install in `Dockerfile.runtime`.

## CI + branch model

This repo uses a two-branch model: push experiments freely to `dev`, merge to `main` requires approval AND green CI. Three workflows in `.github/workflows/`:

| Workflow | Trigger | Blocks merge? | What it does |
|---|---|---|---|
| [`test.yml`](.github/workflows/test.yml) | PR + push to `dev`/`main` | **Yes** (on `main`) | Four jobs: `test` (`pnpm -r run test`), `shell-portability` (`scripts/lint-shell-portability.sh`), `smoke` (plugin smoke), `typecheck` (`tsc --noEmit` for each extension that has a `tsconfig.json`, except `browser`) |
| [`image-build.yml`](.github/workflows/image-build.yml) | PR to `dev`/`main` touching `Dockerfile.runtime` / `Dockerfile.smoke` / entrypoint / extensions, + manual | No (informational) | Builds the runtime image, asserts the pinned Chromium revision lands, posts image size + pin status to the PR summary |
| [`refresh-browser.yml`](.github/workflows/refresh-browser.yml) | Weekly cron (Mon 09:00 UTC) + manual | N/A (opens its own PR/issue) | Runs [`scripts/refresh-browser-plugin.sh`](scripts/refresh-browser-plugin.sh) — refreshes the vendored `browser` plugin against upstream openclaw, replays our patches, re-runs the audit cohort live, opens a PR on success or an issue on conflict/regression |

Live LLM audits run on **refresh only**. Routine PRs trust the pre-PR audit cohort that gated the change; re-auditing on every PR would burn API credits without adding coverage we don't already have. The refresh job is the choke point through which upstream code reaches our deployed image — until its PR merges, `extensions/browser/` stays at the SHA recorded in [extensions/browser/UPSTREAM](extensions/browser/UPSTREAM).

Notifications are GitHub-native (PR comments, issue mentions, branch-protection failure emails). Telegram is reserved for user/operator workflows (`prompt-injection-reporting`, `approval-gate`, `clawhub-skill-audit`) and is not used for CI.

Branch protection on `main` (set in repo settings, not in YAML):
- Required status checks: the `test.yml` jobs
- Required reviews: 1
- Linear history, no direct pushes
- `dev` stays unprotected — fix on the fly

Secrets the workflows need:
- `ANTHROPIC_API_KEY` — only `refresh-browser.yml` uses this

## License

MIT, matching upstream openclaw. See [LICENSE](./LICENSE).

## Provenance

This repo replaces two earlier fork attempts:

- `hyperclaw` (deleted 2026-04-29)
- `oasis-claw-archive-2026-03` (archived in place)

The 7 substantive commits from the `hyperclaw-security` branch became the first plugins in this repo. This public tree does not include the old fork patches.
