# zmk-config-kabuki

[ZMK](https://zmk.dev) firmware for **Kabuki**, a 30-key wireless split keyboard (Birdie 23332 + 2 thumbs per half, one smooth encoder per half, Seeed XIAO nRF52840). Built on mainline ZMK v0.3 by GitHub Actions.

## What's here now

The Kabuki boards don't exist yet, so this repo currently builds a **test version of Kabuki's 30-key layout for Narsil** (a Ferris Sweep: `cradio` shield on nice!nano v2). Narsil's 4 extra keys (both pinky tops, both inner bottoms) are dead on every layer, so it types exactly like Kabuki minus the encoders.

| File | What it is |
|---|---|
| `config/cradio.keymap` | The 30-key layout (6 layers, combos, home row mods) on Narsil's positions |
| `config/cradio.conf` | Keyboard name and Bluetooth profile count |
| `build.yaml` | Build targets: `cradio_left`, `cradio_right`, `settings_reset` |
| `config/west.yml` | Pins ZMK to v0.3 |

The Kabuki shield (`boards/shields/kabuki`), its keymap with encoder bindings, and the XIAO build targets come once the PCB pin map is final.

## Layout at a glance

- **Base:** Birdie with timeless home row mods (S N H / C A I), V and J on the pinky bottoms (hold for Sys).
- **Combos (one finger each):** D+F = Tab, hold for Num · W+' = Esc, hold for Sym · F+M = Q · '+G = X · both Shift thumbs = Caps Word.
- **Layers:** Nav (hold Space), Sym, Num, Fn (Nav + Num), Sys.

## Flashing Narsil

1. Open the latest run under **Actions** and download the `firmware` artifact.
2. Connect the left half by USB, double-tap its reset button, and copy `cradio_left-nice_nano_v2-zmk.uf2` onto the drive that appears. Repeat with the right half and `cradio_right-nice_nano_v2-zmk.uf2`.
3. Bluetooth pairings are kept (same board and ZMK version). If the halves stop talking to each other, flash `settings_reset` to both halves, then the normal files, and re-pair.

To go back, flash the UF2 files from [argenthand/zmk-config](https://github.com/argenthand/zmk-config).
