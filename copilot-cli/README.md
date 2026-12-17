# copilot-cli nono Pack

`copilot-cli` is a `nono` pack for running [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/set-up/install-copilot-cli) (`copilot`) inside a nono security sandbox.


## What It Does

- Confine Copilot CLI to the working directory, its own config (`~/.copilot/`), and cache (`~/Library/Caches/copilot/`, `~/.cache/copilot/`)
- Allow access to the Copilot CLI binary (Homebrew Cask on macOS, `~/.local/bin` or npm global on Linux)
- Include read-only access to `~/.config/gh`
- Block all other filesystem paths at the kernel level

The pack ships three profiles: a shared base (`nolabs-ai/copilot-base`) and two authentication-specific profiles that extend it:

| Profile | Auth method | Best for |
|---|---|---|
| `copilot-cli` | `gh auth` session | Users already authenticated with the `gh` CLI |
| `copilot-cli-proxy` | Keychain credential injection | Isolated sessions, CI, or token-based access |
---

### Setup

**Step 1 — Authenticate with `gh`**

```bash
gh auth login
```

Follow the prompts to authenticate with GitHub. The profile reads `~/.config/gh` as read-only to pick up the active session.

**Step 2 — Run**

```bash
nono run --profile nolabs-ai/copilot-cli -- copilot
```

---

### For profile `copilot-cli-proxy`

> **Status: experimental, not yet verified end to end.** In a WSL2 test, Copilot CLI sent no request at all when it found no token of its own (`You must be logged in to send messages. Please run /login`), so the proxy had nothing to substitute. The route most likely also needs `env_var` (so Copilot sees a phantom token) and more upstream hosts than `https://github.com` (for example `api.github.com` and `api.githubcopilot.com`). GitHub Enterprise hosts (`*.ghe.com`) are not covered either. Use `copilot-cli` (gh auth) unless you are working on this profile.

Authentication is handled by nono's credential injection. A GitHub token is read from the OS keychain at session start and injected as a `Token` header for requests to `https://github.com`. The token is never passed to the `copilot` process directly.

**Step 1 — Create a fine-grained personal access token**

1. Go to **GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens**
2. Click **Generate new token**
3. Fill in the token name, expiration, and resource owner
4. Under **Permissions**, enable **Copilot Requests**
5. Click **Generate token** and copy the value (`github_pat_...`)

**Step 2 — Store the token**

The token is looked up under service `nono`, account `copilot_github_token`.

*macOS Keychain:*

```bash
security add-generic-password -U -s "nono" -a "copilot_github_token" -w
```

Keep `-w` last so `security` prompts for the value instead of recording it in shell history and the process list.

*Linux Secret Service:*

```bash
secret-tool store --label="nono: copilot_github_token" \
  service nono username copilot_github_token target default
```

