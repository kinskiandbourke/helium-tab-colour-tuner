# Helium tab colour tuner

The active tab in the [Helium browser](https://helium.computer) is hard to tell apart from inactive tabs ([issue #1850](https://github.com/imputnet/helium/issues/1850)). This is a small tool that fixes it with a Chromium theme.

**[Open the tuner](https://kinskiandbourke.github.io/helium-tab-colour-tuner/)**

[![The tuner showing the Graphite dark preset, with a mock browser, contrast readout and colour pickers](screenshot.png)](https://kinskiandbourke.github.io/helium-tab-colour-tuner/)

Pick a preset or your own colours, watch a mock browser update as you drag, check the contrast ratio, then download a `manifest.json` you can load in Helium. It runs entirely in your browser. Nothing is uploaded.

## Quick fix: use a ready made preset

1. Click **Code**, then **Download ZIP**, and unzip it.
2. Open `chrome://extensions` in Helium and turn on **Developer mode**.
3. Click **Load unpacked** and select one folder inside `presets`.

| Preset | Folder | Active tab vs inactive tabs | Lowest tab text contrast |
|---|---|---|---|
| Our light blue | `presets/our-light-blue` | 1.61 to 1 | 13.03 to 1 |
| Classic grey | `presets/classic-grey` | 3.26 to 1 | 6.45 to 1 |
| Warm sand | `presets/warm-sand` | 3.08 to 1 | 6.70 to 1 |
| Graphite dark | `presets/graphite-dark` | 3.38 to 1 | 5.21 to 1 |
| Midnight blue | `presets/midnight-blue` | 3.29 to 1 | 5.47 to 1 |

For comparison, Helium's default tab colours were measured in the issue thread at 1.47 to 1 (dark) and 1.23 to 1 (light). WCAG AA asks for 3 to 1 between neighbouring interface parts and 4.5 to 1 for text.

## Make your own colours

1. Open the [tuner](https://kinskiandbourke.github.io/helium-tab-colour-tuner/) and adjust the colours.
2. Click **Download manifest.json** and put the file in an empty folder.
3. Load that folder with **Load unpacked** at `chrome://extensions`.

To change colours later, save a new `manifest.json` over the old one and click reload on the theme at `chrome://extensions`. Chromium only reads theme colours when a theme loads.

## Undo

Open `chrome://extensions` and remove the theme, or go to Settings, Appearance and reset to the default theme.

## Notes

- Graphite dark and Midnight blue are meant for dark mode. The other three suit light mode.
- This is a community workaround, not an official Helium feature. If Helium ships its own fix, remove the theme first.

## Credits

Based on the theme workaround posted by dinoflowers in the Helium issue thread. Built by [Kinski & Bourke](https://kinskiandbourke.com/helium-browser-review/#helium-tab-colour-tuner).
