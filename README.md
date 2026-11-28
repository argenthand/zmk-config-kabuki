# zmk-config-kabuki

[ZMK](https://zmk.dev) firmware for **Kabuki**, a 30-key wireless split keyboard (Birdie 23332 + 2 thumbs per half, one EC11 knob with push per half, Seeed XIAO nRF52840 per half). Built on mainline ZMK v0.3 by GitHub Actions. Hardware: [argenthand/kabuki-keyboard](https://github.com/argenthand/kabuki-keyboard).

| File | What it is |
|---|---|
| `boards/shields/kabuki/` | The Kabuki shield: per-half pin maps, 4 × 4 col2row matrix, 32-position transform, both knobs, XIAO battery pins |
| `config/kabuki.keymap` | The layout: 6 layers, combos, home row mods, knob turns and presses |
| `config/kabuki.conf` | Mouse scroll for the knobs, Bluetooth profile count |
| `build.yaml` | Build targets: `kabuki_left` (central), `kabuki_right`, `settings_reset`, all on `seeeduino_xiao_ble` |
| `config/west.yml` | Pins ZMK to v0.3 |
| `config/cradio.*` | The earlier Narsil test build of the same layout; no longer built |

## Layout at a glance

- **Base:** Birdie with timeless home row mods (S N H / C A I), V and J on the pinky bottoms (hold for Sys).
- **Combos (one finger each):** D+F = Tab, hold for Num · W+' = Esc, hold for Sym · F+M = Q · '+G = X · both Shift thumbs = Caps Word.
- **Layers:** Nav (hold Space), Sym, Num, Fn (Nav + Num), Sys.
- **Knobs:** scroll on Base (left = sideways, right = up/down); per-layer turns and presses are listed at the top of `config/kabuki.keymap`.

## Battery pins

The shield keeps the XIAO's P0.14 low at all times, so P0.31 (battery sense) never sees the full battery voltage while charging ([Seeed's warning](https://wiki.seeedstudio.com/battery_charging_considerations/)), and sets P0.13 low for the 100 mA charge current.

## Flashing

1. Open the latest run under **Actions** and download the `firmware` artifact.
2. Power switch OFF on both halves.
3. First time on each XIAO: connect it by USB, double-tap its reset button, and copy `settings_reset-seeeduino_xiao_ble-zmk.uf2` onto the drive that appears (`XIAO-SENSE`).
4. Double-tap reset again and copy `kabuki_left-seeeduino_xiao_ble-zmk.uf2` to the left half, `kabuki_right-seeeduino_xiao_ble-zmk.uf2` to the right half.
5. The halves find each other on their own; then pair **Kabuki** from the computer (left half = central).
