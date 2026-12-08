# ESPHome N-Gang Smart Switch

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![ESPHome](https://img.shields.io/badge/ESPHome-Compatible-brightgreen.svg)](https://esphome.io/)
[![Home Assistant](https://img.shields.io/badge/Home%20Assistant-Blueprint-41BDF5.svg)](https://www.home-assistant.io/)

A complete, hardware-agnostic **ESPHome Package + Home Assistant Blueprint** solution for **1-, 2-, 3-, and 4-gang smart wall switches** (including budget Tuya/Beken BK7231N/T, ESP8266, and ESP32-based switches).

Turn inexpensive N-gang wall switches into smart scene controllers with **zero hardcoded target entities on the device**, automatic **LED-to-target state synchronization**, **multi-click gesture detection**, and **automatic offline hardware fallback**.

---

## Features

* **N-Gang Scalability (1 to 4 Gangs):** Use the exact same reusable ESPHome gang package (`wall_switch_gang.yaml`) across 1-, 2-, 3-, and 4-gang switches—just pass the gang number and GPIO pins.
* **4 Gesture Types per Button:** Native ESPHome `event` entities (`click`, `double_click`, `long_click`, `long_double_click`) tuned on the microcontroller for crisp, jitter-free response.
* **Single & Multi-Target Control:** Map any button's single click to a single entity (`light.*`, `switch.*`, `fan.*`, `cover.*`) or multiple entities at once—or leave targets empty to use the button purely for custom actions/events.
* **Bidirectional LED Synchronization:** Automatically keeps each gang's physical relay/LED (`Switch 1`–`Switch 4`) synced with the live `on`/`off` state of its assigned target entities (including automatic resync on Home Assistant startup).
* **Automatic Offline Hardware Fallback:** When Home Assistant's API is unreachable (`api.connected` is `false`), single-clicking a button automatically falls back to toggling its local physical relay (`offline_fallback: "true"` by default).

---

## Repository Structure

```text
esphome-ngang-smart-switch/
├── blueprints/
│   └── automation/
│       └── esphome_ngang_switch.yaml      # Home Assistant 1–4 Gang Blueprint
├── packages/
│   └── wall_switch_gang.yaml              # Reusable ESPHome single-gang package
├── examples/
│   ├── 1gang_wall_switch.yaml             # 1-Gang example configuration
│   ├── 2gang_wall_switch.yaml             # 2-Gang example configuration
│   ├── 3gang_wall_switch.yaml             # 3-Gang example configuration
│   └── 4gang_wall_switch.yaml             # 4-Gang example configuration
├── LICENSE                                # GNU General Public License v3.0
└── README.md
```

---

## Quick Start

### Step 1: Import the Home Assistant Blueprint

Click the badge below to import the blueprint directly into your Home Assistant instance:

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fhmmmonteiro%2Fesphome-ngang-smart-switch%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fesphome_ngang_switch.yaml)

*Or manually copy `blueprints/automation/esphome_ngang_switch.yaml` into `/config/blueprints/automation/` and reload Automations.*

---

### Step 2: Configure Your ESPHome Wall Switch

You can import `wall_switch_gang.yaml` directly from GitHub using ESPHome's remote `packages:` feature (no manual file copying required), or via local `!include`.

#### Option A: Remote GitHub Package Import (Recommended)

```yaml
esphome:
  name: bedroom-switch
  friendly_name: Bedroom Switch

# Add your board, wifi, api, and ota sections here

packages:
  gang_1:
    url: github://hmmmonteiro/esphome-ngang-smart-switch
    file: packages/wall_switch_gang.yaml
    vars:
      gang: "1"
      button_pin: PA5
      relay_pin: PA6
    refresh: 1d

  gang_2:
    url: github://hmmmonteiro/esphome-ngang-smart-switch
    file: packages/wall_switch_gang.yaml
    vars:
      gang: "2"
      button_pin: PA4
      relay_pin: PB5
    refresh: 1d
```

#### Option B: Local `!include` Package Import

Copy `packages/wall_switch_gang.yaml` to `/config/esphome/packages/wall_switch_gang.yaml` and reference it locally:

```yaml
packages:
  gang_1: !include
    file: packages/wall_switch_gang.yaml
    vars:
      gang: "1"
      button_pin: PA5
      relay_pin: PA6
```

See the [`examples/`](examples/) folder for complete 1-, 2-, 3-, and 4-gang examples.

---

### Package Variables Reference

| Variable | Required | Default | Description |
| :--- | :---: | :---: | :--- |
| `gang` | Yes | — | Gang index (`"1"`, `"2"`, `"3"`, or `"4"`). Determines entity names (`Button 1`, `Switch 1`, etc.). |
| `button_pin` | Yes | — | GPIO pin connected to the physical push button (e.g., `PA5`, `GPIO12`). |
| `relay_pin` | Yes | — | GPIO pin connected to the relay / status LED (e.g., `PA6`, `GPIO13`). |
| `button_inverted` | No | `"true"` | Set to `"true"` for active-low (`INPUT_PULLUP` to GND) buttons, or `"false"` for active-high buttons. |
| `relay_inverted` | No | `"false"` | Set to `"true"` if your relay/LED logic is active-low. |
| `offline_fallback` | No | `"true"` | When `"true"`, single-clicking toggles the local physical relay if Home Assistant is disconnected. |

---

### Step 3: Create an Automation from the Blueprint

1. In Home Assistant, go to **Settings > Automations & scenes > Blueprints**.
2. Open **ESPHome N-Gang Smart Switch Controller (with LED Sync)** and click **Create Automation**.
3. For each gang you want to configure (all 4 gangs are optional):
   * Select the **Button X Event Entity** (`event.<switch_name>_button_x`).
   * Select **Switch X (Relay / LED)** (`switch.<switch_name>_switch_x`) if you want LED synchronization.
   * Pick one or more **Click Target(s)** (leave empty to use the button exclusively for custom actions/events).
   * Optionally add actions for **Double Click**, **Long Click**, and **Long Double Click**.
4. Click **Save**.

---

## Button Timing Reference

| Gesture | Timing Behavior |
| :--- | :--- |
| **`click`** | Press `30ms–450ms`, release for `350ms+` |
| **`double_click`** | Two quick presses (`≤450ms` each, `≤350ms` gap), release for `350ms+` |
| **`long_click`** | Press and hold for `700ms+` (fires immediately at `700ms`) |
| **`long_double_click`** | Quick tap (`≤450ms`), brief pause (`≤350ms`), then hold for `700ms+` |

---

## Hardware Compatibility

This project works with **any 1- to 4-gang smart wall switch (or in-wall relay module) capable of running ESPHome that uses direct GPIO pins** for its physical/touch buttons and relays (including ESP8266, ESP32/ESP32-C3, and LibreTiny BK7231N/BK7231T chips).

> **Note on TuyaMCU Switches:** This package **will not work out-of-the-box** with TuyaMCU-based switches (commonly found on dimmer switches or certain touch panels where a secondary MCU communicates over UART serial instead of direct GPIOs).

### Confirmed to Work On

| Manufacturer | Model | # of Gangs | Chip - HW Type - Board | Flashing Instructions |
| :--- | :--- | :---: | :--- | :--- |
| **Qoltec** | 52706 | 2 | `bk7231n` - `bk72xx` - `generic-bk7231n-qfn32-tuya` | TODO |

---

## License

This project is licensed under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details. Any derivative work or modified version distributed publicly must also be released under the GPL-3.0 license with source code available.
