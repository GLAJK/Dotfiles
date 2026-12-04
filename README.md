# dotfiles

[![lint](https://github.com/GLAJK/dotfiles/actions/workflows/lint.yml/badge.svg)](https://github.com/GLAJK/dotfiles/actions/workflows/lint.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

My shell, terminal and system configuration for Debian, Fedora, WSL, Termux and Windows. Designed to pair with the [debian](https://github.com/GLAJK/debian) and [fedora](https://github.com/GLAJK/fedora) setup repositories, but every file works on its own.

## What is included

| Area | Files | Profiles |
| --- | --- | --- |
| Bash | `bash/common.sh` (prompt, history, aliases) plus a thin `.bashrc` per profile | Debian, Fedora, WSL, Termux |
| fastfetch | `fastfetch/<profile>/config.jsonc` | Debian, Fedora, WSL, Termux, Windows |
| kitty | `kitty/kitty.conf` | Debian, Fedora |
| PowerShell | `powershell/Microsoft.PowerShell_profile.ps1` | Windows |
| GRUB and zram | `system/<distro>/` (key overrides, not whole-file replacements) | Debian, Fedora |

## Requirements

The configs expect these tools. Each is optional, and the shell falls back to plain `ls` if `eza` is missing.

- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/) for icons in kitty, fastfetch and `eza`
- `eza`, `bat`, `fastfetch`, `kitty`
- `zram-tools` (Debian) or `zram-generator` (Fedora) for the zram settings

The Debian and Fedora repositories install all of these.

## Install on Linux, WSL or Termux

```bash
git clone https://github.com/GLAJK/dotfiles.git
cd dotfiles
./install.sh user --dry-run   # preview
./install.sh user             # link the files into $HOME
```

The profile (`debian`, `fedora`, `wsl` or `termux`) is detected automatically; override it with `--profile NAME`.

- Files are **symlinked**, so editing them in `$HOME` edits the repository. Use `--copy` for plain copies.
- Anything already in the way is moved to `<name>.bak.<timestamp>`, never deleted.
- Running it again is safe.

## System settings (Debian and Fedora)

```bash
sudo ./install.sh system --dry-run
sudo ./install.sh system
```

This changes only the keys listed in `system/<distro>/`, and asks before touching GRUB:

- **GRUB** - `GRUB_TIMEOUT=1` with `GRUB_TIMEOUT_STYLE=hidden`: the menu is skipped, but holding Shift or pressing Esc during boot still opens it. Your `GRUB_CMDLINE_LINUX` (including any disk-encryption arguments) is left alone. The script then regenerates the GRUB configuration (`update-grub` on Debian, `grub2-mkconfig` on Fedora).
- **zram** - compressed swap using zstd at 50% of RAM. On Debian it edits `/etc/default/zramswap`; on Fedora it installs `/etc/systemd/zram-generator.conf`. On Debian the service is restarted right away; on Fedora a default zram device is already running, so the new settings apply after a reboot.

A timestamped backup of every file is made first. For instant boot with no menu access, set `GRUB_TIMEOUT=0` in `system/<distro>/grub.conf`.

## Install on Windows

From PowerShell:

```powershell
.\install.ps1 -DryRun
.\install.ps1
```

The profile is installed to `$PROFILE`. The fastfetch config goes to `C:\ProgramData\fastfetch` and needs an Administrator shell; it is skipped otherwise.

## Layout

```
bash/         common.sh and one .bashrc per profile
fastfetch/    one config per profile
kitty/        kitty.conf
powershell/   Windows profile
system/       GRUB and zram overrides for Debian and Fedora
install.sh    Linux / WSL / Termux installer
install.ps1   Windows installer
```

## License

[MIT](LICENSE)
