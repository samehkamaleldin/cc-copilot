# cc-copilot

**Drive [Claude Code](https://code.claude.com) — and any Anthropic-Messages client — with your GitHub Copilot subscription.**

cc-copilot runs a small local proxy that translates between Claude Code and
GitHub Copilot's model API, and wires Claude Code up to use it with **no
claude.ai login required**. You get Claude (Opus 5.5, Sonnet 5.5, Haiku 5.5),
GPT-6.2 Astra/Sol, GPT-6.1 Terra, GPT-6 Luna, and GPT-5.6 Sol, all billed through your existing Copilot subscription.

```
┌────────────┐   Anthropic Messages    ┌────────── cc-copilot ──────────┐   GitHub Copilot
│ Claude Code│ ───────────────────────▶│  shim :4142  ─▶  copilot-api   │ ─▶ api.githubcopilot.com
│  (claude)  │   (Foundry provider)    │              ╲  :4141 (auth)   │
└────────────┘                         │               ╲▶ /v1/responses │ ─▶ (GPT-6 / GPT-5.6)
                                       └────────────────────────────────┘
```

> ⚠️ **Use responsibly.** This relies on a reverse‑engineered view of GitHub
> Copilot's API (via [`copilot-api`](https://github.com/ericc-ch/copilot-api)).
> It is not endorsed by GitHub or Anthropic, may break at any time, and heavy
> automated use can trip Copilot's abuse detection. See [Caveats](#caveats).

---

## Quick start

**Prerequisites:** Node.js ≥ 20, git, and [Claude Code](https://code.claude.com) installed.

### macOS / Linux

```bash
curl -fsSL https://raw.githubusercontent.com/samehkamaleldin/cc-copilot/main/install.sh | bash
cc-copilot auth        # one-time GitHub Copilot device login
cc-copilot install     # configure Claude Code + start the background service
```

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/samehkamaleldin/cc-copilot/main/install.ps1 | iex
cc-copilot auth
cc-copilot install
```

> **While the repo is private**, the `raw.githubusercontent.com` one-liners above
> need auth — clone over SSH instead, then run the local installer:
>
> ```bash
> git clone git@github.com:samehkamaleldin/cc-copilot.git
> cd cc-copilot && ./install.sh
> cc-copilot auth && cc-copilot install
> ```

Then just run **`claude`** — no login screen, and the `/model` picker offers:

| Picker entry | Model                 | Notes                            |
| ------------ | --------------------- | -------------------------------- |
| `opus`       | Claude Opus 5.5       | 1M context                       |
| `sonnet`     | Claude Sonnet 5.5     | 1M context                       |
| `haiku`      | Claude Haiku 5.5      | fast / background                |
| `fable`      | GPT-6.2 Astra         | 1M context, reasoning effort     |
| custom row   | GPT-6.2 Sol           | 1M context, reasoning effort     |

New sessions default to GPT-5.6 Sol Ultra (max effort, 1M). Switch in-session
with `/model sonnet`, `/model fable`, etc. Models without a picker row are still
reachable by id, e.g. `/model gpt-6-luna[1m]` or `/model gpt-56-sol-ultra[1m]`.

---

## How it works

cc-copilot uses three ideas, each documented in [`docs/`](docs/):

1. **A translating shim.** Claude Code speaks the Anthropic Messages API.
   Copilot serves Claude models natively on `/v1/messages`, GPT models such as
   GPT-6.2 Astra and GPT-5.6 Sol on the OpenAI Responses API (`/v1/responses`),
   and older models on `/chat/completions`. The shim routes each request to the right endpoint and
   translates formats (including streaming) where they differ. See
   [docs/architecture.md](docs/architecture.md).

2. **Microsoft Foundry provider mode.** Setting `CLAUDE_CODE_USE_FOUNDRY=1`
   makes Claude Code authenticate as a *provider deployment*, which removes the
   claude.ai login gate entirely. The proxy is pointed at via
   `ANTHROPIC_FOUNDRY_BASE_URL`. See [docs/platforms.md](docs/platforms.md).

3. **An always-on service.** The proxy runs under your OS service manager
   (launchd / systemd / Scheduled Task) so `claude` just works after a reboot.

The GitHub auth + Copilot token refresh is handled by
[`copilot-api`](https://github.com/ericc-ch/copilot-api), which cc-copilot runs
as a child process.

### Documentation

| Doc | What's in it |
| --- | ------------ |
| [docs/architecture.md](docs/architecture.md) | How every piece works: components, the auth/token flow, the full request lifecycle, and failure modes. |
| [docs/gotchas.md](docs/gotchas.md) | **The hard-won quirks** — protocol, model ids, endpoint routing, auth/login, discovery, streaming, effort, service. Read this before extending or debugging. |
| [docs/models.md](docs/models.md) | Model/alias/port config format and how to add models. |
| [docs/platforms.md](docs/platforms.md) | The background service on macOS / Linux / Windows; data & log locations. |
| [docs/troubleshooting.md](docs/troubleshooting.md) | Symptom → fix, with links into the gotchas. |

### Teach an AI agent to do it

An **agent skill** ships in [`skills/`](skills/) so GitHub Copilot, Claude Code,
or opencode can perform the setup and troubleshoot for the user — including the
gotchas playbook. See [skills/README.md](skills/README.md) for how to load it
(GitHub Copilot users: run `/cc-copilot-setup` in Agent mode).

---

## CLI

```
cc-copilot auth        Authenticate to GitHub Copilot (one-time device flow)
cc-copilot install     Configure Claude Code + install & start the service
cc-copilot uninstall   Remove the service and Claude config keys
cc-copilot start       Start the background service
cc-copilot stop        Stop the background service
cc-copilot restart     Restart the background service
cc-copilot status      Service + port health
cc-copilot cost        Copilot credit spend ($) + token totals
cc-copilot logs        Tail proxy logs
cc-copilot doctor      Diagnose the setup
cc-copilot serve       Run the proxy in the foreground (used by the service)
```

---

## Configuration

Models and ports live in [`config/models.json`](config/models.json). To
override without editing the repo, copy it to the per-user data dir
(`cc-copilot doctor` prints the path) and edit there. See
[docs/models.md](docs/models.md) for the format and how to add models.

### Install layout

Everything installs into your user account — no admin / `sudo` required:

| Item        | macOS / Linux                     | Windows                                  |
| ----------- | --------------------------------- | ---------------------------------------- |
| App code    | `~/.cc-copilot/app`               | `%USERPROFILE%\.cc-copilot\app`          |
| CLI command | symlink `~/.local/bin/cc-copilot` | shim `%USERPROFILE%\bin\cc-copilot.cmd`  |
| On `PATH`   | `~/.local/bin`                    | `%USERPROFILE%\bin` (added to user PATH) |
| Logs        | `~/.local/share/cc-copilot/logs`  | `%LOCALAPPDATA%\cc-copilot\logs`         |

Set `CC_COPILOT_HOME` before installing to put the app somewhere else. After a
fresh install on Windows, open a new terminal so the `PATH` change is picked up.
Full details — service backends, data locations, updating, removing — are in
[docs/platforms.md](docs/platforms.md).

---

## Caveats

- **Terms of service.** Copilot's API is accessed outside its official editor
  integrations. This is a grey area and not sanctioned by GitHub or Anthropic.
- **Reverse-engineered.** Built on `copilot-api`; GitHub can change the backend
  and break this at any time.
- **Abuse detection.** Claude Code is chatty. Avoid hammering it; see
  [docs/troubleshooting.md](docs/troubleshooting.md) for rate-limit options.
- **Model labels.** Claude Code may print a "model retired" notice for some
  ids — it's a client-side string check; Copilot still serves the model.

See [docs/troubleshooting.md](docs/troubleshooting.md) for common issues.

## License

MIT — see [LICENSE](LICENSE).
