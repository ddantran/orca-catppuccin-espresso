# Catppuccin Espresso

An Orca app theme and terminal theme: true-black OLED surfaces, the crisp `#e6e6e6` text of
Orca OLED, and the Catppuccin Mocha pastels for code and terminal colors.

- Surfaces are `#000000`; panes are separated by `#1f1f1f` hairline borders, as in Orca OLED.
- Code, links, diffs, git decorations and buttons use the Catppuccin Mocha palette.
- The terminal uses the Catppuccin Mocha ANSI colors on `#000000`.

## Use

Open the plugin in Settings → Plugins and click both **Use now** chips: **Catppuccin Espresso**
(the app theme) and the one with the terminal icon (the terminal theme).

## Develop

```sh
orca plugin validate .
orca plugin dev load .     # loads this folder into Orca; it reloads on save
orca plugin dev unload .
```

## Credits

Palette: [Catppuccin](https://github.com/catppuccin/catppuccin) (MIT). Surface and border tokens
follow [Orca OLED](https://github.com/stablyai/orca-plugins/tree/main/plugins/oled-theme) (MIT).
