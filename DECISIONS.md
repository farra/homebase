# Open Decisions

Decisions that need resolution before homebase is ready for real use.

---

## 1. Secrets Provider (Critical Path) — DECIDED

**The Bootstrap Paradox:** Need SSH keys to clone private repo, but keys are in the repo.

### Decision: Option D — chezmoi-native bootstrap

Use chezmoi's built-in password manager integration. SSH keys are *output* of `chezmoi apply`, not a prerequisite. Works with **either 1Password or Bitwarden**.

### Why This Works

chezmoi clones via **HTTPS by default** — no SSH needed. Templates retrieve SSH keys from your password manager during apply:

```
Fresh Machine
     │
     ▼
1. brew install chezmoi <password-manager-cli>
     │
     ▼
2. Authenticate to password manager
     │
     ▼
3. chezmoi init --apply farra/homebase
   ├── Clones via HTTPS (no SSH)
   ├── Templates call password manager
   └── SSH keys written to ~/.ssh/
     │
     ▼
SSH now works for future git ops
```

### Template Structure

```
private_dot_ssh/
├── config.tmpl                    # SSH config (existing)
├── private_id_rsa.tmpl            # Retrieves private key from password manager
└── id_rsa.pub.tmpl                # Retrieves public key from password manager
```

### Provider Comparison

| Feature | 1Password | Bitwarden |
|---------|-----------|-----------|
| Cost | $36/year | Free (or $10/year premium) |
| CLI UX | Clean (`op read` syntax) | Session tokens (`BW_SESSION`) |
| chezmoi template | `onepasswordRead "op://..."` | `(bitwarden "item" "name").notes` |
| Newline handling | Clean | Needs base64 encode/decode |
| Biometric unlock | Yes | Yes (premium only) |

**1Password** has cleaner chezmoi integration. **Bitwarden** is free but requires a base64 workaround for SSH keys.

### Template Examples

**With 1Password:**
```
{{- onepasswordRead "op://Personal/ssh-key/private_key" -}}
```

**With Bitwarden:**
```
{{- (bitwarden "item" "ssh-key").notes | b64dec -}}
```
(Store the key base64-encoded in Bitwarden to avoid newline issues)

### Private Repo Handling

**Option A: Make homebase public** (recommended)
- Templates reference secrets by name, not values
- Someone seeing `{{ onepasswordRead "op://Personal/ssh-key" }}` gains nothing
- Actual secrets stay in password manager

**Option B: GitHub PAT for initial clone**
- Store PAT in password manager
- Retrieve first, then clone with PAT

### What About secretspec?

Keep secretspec for **runtime secrets** (API keys for Claude, OpenAI, etc.). It serves a different purpose:
- **chezmoi + password manager** — Bootstrap secrets (SSH keys, written to disk once)
- **secretspec** — Runtime secrets (API keys, injected into environment)

Both secretspec and chezmoi support multiple providers, so use whichever password manager you prefer for both.

### Simplified Secret Layers

| Layer | Tool | Purpose |
|-------|------|---------|
| Bootstrap | chezmoi + (1Password or Bitwarden) | SSH keys (one-time, written to ~/.ssh/) |
| Runtime | secretspec + (1Password or Bitwarden) | API keys (injected at runtime) |
| Team/project | Pulumi ESC | Infrastructure secrets |

### Open: Which Password Manager?

**Not yet decided.** Either works. Considerations:

- Already have 1Password? Use it.
- Want free? Use Bitwarden (with base64 workaround).
- Starting fresh? 1Password has better DX, Bitwarden is free.

### Action Items

- [x] Decision made: chezmoi-native bootstrap (Option D)
- [ ] Choose password manager (1Password or Bitwarden)
- [ ] Store SSH keys in chosen vault
- [ ] Create `private_dot_ssh/private_id_rsa.tmpl` with appropriate template
- [ ] Create `private_dot_ssh/id_rsa.pub.tmpl`
- [ ] Test on fresh machine
- [ ] Configure secretspec with same provider

---

## 2. SSH Keys Specifically — DECIDED

**Approach:** Store in password manager, retrieve via chezmoi templates.

### Storage

**In 1Password:**
- **Type:** Secure Note or Login with custom fields
- **Name:** `ssh-key`
- **Fields:** `private_key`, `public_key`