`secret-tool` prompts for the value. This requires a running Secret Service provider such as GNOME Keyring or KWallet, which is usually missing on WSL2 and in headless or SSH-only setups. In that case, see [Without a keyring](#without-a-keyring-wsl2-headless) below.

**Step 3 — Run**

```bash
nono run --profile nolabs-ai/copilot-cli-proxy -- copilot
```
---

## Linux / WSL2

The pack runs on Linux, including WSL2. Platform-specific paths are gated with `"when": "macos"` / `"when": "linux"`, so a single profile works on both.

**Prerequisites (inside WSL)**

```bash
# Copilot CLI: either the install script (installs to ~/.local/bin) ...
curl -fsSL https://gh.io/copilot-install | bash
# ... or via npm
npm install -g @github/copilot

sudo apt install jq gh   # jq is required by the hooks; without it they silently do nothing
gh auth login
nono setup --check-only  # should report that WSL2 was detected
```

Then run as usual: `nono run --profile nolabs-ai/copilot-cli -- copilot`.

**WSL2 limitations**

- **`copilot-cli-proxy` depends on the WSL2 kernel's Landlock ABI.** Check it with `nono setup --check-only`, or look for the `kernel  Landlock Vn` line at the start of `nono run`.
  - **Landlock V4 or newer** (current WSL2 kernels, e.g. V7): proxy-only networking is kernel-enforced and the profile works as is. nono only reports `capability elevation unavailable on WSL2`, which this pack doesn't use.
  - **Landlock V1–V3** (older Microsoft kernels, 6.6): nono cannot enforce proxy-only networking and refuses to start (`wsl2_proxy_policy: "error"`, the default). To accept the weaker mode, where the proxy runs but the child is not prevented from bypassing it, add `"security": { "wsl2_proxy_policy": "insecure_proxy" }` to your own profile extending `nolabs-ai/copilot-cli-proxy`. Updating WSL with `wsl --update` is the better fix.

  WSL also usually has no Secret Service keyring. nono then warns `Credential 'copilot_github_token' not available … No default store has been set`, and authenticated requests on the route are denied. See [Without a keyring](#without-a-keyring-wsl2-headless).
- Without a keyring, `gh` stores its token in plaintext in `~/.config/gh/hosts.yml`, and Copilot stores its token under `~/.copilot/`. Both are covered by the profile.
- Keep repositories in the Linux filesystem (`~/...`) rather than `/mnt/c/...`. It is faster, and Windows paths outside the workdir are blocked anyway.
- Details: <https://nono.sh/docs/cli/internals/wsl2>

### Without a keyring (WSL2, headless)

> The example below shares the experimental status described under [`copilot-cli-proxy`](#for-profile-copilot-cli-proxy).

If no Secret Service is available, point `credential_key` at a different source in your own child profile. Create it with:

```bash
nono profile init copilot-wsl --extends nolabs-ai/copilot-cli-proxy
```

Then edit `~/.config/nono/profiles/copilot-wsl.json`:

```json
{
  "extends": "nolabs-ai/copilot-cli-proxy",
  "meta": { "name": "copilot-wsl" },
  "environment": { "deny_vars": ["NONO_COPILOT_TOKEN"] },
  "network": {
    "custom_credentials": {
      "copilot_cli": {
        "upstream": "https://github.com",
        "credential_key": "env://NONO_COPILOT_TOKEN",
        "inject_header": "Authorization",
        "credential_format": "Token {}"
      }
    }
  }
}
```

`env://NONO_COPILOT_TOKEN` reads the token from nono's own environment, and `env_var` is not required for this form. nono passes the source variable into the sandbox unless it is filtered, so `environment.deny_vars` must list it. Otherwise the real token is visible to `copilot` and every tool it runs. The base proxy profile already strips `COPILOT_GITHUB_TOKEN`, `GH_TOKEN` and `GITHUB_TOKEN`, because Copilot CLI reads those itself and would bypass the proxy. Inside the session, `env | grep -i token` should only show `NONO_PROXY_TOKEN` (nono's own session token). Set the variable without writing it to shell history:

```bash
read -rs NONO_COPILOT_TOKEN && export NONO_COPILOT_TOKEN
nono run --profile copilot-wsl -- copilot
```

Alternatives to `env://`:
- `"credential_key": "op://Personal/GitHub Copilot/credential"` together with `"env_var": "COPILOT_GITHUB_TOKEN"` fetches the token from 1Password at runtime.
- `file://` reads the token from a file.

See `nono profile guide` for the full credential URI model (`op://`, `bw://`, `file://`, `env://`, `keyring://`, `cmd://`).

On WSL2 with Landlock V1–V3, also add `"security": { "wsl2_proxy_policy": "insecure_proxy" }` (see [WSL2 limitations](#linux--wsl2)).

## Installation

```bash
nono pull nolabs-ai/copilot-cli
```

All three profiles are installed automatically. Use `--profile nolabs-ai/copilot-cli` or `--profile nolabs-ai/copilot-cli-proxy` to select one at runtime. `nolabs-ai/copilot-base` can be used directly but has no auth configuration, so it would requires manual login.

## Included Artifacts

| Artifact | Type | Purpose |
|---|---|---|
| `profiles/copilot-base.json` | profile | Shared base profile (`nolabs-ai/copilot-base`) — extended by both auth profiles |
| `profiles/copilot-gh.json` | profile | Sandbox profile using `gh` auth (`copilot-cli`) |
| `profiles/copilot-proxy.json` | profile | Sandbox profile using credential injection (`copilot-cli-proxy`) |
| `skills/copilot-sandbox/SKILL.md` | instruction | Teaches the agent its sandbox constraints |
| `bin/nono-hook.sh` | script | `PostToolUseFailure` hook — injects sandbox capability context on tool failure |
| `bin/nono-hook-bash.sh` | script | `PostToolUse` hook — detects denial patterns in bash output and injects context |
| `bin/nono-hook-session.sh` | script | `SessionStart` hook — injects a brief sandbox boundary statement at session start |
| `hooks/hooks.json` | config | Wires the three hooks into the Copilot CLI plugin runtime |

## Package Metadata

- Name: `copilot-cli`
- Pack type: `agent`
- Platforms: `macos`, `linux` (including WSL2)
- License: `Apache-2.0`
- Min nono version: `0.64.1`

## Directory Layout

```
copilot-cli/
├── bin/
│   ├── nono-hook.sh
│   ├── nono-hook-bash.sh
│   └── nono-hook-session.sh
├── hooks/
│   └── hooks.json
├── package.json
├── profiles/
│   ├── copilot-base.json
│   ├── copilot-gh.json
│   └── copilot-proxy.json
├── README.md
├── skills/
│   └── copilot-sandbox/
│       └── SKILL.md
└── wiring/
    ├── enabled-plugin.json
    └── marketplace.json
```
