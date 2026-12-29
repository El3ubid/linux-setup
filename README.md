# Perfect Linux Setup

Apps I use in place of the Linux defaults, and the settings I change after installing them.

## Alternative first: a friendlier distro

If you would rather start with a familiar desktop, pick a beginner-friendly KDE or GNOME distro instead — browse [DistroWatch's Page Hit Ranking](https://distrowatch.com/dwres.php?resource=popularity) or watch a few install videos, then follow that distro's own guide. The setup below is for my CachyOS path; it uses a different setup than a KDE/GNOME install.

My other recommendations, in order:

- [**Fedora KDE Plasma**](https://fedoraproject.org/kde/) — my second recommendation: clean KDE desktop, current packages, sensible defaults.
- [**Bazzite**](https://bazzite.gg/) — if you want an immutable one: atomic updates and a locked-down base, gaming-ready out of the box.
- [**Linux Mint**](https://linuxmint.com/) and [**Zorin OS**](https://zorin.com/os/) — the beginner-friendly pair: familiar desktops, nothing to learn before you can just use them.
- [**NixOS**](https://nixos.org/) — if you want a challenge :)

## Install CachyOS first

Download the ISO only from the official [CachyOS download page](https://cachyos.org/download/). CachyOS is one of the most used Arch-based distros for one reason: it ships the gaming-tuned kernel, drivers and installers ready to go, so a fresh install is already fast on modern hardware.

Making a bootable USB: use [Rufus](https://rufus.ie/en/), [Balena Etcher](https://etcher.io/) or [Ventoy](https://www.ventoy.net/en/index.html), following the guide on the tool's website if you are new to it.

Boot from the live USB and install with **no desktop environment** on a **separate SSD** — not the same SSD or partition as Windows, so Windows stays untouched.

## Install paru first

On the first boot you land in a TTY with no desktop yet. Install [paru](https://github.com/Morganamilo/paru) first, following its guide — later AUR installs depend on it.

## Install Caelestia Shell

On Arch, the official path is two commands — no website-hunting needed:

```bash
paru -S caelestia-cli
caelestia install --noconfirm
```

`--noconfirm` just takes the defaults for every prompt — nothing to figure out, no menus to learn. If the fork below already installed `noctalia-qs`, remove it first so the real `quickshell-git` gets installed instead:

```bash
sudo pacman -Rdd noctalia-qs   # only if the fork is already installed
```

The installer pulls in `caelestia-shell` itself — there's no separate shell command. When it finishes, reboot when prompted.

## Install the apps

In a terminal, run the lines for the apps you want:

Hyprland, foot and fish come with the desktop already, and CachyOS's gaming apps pull in Steam, Lutris and Heroic — so only the extras are worth listing:

```bash
sudo pacman -S --needed mpv protonplus
paru -S --needed topgrade
flatpak install flathub com.stremio.Stremio io.github._25Dark25.Tinycorder it.mijorus.gearlever org.upscayl.Upscayl
# Arke (file manager): use its signed-repo installer from https://github.com/Koimsurai/Arke
# Ardia (browser): download from https://ardia.dev
# FXCalc: download the AppImage from https://github.com/El3ubid/fxcalc
# Limusic, Concat, LosslessCut, Strata: install via Gear Lever from their official releases
```

## Replace the defaults

| Linux default | Replace with | Why |
|---|---|---|
| Thunar | [**Arke**](https://github.com/Koimsurai/Arke) | Rust and GPUI file explorer, made to open folders fast. |
| Firefox | [**Ardia**](https://ardia.dev) | Sidebar tabs, split view and workspaces with no account. |
| Default calculator | [**FXCalc**](https://github.com/El3ubid/fxcalc) | Offline calculator and currency converter, 165 currencies bundled. My project. |
| Default media player | [**mpv**](https://mpv.io) | Small, keyboard-driven player with no GUI. |
| Default recorder | [**Tinycorder**](https://github.com/25Dark25/Tinycorder) / [**OBS Studio**](https://obsproject.com) | Lightweight recording, or full streaming controls. |
| AppImage handling | [**Gear Lever**](https://flathub.org/apps/it.mijorus.gearlever) | Integrates AppImages into the app menu and keeps them updated. |
| System updates | [**Topgrade**](https://github.com/topgrade-rs/topgrade) | One command for pacman, AUR, Flatpak and more. |
| Proton runners | [**ProtonPlus**](https://github.com/Vysp3r/ProtonPlus) | Manages GE-Proton and DW-Proton runners for your launchers. |

Which defaults you replace depends on your choice — here are the ones that fit my setup.

## Developer tools (optional)

Same pattern:

```bash
sudo pacman -S --needed git github-cli rustup bun yazi
paru -S --needed opencode-bin
```

| Tool | Why |
|---|---|
| [**Git**](https://git-scm.com) | Version control. |
| [**GitHub CLI**](https://cli.github.com) | Issues, PRs and releases from the terminal. |
| [**Rustup**](https://rustup.rs) | Rust toolchain manager. |
| [**Bun**](https://bun.sh) | JavaScript runtime and package manager. |
| [**OpenCode**](https://opencode.ai) | AI coding agent that runs in the terminal. |
| [**Yazi**](https://github.com/sxyazi/yazi) | Blazing fast terminal file manager written in Rust. |

## Make them your defaults

Installing an app does not make it the Linux default. Set it with `xdg-mime default <desktop-file> <mime/type>` — for example Arke for folders and Ardia for web links — and restart the shell if it caches app entries.

## Settings to change

Do these after installing the apps:

1. **Caelestia files** — never edit managed files inside `~/.config/hypr/`; put personal changes in `~/.config/caelestia/hypr-user.lua` or `hypr-vars.lua`, or updates will conflict.
2. **Topgrade** — in `~/.config/topgrade.toml`, add `disable = ["gearlever"]` under `[misc]` if Gear Lever's GitHub checks hit rate limits.
3. **ProtonPlus token** — give ProtonPlus your GitHub token in its settings (`github-api-key`) so runner updates stop failing on API limits.
4. **Overall settings** — use Caelestia's Nexus and [**HyprMod**](https://github.com/bluemancz/hyprmod) for the rest of the system settings instead of editing managed configs by hand.

You can turn any of these back the same way.

## Notes

- This is my personal CachyOS setup. Pick only the apps you want — you do not need all of them.
- Apps install with pacman, paru, Flatpak or Gear Lever (commands above) and uninstall the same way.
- FXCalc is my own app. Caelestia's managed files stay untouched — overrides go in `hypr-user.lua` / `hypr-vars.lua`.

## Credits

- [Caelestia](https://github.com/caelestia-dots/caelestia) — dots, shell ([shell](https://github.com/caelestia-dots/shell)) and CLI ([cli](https://github.com/caelestia-dots/cli)): the desktop setup this guide builds on.
- [CachyOS](https://cachyos.org/) — [kernel](https://github.com/CachyOS/linux-cachyos) and [settings](https://github.com/CachyOS/CachyOS-Settings) that make a fresh Arch install fast out of the box.

## License

Released under the MIT License. See the `LICENSE` file.
