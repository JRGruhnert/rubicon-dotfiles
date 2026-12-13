# rubicon-dotfiles

The default [chezmoi](https://chezmoi.io) source for **Rubicon**. A neutral starter,
not anyone's personal setup: no identities, no keys, no machine-specific paths.

## Use it

The OS ships `chezmoi` and points at this repo in `/usr/share/rubicon/dotfiles.default`:

```bash
just dotfiles        # from the rubicon-os repo: init --apply this source
chezmoi update       # afterwards: pull + apply
```

## Make it yours

Fork this repo, then tell the machine to use your fork instead:

```bash
echo https://github.com/<you>/rubicon-dotfiles.git > ~/.config/rubicon/dotfiles
rm -rf ~/.local/share/chezmoi && just dotfiles
```

`~/.config/rubicon/dotfiles` is per user and survives OS upgrades. Note that chezmoi keeps
exactly one source directory, and `chezmoi purge` deletes every file it manages from `$HOME`.

## Layout

| File | Becomes |
|---|---|
`dot_gitconfig.tmpl` | `~/.gitconfig`, with name/email filled from `.chezmoi.toml.tmpl` prompts |
`dot_zshrc` | `~/.zshrc` — history plus the `zoxide` hook |
`.chezmoiignore` | paths chezmoi must never touch (see below) |

## Rules

- **No secrets.** Use `age`/`gpg` if you must, but prefer keeping keys out of git entirely.
- **No package installs** in `run_` scripts — `/usr` is immutable on this OS and the change
  would vanish on the next `bootc upgrade`. Add packages to `rubicon-os`'s
  `build_files/build.sh` instead.
- **These paths belong to the OS or a service**, see `.chezmoiignore`:
  `~/.config/syncthing/` (device identity + pairing), `~/.local/share/dsh/` (agent
  credentials), `~/.config/rubicon-*-off` (panel toggles), `~/Sync/` (user data),
  `~/.var/app/` (Flatpak state).
- Versioning a Flatpak setting is fine, but only the curated file:
  `~/.var/app/dev.zed.Zed/config/zed/settings.json`, not the whole app directory.
