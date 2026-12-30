# ZHA IKEA RODRET dimmer

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwalnuss0815%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fzha_ikea_rodret_dimmer.yaml)

Controls lights with an IKEA RODRET dimmer on ZHA. Every button event can run custom actions instead.

| Button | Press | Double press | Hold | Release after hold |
| ------ | ----- | ------------ | ---- | ------------------ |
| On | Lights on | Custom actions (optional) | Dim up | Custom actions (optional) |
| Off | Lights off | Custom actions (optional) | Dim down | Custom actions (optional) |

## Requirements

- Home Assistant 2026.11 or newer. Older versions report releasing the Off button as releasing the On button.
- The ZHA integration
- An IKEA RODRET dimmer (E2201), shown in ZHA as `RODRET Dimmer` or `RODRET wireless dimmer`

Use one automation per remote.

## How it works

### Press

On turns the lights on without a brightness, so the light (or Adaptive Lighting) decides. To do something else, replace the action in "On - press" or "Off - press". Remove it to do nothing.

The default actions use the variable `light_target`, which holds the selected lights. You can use it as `target` in your own actions too.

### Hold

By default, holding a button dims the lights until release. "On - hold" and "Off - hold" can instead run the hold actions once, or repeat them until release with a pause of 0.5 seconds, for example to change the volume.

Dimming and repeating stop on release, on any other button press, or after 30 seconds in case the release is lost. Hold actions that run once are not stopped by the release.

### Double press

The remote does not report double presses, so the automation waits for a second press. With "use double press" on, a single press of that button is delayed by the double press time. The other button is not affected.

## Notes

- Holding On also turns on selected lights that are off, starting at a low brightness.
- Holding Off can turn lights off. Many lights then come back at the last, very low brightness on the next press of On.
- Three quick presses count as a double press and a single press.

## Inputs

### Remote & lights

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `remote` | yes | | IKEA RODRET dimmer connected through ZHA. |
| `lights` | no | none | Lights, areas, floors or labels to control. Leave empty for custom actions only. |

### On button and Off button

Each input exists for both buttons, starting with `on_` or `off_`.

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `on_press_actions` / `off_press_actions` | no | lights on / off | Actions to run on a single press. |
| `on_double_press` / `off_double_press` | no | `false` | Use double press. Delays a single press of this button. |
| `on_double_press_actions` / `off_double_press_actions` | no | none | Actions to run on a double press. |
| `on_hold_mode` / `off_hold_mode` | no | `dim` | Dim the lights (`dim`), run the hold actions once (`once`) or repeat them until release (`repeat`). |
| `on_hold_actions` / `off_hold_actions` | no | none | Actions for the hold modes `once` and `repeat`. |
| `on_release_actions` / `off_release_actions` | no | none | Actions to run on release after a hold. |

### Dimming & double press

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `dim_step` | no | `5` | Brightness change per step (%), about four steps per second. |
| `double_press_time` | no | `500` | Longest time between the two presses of a double press (ms). |