**In Bitwarden:**
- **Type:** Secure Note
- **Name:** `ssh-key`
- **Notes:** Base64-encoded private key
- Create separate item for public key, or store both in one note

### Shared vs Per-Machine

**Decision: Shared key** for simplicity.

- One SSH key across all machines
- Registered with GitHub, GitLab, etc.
- Rotation is a future problem (update password manager, re-run chezmoi)

### Template Files to Create

**With 1Password:**
```
private_dot_ssh/private_id_rsa.tmpl:
{{- onepasswordRead "op://Personal/ssh-key/private_key" -}}

private_dot_ssh/id_rsa.pub.tmpl:
{{- onepasswordRead "op://Personal/ssh-key/public_key" -}}
```

**With Bitwarden:**
```
private_dot_ssh/private_id_rsa.tmpl:
{{- (bitwarden "item" "ssh-key-private").notes | b64dec -}}

private_dot_ssh/id_rsa.pub.tmpl:
{{- (bitwarden "item" "ssh-key-public").notes -}}
```

The `{{- -}}` syntax trims whitespace to avoid extra newlines.

---

## 3. Dropbox: Keep or Drop? — OPEN

### Current Thinking: Keep for Forge Vault Only

Dropbox is **no longer needed for bootstrap** (1Password handles that). But it's still useful for forge vault.

### Role After This Change

| Before | After |
|--------|-------|
| Bootstrap layer (SSH keys) | ~~Removed~~ → 1Password |
| Forge vault storage | **TBD** — Dropbox has issues on Bazzite |

### Forge Vault Use Case

The vault contains:
- PDFs (research papers, manuals)
- Images and diagrams
- Large files that shouldn't be in git

Currently syncs via Dropbox to `~/Dropbox/Vault`, symlinked to `~/forge/vault`.

### Open Issue: Dropbox on Bazzite

Dropbox has reliability problems on Bazzite (immutable Fedora). This reopens the question of whether to keep Dropbox or migrate the vault elsewhere.

**Options:**

| Option | Pros | Cons |
|--------|------|------|
| **Dropbox (status quo)** | Works on macOS/WSL, already set up | Unreliable on Bazzite, paid service |
| **GitHub + Git LFS** | Single tool (git), works everywhere | Complexity, storage costs at scale, binary diffs are useless |
| **Syncthing** | Self-hosted, no cloud dependency | More setup, need a "hub" device always on |
| **iCloud/OneDrive** | May work better on Linux? | Vendor lock-in, same class of problem |

**Needs resolution:**
- [ ] Investigate Dropbox on Bazzite — Is it fixable? Flatpak version? Running in distrobox?
- [ ] Estimate vault size — Is Git LFS viable cost-wise?
- [ ] Decide if forge vault is even needed on Bazzite (maybe macOS-only is fine?)

### Bootstrap No Longer Needs Dropbox

Old flow:
```
Dropbox → SSH keys → git clone
```

New flow:
```
1Password → chezmoi templates → SSH keys
```

Dropbox can be installed later (post-bootstrap) when setting up forge — if we keep it.

---

## 4. Homebrew Manifests: Checked-in or Ephemeral?

### Options

**Generated/ephemeral from homebase.toml:**
- Single source of truth
- Runtime generation script
- No committed manifest drift

**Manual with validation:**
- Two files to maintain
- `just check-sync` warns on drift
- Simpler, no build step

### Recommendation

**Generated/ephemeral.** Homebrew actions render bundle data from `homebase.toml` at runtime, so there is no second host package list to keep in sync.

---

## 5. AI Agent CLIs: Host or Container? — DECIDED

### Context

Agent CLIs (claude-code, codex, gemini-cli) and their protocol adapters (ACP) need to be
installed somewhere. The distrobox container shares `$HOME` with the host, and the host's
Homebrew at `/home/linuxbrew/.linuxbrew` is visible from inside all containers via bind mount.

### Options Considered

**Container-only (nix):**
- Agents baked into the container image or installed via `nix profile install`
- Clean isolation — host stays thin
- Problem: Agent CLIs release multiple times per week. nixpkgs lags days to weeks behind.
  Claude Code, Codex, and Gemini all support self-update; nix store paths are immutable and
  break self-update. Rebuilding the container image for every agent update is impractical.

