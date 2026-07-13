[README.md](https://github.com/user-attachments/files/29954516/README.md)[Uploading # Razor E90 Scooter Dashboard

A custom LVGL dashboard for a Razor E90 electric scooter, built on the
ESP32-2432S028 ("Cheap Yellow Display" / CYD) — a 2.8" ESP32 dev board
with a built-in resistive touchscreen.

## Features

- **Speedometer** — arc + numeric readout, driven by a hall effect
  sensor on the wheel
- **Battery percentage** — via a resistor voltage divider reading the
  scooter's 12V lead-acid battery
- **Clock** — synced from WiFi/NTP once on boot, then free-runs
- **PIN lock screen** — shown on boot and after 30s of inactivity
- **Snake mini-game** — tap the icon on the dashboard to play

## Hardware

| Part | Notes |
|---|---|
| ESP32-2432S028 (CYD) | 2.8", 320×240, ILI9341/ST7789 variant, resistive touch |
| Hall effect sensor (A3144 or similar) | Mounted near the wheel, GPIO 27 |
| Small neodymium magnet | Mounted on the wheel, triggers the hall sensor once per revolution |
| Resistors: 100kΩ + 22kΩ | Voltage divider for battery sensing, GPIO 35 |
| (Recommended) 3.3V zener diode + 100nF capacitor | Protects GPIO 35 from voltage spikes/noise |

### Wiring

```
Hall sensor signal -> GPIO 27 (interrupt pin)

Battery voltage divider -> GPIO 35 (ADC input)
  Battery+ ---[R1: 100kΩ]---+---[R2: 22kΩ]--- Battery- / GND
                              |
                          GPIO 35
```

## Setup

1. **Install libraries** via Arduino Library Manager:
   - `TFT_eSPI` (Bodmer)
   - `XPT2046_Touchscreen` (Paul Stoffregen)
   - `lvgl` — **must be v8.3.x**, matching what SquareLine Studio exports below

2. **Copy `User_Setup.h`** into your `TFT_eSPI` library folder (overwrite the
   existing one). See notes below on display driver / inversion settings.

3. **Copy `lv_conf.h`** into your `lvgl` library folder.

4. **Copy your SquareLine-exported UI files** (`ui.c`, `ui.h`,
   `ui_helpers.c/h`, `ui_events.h`, and the `screens/` folder contents)
   into this same sketch folder.
   - In SquareLine Studio, project settings must be: **LVGL 8.3.11**,
     resolution **320×240**, board **"Arduino with TFT_eSPI"**.

5. **Create your secrets file:**
   ```
   cp secrets.h.example secrets.h
   ```
   Then edit `secrets.h` and fill in your own WiFi SSID/password and
   lock screen PIN. This file is gitignored and will never be committed.

6. **Arduino IDE board settings:**
   - Board: `ESP32 Dev Module`
   - Partition Scheme: `Default` (or `Huge APP` if flash is tight)
   - PSRAM: `Disabled` (this board doesn't have PSRAM)

7. Compile and flash (see Flashing Notes below if uploads fail partway).

## Flashing notes

This particular board would consistently fail mid-upload
("chip stopped responding," always at the same byte offset) with a
normal Arduino IDE upload — traced to a power-draw/stability issue
during long sustained writes, not a bad cable or corrupted binary.

**`flash_chunked.ps1`** works around this by splitting the compiled
binary into 32KB chunks and flashing them one at a time with a short
pause in between, letting the board's power supply recover between
writes. Usage:

```powershell
powershell -ExecutionPolicy Bypass -File .\flash_chunked.ps1
```

Close the Arduino IDE Serial Monitor first, or the COM port will be busy.

## Display notes

- If your screen shows a **white/inverted background**, try toggling
  `tft.invertDisplay(true/false)` in `setup()` — this board's panel
  needed it set to `false` specifically (opposite of what
  `TFT_INVERSION_ON` in `User_Setup.h` would do).
- If widgets are missing or only partially visible, double check your
  SquareLine project's canvas resolution matches **320×240** — widgets
  positioned outside that range simply won't be visible.

## Project structure

```
RazorE90_Dashboard.ino   — main sketch
lock_screen.h            — PIN lock screen (hand-written LVGL, not SquareLine)
snake_game.h             — Snake mini-game (hand-written LVGL, not SquareLine)
secrets.h.example        — template for WiFi + PIN config (copy to secrets.h)
flash_chunked.ps1         — chunked-upload workaround script
User_Setup.h              — TFT_eSPI display config for this board
ui.c / ui.h / ...         — SquareLine Studio export (not included here — see Setup)
```

## Status / TODO

- [ ] Hall sensor + magnet not yet physically mounted
- [ ] Battery voltage divider not yet wired
- [ ] `WHEEL_DIAMETER_INCHES` in the `.ino` needs to be measured against
      the actual wheel before speed readings are accurate
- [ ] Touch calibration constants (`TOUCH_MIN_X/Y`, `TOUCH_MAX_X/Y`) may
      need adjusting per-unit
README.md…]()
