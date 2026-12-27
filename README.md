# agent-workspace

I use [Ghostty](https://ghostty.org) as my terminal and T3 Code to manage coding agents.

> [!NOTE]
> I no longer maintain my [Herdr](https://herdr.dev) terminal config. I've kept the v0.9.5 config here for reference.

## Install

Use `ghostty` to install just the Ghostty config. Running the script without arguments installs both configs and requires `herdr` on your `PATH`.

```sh
# from a checkout
./install.sh ghostty
./install.sh herdr

# from GitHub, without cloning
bash -c "$(curl -fsSL https://raw.githubusercontent.com/kyleczhang/agent-workspace/main/install.sh)" _ ghostty
bash -c "$(curl -fsSL https://raw.githubusercontent.com/kyleczhang/agent-workspace/main/install.sh)" _ herdr
```

## Layout

| Path | What |
| --- | --- |
| `ghostty/` | Ghostty config, app icons, cursor-trail shader |
| `herdr/` | Herdr terminal config (v0.9.5, kept for reference) |
| `themes/herdr-ink/` | Optional dark theme across Ghostty, Herdr, and Claude Code, applied by hand |

More Ghostty icons: <https://github.com/jasonlong/ghostty-theme-icons>