**Container-only (brew inside container):**
- `brew install` from inside the container writes to host brew anyway (`$HOME` is shared)
- No actual isolation — just the illusion of it. Multiple containers would conflict.

**Host-level (brew/npm/curl):**
- Agents installed via their native mechanisms on the host
- Shared across all containers (same brew, same `~/.local/bin`)
- Self-update works naturally
- Pragmatic: same reasoning as flatpaks — some applications belong at the host level

### Decision

**Host-level.** Agent CLIs are host-level tools, same as flatpak desktop apps.

- `claude-code`: curl installer → `~/.local/bin` (self-updates)
- `codex`: `brew install codex` (cask)
- `antigravity-cli`: `brew install --cask antigravity-cli` (cask, provides `agy`)
- ACP adapters: `npm install -g` (uses host node/npm)
- `node`: in `[host].tools` to provide npm for ACP adapter installs

Managed via `homebase install-agents` / `homebase update-agents`. No container guards.

**Exception:** Claude Desktop is installed via DNF inside the distrobox (it's a Linux desktop
app that needs `distrobox-export` to appear in the host's app launcher). It keeps its
container guard.

**Amendment (2026-08-03): Gemini CLI → Antigravity CLI.** Google retired Gemini CLI on
2026-06-18 (it stopped serving requests for AI Pro/Ultra/free tiers; enterprise Code Assist
licenses keep access). Homebrew deprecated the `gemini-cli` formula with an explicit
replacement — `brew install --cask antigravity-cli` — and disables it on 2026-12-18.

The cask was chosen over Google's `curl | bash` installer because it works identically on
Linux and macOS (the cask ships `linux-x64/cli_linux_x64.tar.gz` and links to
`$(brew --prefix)/bin/agy`), so the host layer keeps one install mechanism per platform. The
cask is flagged `auto_updates`, so `brew upgrade` deliberately skips it and `agy update`
handles updates — which is the same self-update rationale used for `claude-code` above.

Do **not** run `agy install`: it appends PATH to the shell profile and purges aliases, and
`dot_zshrc.tmpl` owns both. The brew symlink already puts `agy` on PATH.

Config keeps living under `~/.gemini/` — `agy` reads `~/.gemini/antigravity-cli/settings.json`
and still honors `~/.gemini/GEMINI.md`, so `dot_gemini/` stays the chezmoi source directory.
`GEMINI.md` itself is `create_GEMINI.md` (2026-10-29): chezmoi writes it on a new machine and
then leaves it alone, because Gemini's `save_memory` appends to it and a managed file would be
reset by the next `chezmoi apply`. Forge snapshots it as agent memory
(`src/agent_transcripts/`, the `gemini` memory source).
Global MCP servers move out of `settings.json` into a standalone
`~/.gemini/antigravity-cli/mcp_config.json` (per-workspace: `.agents/mcp_config.json`), with
`url`/`httpUrl` keys renamed to `serverUrl`. Skills move from `~/.gemini/skills/` to
`~/.gemini/antigravity-cli/skills/` (workspace: `.gemini/skills/` → `.agents/skills/`).

Known gap: `agy` has no ACP mode, so agent-shell's Google provider (`C-c / g`) is disabled in
`dot_config/doom/config.el` until upstream ships one. Claude and Codex bindings are unaffected.

*Resolved 2026-09-22:* Google ships a separate ACP server, `agy_acp_server`, published in the
ACP registry (`antigravity-acp`), and agent-shell added an `agent-shell-antigravity` provider for
it on 2026-08-22. `homebase agent install|update acp` now installs it to
`~/.local/bin/agy_acp_server.par`, and `C-c / g` starts it. The matching
`localharness_external` must be installed beside the server for harness discovery.
The installer checks both executables before skipping a download, so an incomplete
installation is repaired even when the release version is unchanged.

*Superseded 2026-12-23:* ACP is now built into the CLI (`agy acp`), and agent-shell runs that by
default. The registry entry switched from the separate server's zip to the CLI's own tarball,
which broke `homebase agent update acp`. The separate-server installer is gone; `homebase agent
install|update antigravity` covers it. `~/.local/bin/agy_acp_server.par`,
`localharness_external` and `.agy_acp_server.version` are leftovers and can be deleted.

#### agy account switching

`agy` has no account switcher. The OS keyring holds exactly one item (service `gemini`, with
`"auth_method":"consumer"` in the payload), so switching Google identities natively means
`/logout` inside the CLI followed by a fresh browser sign-in.

Two workarounds were evaluated:

**Separate `$HOME` per account — rejected.** It looks like isolation and isn't. A run under a
different `$HOME` does get its own `~/.gemini/` (settings, history, conversations), but it
still authenticates as the same user, because credentials come from the D-Bus session keyring
rather than from `$HOME`. Split config plus a shared identity is the worst of both.

**`AGY_ADC_AUTH=1` — adopted.** This is the one per-process auth override in the binary. With
it set, `agy` ignores the keyring session entirely and uses Google Cloud Application Default
Credentials instead (verified: `agy models` succeeds normally and fails with "Please sign in"
under `AGY_ADC_AUTH=1` with no ADC configured). Because it is env-var driven, direnv can scope
it per directory, and a personal account and a GCP account can be live in two terminals at
once with no logout dance.

This adds `gcloud-cli` to `[host]` `casks` (for `gcloud auth application-default login`) and a
`use_agy_gcp <project-id>` function in `dot_config/direnv/direnvrc`.

The function lives in `direnvrc` rather than in an `.envrc` at `~/dev/jmt/` because **direnv
loads only the nearest `.envrc`** — every project under `~/dev/jmt/` already has its own (all
`use flake` + Pulumi ESC, none calling `source_up`), so a parent `.envrc` would be silently
shadowed by all of them. A function defined in `direnvrc` is visible to every `.envrc` on the
machine and is opted into with one line.

`homebase agy-auth` reports which identity the current directory resolves to, whether ADC is
present, and whether the credentials actually work.

Only `AGY_ADC_AUTH` is verified end-to-end. `ANTIGRAVITY_PROJECT_ID`, `GOOGLE_GENAI_USE_VERTEXAI`,
`GOOGLE_GENAI_USE_ENTERPRISE`, `GOOGLE_APPLICATION_CREDENTIALS`, and `GEMINI_API_KEY` were read
out of the stripped binary and are documented but untested — no GCP account was available.

### Rationale

- Agents update too fast for nix to be practical
- Self-update is a feature, not a bug — agents know how to update themselves
- brew is already shared across host and containers; making this explicit removes confusion
- Matches the flatpak pattern: host-level applications, container-level dev tools
- The host layer should be thin but not artificially starved — if something naturally
  belongs at the host level, put it there

---

## 6. Emacs on macOS

### Options

- **Homebrew Cask** (current plan): `brew install --cask emacs`
- **Nix**: Consistent with Linux, but Nix GUI apps on macOS can be finicky

### Recommendation

**Homebrew Cask.** It's the standard way on macOS. Don't fight it.

---

## 7. Slim vs Full Distrobox Image

### Slim (current implementation)

- ~150MB image with Nix pre-installed
- `just bootstrap` installs tools to `~/.nix-profile` on first run
- Tools persist in $HOME across image upgrades

### Full

- ~500MB+ image with all tools baked in
- Instant startup, no bootstrap step
- Must rebuild image to update tools

### Trade-offs

| Aspect | Slim | Full |
|--------|------|------|
| Image size | ~150MB | ~500MB+ |
| First-run time | ~5 min (bootstrap) | Instant |
| Adding tools | `nix profile install` | Rebuild image |
| Disk usage | Nix store grows in $HOME | Fixed in image |

### Recommendation

**Start with Slim.** It's simpler to build and more flexible. Switch to Full only if first-run time becomes a problem.

---

## 8. Forge Clone: Part of Bootstrap?

### Question

Should `git clone farra/forge ~/forge` be automated, or left as a manual post-bootstrap step?

### Considerations

- Forge is essential to the workflow
- But it's a separate repo, not part of homebase
- Vault symlink (`~/forge/vault → ~/Dropbox/Vault`) assumes Dropbox exists

### Recommendation

**Document it, don't automate it.** Keep bootstrap focused on the substrate. Forge is "use the substrate."

---

## 9. Windows Native (No WSL)

### Question

If WSL is unavailable (corporate lockdown), is there a fallback?

### Options

- Git Bash + limited toolset
- Scoop as Windows package manager
- Just don't support it

### Recommendation

**Out of scope.** WSL covers Windows. If WSL is blocked, that's a larger problem.

---

## 10. Shell: zsh vs bash

### Current Plan

zsh everywhere (default on macOS, easy to install elsewhere)

### Question

Is this worth the switch from current bash setup?

### Pros of zsh

- Default on macOS (no install)
- Better completion, globbing
- oh-my-posh / starship work great

### Cons

- One more thing to learn/configure
- bash is more universal (scripts)

### Recommendation

**zsh for interactive, bash for scripts.** This is already standard practice.

---

## 11. AppImages: Where They Live and Who Updates Them — DECIDED

Decided 2026-11-10. Design and review: forge
`vault/devenv/homebase/appimages-in-homebase-2026-11-10.org`.

**Problem:** Vibe Typer (dictation) ran from `~/Downloads`, where nothing declared it. Its
autostart `Exec` pointed into a cleanup target, and when the 2026-11-09 KWin abort killed it,
nobody knew where it lived. Homebase declared Flatpaks but not AppImages.

### Decision

- **Folder:** `~/AppImages`, Gear Lever's default, never `~/Downloads`.
- **Declared** in `homebase.toml` `[appimages] apps` as `"file|updates|source"` strings. They're
  flat strings so the pure-bash `parse-toml-array.sh` can read them on a fresh host.
- **Homebase owns the first install only** (`homebase setup-appimages`, part of `setup-core`).
  Updates belong to the app (`self`), Gear Lever (`gearlever`, zsync update info) or a person
  (`manual`). No `update-appimages`, no version pins: pinning would fight self-updaters, just as
  nix fought agent CLIs (§5).
- **Launchers:** an app keeps the desktop files it writes for itself (Vibe Typer rewrites its
  autostart entry from its "Launch at login" toggle). Hand-written ones go in chezmoi
  (`dot_local/share/applications/ghostty.desktop.tmpl`, Linux-only).
- **Doctor:** `desktop.exec` warns when an autostart or menu `Exec` under `$HOME` points at a
  missing program or into `~/Downloads`. `appimages` warns when a declared AppImage is missing
  or an AppImage in the folder isn't declared.

Out of scope: relaunching apps after a compositor crash. Autostart runs once per login, and a
self-updated app leaves its autostart unit, so `Restart=` wouldn't hold.

---

## Summary

### Decided

| Decision | Choice |
|----------|--------|
| Bootstrap approach | chezmoi-native (Option D) |
| Password manager | 1Password |
| SSH key storage | 1Password (shared key: `cautomaton-ssh-key`) |
| Homebrew manifest | Ephemeral render from homebase.toml |
| AI agent CLIs | Host-level (brew/npm/curl), not container |
| Emacs on macOS | Homebrew Cask |
| Distrobox image | Slim (bootstrap on first run) |
| Forge clone | Document, don't automate |
| Windows native | Out of scope |
| Shell | zsh interactive, bash scripts |
| AppImages | `~/AppImages`, declared in homebase.toml; homebase installs, app/Gear Lever updates |

### Open

| Decision | Status |
|----------|--------|
| Dropbox / forge vault | Dropbox unreliable on Bazzite — evaluate alternatives |

### Next Actions

1. ~~Choose password manager~~ — Done (1Password)
2. ~~Store SSH keys~~ — Done (`cautomaton-ssh-key` in Private vault)
3. ~~Create SSH templates~~ — Done (`private_id_rsa.tmpl`, `id_rsa.pub.tmpl`)
4. **Configure secretspec** — Set up 1Password as provider for runtime secrets
5. **Test on clean WSL Fedora** — Validates the whole approach
6. **Test on clean Bazzite** — Validates distrobox strategy
7. **Resolve Dropbox on Bazzite** — Fix it or migrate vault to Git LFS/Syncthing

### Simplified Bootstrap (Final)

```bash
# 1. Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. Install chezmoi and password manager CLI
brew install chezmoi
# + install 1password-cli or bitwarden-cli

# 3. Authenticate to password manager
eval $(op signin)        # 1Password
# -or-
bw login && export BW_SESSION=$(bw unlock --raw)  # Bitwarden

# 4. Bootstrap everything
chezmoi init --apply farra/homebase

# Done. SSH keys are in ~/.ssh/, everything else applied.
```

Four steps. No Dropbox dependency. No separate SSH key retrieval step.
