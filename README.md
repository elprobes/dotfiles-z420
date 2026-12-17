# Z420 Dotfiles

## Components

- i3
- i3status
- rofi
- alacritty
- neovim

## Dependencies

- stow
- i3
- rofi
- alacritty
- neovim

## Install

stow i3
stow i3status
stow rofi
stow alacritty
stow nvim

## Workstation menus (2026-12-17)

Adapted from the tested K501U scripts; retain Alacritty, the existing
i3/i3status and Rofi fonts, theme and dimensions, and the Neovim config.
No changes to system services, Docker, WireGuard, networking or disks.

From the existing repository `~/dotfiles`, run `git pull --ff-only`.
Install only missing dependencies:

```sh
sudo pacman -S --needed jq xclip libqalculate dunst libnotify feh i3lock xorg-xsetroot
```

Volume hotkeys additionally require a working PipeWire/WirePlumber session
(`wpctl`). Keep the existing audio setup; do not install/switch it blindly.

Preview and then install the new packages, without overwriting existing files:

```sh
cd ~/dotfiles
stow -nv --no-folding -t "$HOME" productivity appearance workstation dunst
stow -v --no-folding -t "$HOME" productivity appearance workstation dunst
i3 -C -c ~/.config/i3/config
```

Run the second command only if the preview succeeds. If there are conflicts
with local scripts/configs, inspect and back them up before proceeding.
Do not use `--adopt`. If a local Dunst configuration already exists, merge
the palette manually rather than replacing its font or dimensions.
Existing stowed i3/Rofi files update through git pull.

- Super+period: scratchpad menu (existing Super+minus shortcut remains).
- Super+n: notes under ~/notes in floating Alacritty; Alt+d deletes after
  confirmation; Alt+r copies a line; Alt+x runs a selected line in a visible
  terminal after confirmation.
- Super+Shift+n: Bash history search, copy only.
- Super+Shift+b: calculator; select a history result to copy it.
- Super+Ctrl+b: wallpaper selector, using existing images in
  ~/.local/share/wallpapers; feh saves the selection in ~/.fehbg.
- Super+Shift+p: graphical session menu (lock, logout, close selected i3 window).
  No suspend/reboot/poweroff, and no arbitrary process termination.
- Super+Ctrl+l: manual screen lock via i3lock.
- XF86 volume keys: volume up/down and mute with notifications.

Dunst uses the K501U palette and urgency timeouts without font/geometry
overrides. The active Rofi theme is already the same as K501U; only the
user-specific theme path becomes portable.

The i3 reload/startup command sets the root window cursor to 24 pixels
without changing X resources, environment defaults or application cursors.

After the i3 config check, reload with `i3-msg reload` and test the menus.
Dunst and wallpaper restoration start at the next graphical login;
start Dunst manually if there is no notification daemon running.
A new login is not required for testing the root cursor. Confirm the
cursor size visually; adjust only the per-command XCURSOR_SIZE if necessary.

Functional tests on the Z420 are pending. Do not log out, close windows, or
lock the active workstation in unattended tests.
