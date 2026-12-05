# Library

An Omarchy theme: dark oak, lamplight and old paper.

![Library on the desktop](preview.jpg)

## What's inside

- `colors.toml`: the palette. Omarchy generates the colors for the terminal, editor, bar and the rest from it.
- `hyprland.lua`: the look and motion. Frosted-glass windows, silver gradient borders, rounded corners, soft shadows and smooth animations.
- `icons.theme`: Yaru-wartybrown icons.
- `backgrounds/`: six library wallpapers. Press `Super + Ctrl + Space` to browse them.

## Install

```bash
omarchy theme install https://github.com/grant018/omarchy-library-theme
omarchy theme set library
```

That gives you the colors, icons and wallpapers right away. The glass look needs one more step.

## Turning on the glass look

Omarchy doesn't load Lua from a theme installed with `omarchy theme install`.
`hyprland.lua` runs inside Hyprland, so Omarchy skips the file for any theme
folder that is a git clone, and the theme falls back to Omarchy's default
window style. Read `hyprland.lua` first: it only sets gaps, borders, rounding,
blur, opacity and animations. Then pick one of these:

**Keep updates (recommended).** Clone the theme somewhere of your own and link it in.
Omarchy trusts a linked folder as your own:

```bash
omarchy theme remove library   # only if you installed it with `omarchy theme install`
git clone https://github.com/grant018/omarchy-library-theme ~/src/omarchy-library-theme
ln -s ~/src/omarchy-library-theme ~/.config/omarchy/themes/library
omarchy theme set library
```

To update later, run `git -C ~/src/omarchy-library-theme pull`, then `omarchy theme set library`.

**Simplest.** Make the installed copy your own by removing its git history.
Omarchy then stops updating the theme for you:

```bash
rm -rf ~/.config/omarchy/themes/library/.git
omarchy theme set library
```

## Tweaking

Change a value in `hyprland.lua` and run `omarchy theme set library` to see it.
Anything you set in `~/.config/hypr/looknfeel.lua` loads after the theme, so your
own settings always win.
