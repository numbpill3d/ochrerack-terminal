# Ochre Rack: Konsole and kitty

Warm terminal colours with an amber block cursor, for Konsole and kitty.

![screenshot-1-konsole.png](screenshots/screenshot-1-konsole.png)

Part of **[Ochre Rack](https://github.com/numbpill3d/ochrerack)**, a 2000s studio-sampler suite for KDE Plasma 6.

Terminal theme from the Ochre Rack suite.

- Colour scheme: khaki text on a warm charcoal well, muted ANSI colours tuned to the suite and an amber block cursor
- Konsole profile: Terminess Nerd Font 13 (falls back if you don't have it), 12 px margin, and an optional background with faint scanlines and an engraved plate
- kitty: the same 16 colours, cursor, font and background, plus tabs with an LED dot that lights amber on the active one

The archive has OchreRack.colorscheme, OchreRack.profile, ochrerack-bg.png and ochrerack.conf (kitty).

## Install

Konsole: copy OchreRack.colorscheme, OchreRack.profile and ochrerack-bg.png to ~/.local/share/konsole/, edit the Wallpaper= line in the profile to the full path of the PNG (or delete it), then pick the profile in Settings > Manage Profiles.
kitty: copy ochrerack.conf to ~/.config/kitty/, replace @HOME@ with your home path, and add  include ochrerack.conf  to kitty.conf.

Release archive: see [Releases](https://github.com/numbpill3d/ochrerack-terminal/releases).

## More screenshots

![screenshot-2-kitty.png](screenshots/screenshot-2-kitty.png)

## The Ochre Rack suite

| Part | Repo |
|---|---|
| Global Theme | [ochrerack-global](https://github.com/numbpill3d/ochrerack-global) |
| Plasma Style | [ochrerack-plasma](https://github.com/numbpill3d/ochrerack-plasma) |
| Window Decorations | [ochrerack-aurorae](https://github.com/numbpill3d/ochrerack-aurorae) |
| Colors | [ochrerack-colors](https://github.com/numbpill3d/ochrerack-colors) |
| Kvantum | [ochrerack-kvantum](https://github.com/numbpill3d/ochrerack-kvantum) |
| Icons | [ochrerack-icons](https://github.com/numbpill3d/ochrerack-icons) |
| Cursors | [ochrerack-cursors](https://github.com/numbpill3d/ochrerack-cursors) |
| Login Screen (SDDM) | [ochrerack-sddm](https://github.com/numbpill3d/ochrerack-sddm) |
| Splash Screen | [ochrerack-splash](https://github.com/numbpill3d/ochrerack-splash) |
| Konsole and kitty | [ochrerack-terminal](https://github.com/numbpill3d/ochrerack-terminal) |
| GTK Theme | [ochrerack-gtk](https://github.com/numbpill3d/ochrerack-gtk) |
| Wallpaper | [ochrerack-wallpaper](https://github.com/numbpill3d/ochrerack-wallpaper) |

Everything plus the build scripts: [ochrerack](https://github.com/numbpill3d/ochrerack).

## Changelog

- 1.0: first release.

## License

GPL-3.0-or-later. Made by splicer scorn (voidrane).
