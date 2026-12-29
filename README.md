# dotfiles

Managed by [chezmoi](https://www.chezmoi.io/).

## new machine

Install [Homebrew](https://brew.sh) and make sure that `brew` is on `PATH`. Then:

```sh
brew install chezmoi
chezmoi init git@github.com:darcien/dotfiles.git
chezmoi apply
```

The first apply also installs the packages in `Brewfile` and [mise](https://mise.jdx.dev).

### Linux

- Install build-essential / gcc before Homebrew (brew needs it).
- Font `font-fantasque-sans-mono-nerd-font` is a macOS cask — install it manually on Linux.

## daily use

```sh
chezmoi apply -v               # deploy managed files
chezmoi diff                   # preview what apply would change
chezmoi status                 # list managed files that differ
chezmoi add ~/.foo             # start managing a new file
chezmoi edit --apply ~/.zshrc  # edit source, then apply
chezmoi cd                     # open shell in source dir
```

## machine-local overrides

Some tools auto-inject lines into shell files.
`chezmoi apply` overwrites those, so they'd disappear.

Each managed shell file sources a `.local` counterpart that chezmoi ignores:

- `~/.zshrc.local`
- `~/.zprofile.local`

Move any auto-injected lines into the matching `.local` file.

## optional tools

Install as needed, each one self-injects into shell files,
so move its lines into the matching `.local` file after installing.

- [Rust](https://www.rust-lang.org) — rustup adds `.cargo/env` to every profile it finds

## adding packages

Edit Brewfile in source dir, then:

```sh
brew bundle install --file ~/.local/share/chezmoi/Brewfile
```

## macOS apps (manual)

[Tailscale](https://tailscale.com) — not in Brewfile. Its `.pkg` installer needs
interactive `sudo`, which breaks `brew bundle install` when run non-interactively.

[OrbStack](https://orbstack.dev) — install from website. Self-injects into
`~/.zprofile`, so move its line into `~/.zprofile.local` after installing.

[LM Studio](https://lmstudio.ai) — install from website. Self-injects a PATH
entry into `~/.zshrc`, so move it into `~/.zshrc.local` after installing.

[iTerm2](https://iterm2.com) — installed via Brewfile, but its config is not
managed by chezmoi. `com.googlecode.iterm2.plist` is kept in this repo as a
static backup. Copy manually to `~/Library/Preferences/` if restoring.

### macOS: Firefox Link Handler

When there's multiple open Firefox window, macOS often prefer visible window
over last active one.

e.g. main Firefox window on space 1, terminal on space 2, both on display A.
secondary Firefox window on display B.I want link opened from terminal to go to main Firefox window.
Secondary is mostly there to play media etc.

But macOS decided, okay this window is visible, go here.

So the hacks is to send the URL directly to Firefox using `firefox -u`
which open the URL in the last active one properly.


`chezmoi apply` installs the app in `~/Applications`. Then do these steps manually:

1. In System Settings → Desktop & Dock → Default web browser, select **Firefox Link Handler**.
2. In Firefox Settings → Startup, clear **Always check if Firefox is your default browser**.
