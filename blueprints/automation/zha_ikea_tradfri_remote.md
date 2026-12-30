# ZHA IKEA TRADFRI remote control

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwalnuss0815%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fzha_ikea_tradfri_remote.yaml)

Controls lights with the five-button IKEA TRADFRI remote control on ZHA. Every button event can run custom actions instead.

| Button | Press | Double press | Hold | Release after hold |
| ------ | ----- | ------------ | ---- | ------------------ |
| Centre | All lights on or off | Custom actions (optional) | Custom actions (optional) | not reported by the remote |
| Dim up | One step brighter | Custom actions (optional) | Dim up | Custom actions (optional) |
| Dim down | One step darker | Custom actions (optional) | Dim down | Custom actions (optional) |
| Left | One step warmer | Custom actions (optional) | Warmer | Custom actions (optional) |
| Right | One step cooler | Custom actions (optional) | Cooler | Custom actions (optional) |

**Not tested on a real remote yet:** holding the centre button, and pressing, holding and releasing the arrows, follow the documented ZHA events only.

## Requirements

- Home Assistant 2026.11 or newer
- The ZHA integration
- An IKEA TRADFRI remote control (E1524 or E1810), shown in ZHA as `TRADFRI remote control`

Use one automation per remote.

## How it works

### Centre button

A press turns all lights off if any of them is on, otherwise it turns all on. They turn on without a brightness, so the light (or Adaptive Lighting) decides.

The remote reports a press as soon as the button is pushed, also when the push becomes a hold. The press actions therefore always run before the hold actions. To use only the hold, remove the action in "Centre - press".

### Dim buttons

A press changes the brightness by one step, holding dims until release.

- Dim up also turns on selected lights that are off, starting at a low brightness.
- Dim down can turn lights off. Many lights then come back at the last, very low brightness.

### Arrow buttons

A press changes the colour temperature by one step, holding changes it until release. Only lights that are on and support colour temperature are changed.

- All of these lights get the same value, starting from their average, within the range that all of them support.
- Lights showing a colour switch to white. If no light has a colour temperature yet, the change starts from 3000 K.

### Hold

Instead of the default, "hold" can run the hold actions once, or repeat them until release with a pause of 0.5 seconds, for example to change the volume.

Changing the light and repeating stop on release, on any other button press, or after 30 seconds in case the release is lost. Hold actions that run once are not stopped by the release. The release actions of the arrows only run if the arrow is released within 30 seconds.

### Double press

The remote does not report double presses, so the automation waits for a second press. With "use double press" on, a single press of that button is delayed by the double press time. The other buttons are not affected. On the dim and arrow buttons, two quick steps then count as a double press.

### Custom actions

The default actions use these variables. You can use them in your own actions too.

| Variable | Content |
| -------- | ------- |
| `light_target` | The selected lights, as `target` |
| `any_on` | Whether any selected light is on |
| `temp_target` | The selected lights that are on and support colour temperature, as `target` |
| `warmer_kelvin` / `cooler_kelvin` | Colour temperature one step warmer or cooler |

## Notes

- Status LEDs that are light entities count as lights when you select their area, floor, label or device. If one is always on, the centre button only turns lights off. Exclude it in the "Lights" input.
- Some remotes may report a held arrow as repeated presses. The arrow then changes the light in press steps, and its hold and release actions do not run.
- Three quick presses count as a double press and a single press.

## Inputs

### Remote & lights

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `remote` | yes | | IKEA TRADFRI remote control connected through ZHA. |
| `lights` | no | none | Lights, devices, areas, floors or labels to control. Leave empty for custom actions only. |

### Centre button

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `centre_press_actions` | no | all lights on or off | Actions to run on a single press. |
| `centre_double_press` | no | `false` | Use double press. Delays a single press of this button. |
| `centre_double_press_actions` | no | none | Actions to run on a double press. |
| `centre_hold_actions` | no | none | Actions to run once per hold, after the press actions. |

### Dim up, Dim down, Left and Right button

Each input exists for all four buttons, starting with `up_`, `down_`, `left_` or `right_`.

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `*_press_actions` | no | one step | Actions to run on a single press. |
| `*_double_press` | no | `false` | Use double press. Delays a single press of this button. |
| `*_double_press_actions` | no | none | Actions to run on a double press. |
| `*_hold_mode` | no | `dim` (`up_`, `down_`) or `temperature` (`left_`, `right_`) | Change the light (default), run the hold actions once (`once`) or repeat them until release (`repeat`). |
| `*_hold_actions` | no | none | Actions for the hold modes `once` and `repeat`. |
| `*_release_actions` | no | none | Actions to run on release after a hold. |

### Steps & double press

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `dim_press_step` | no | `10` | Brightness change per press (%). |
| `dim_hold_step` | no | `5` | Brightness change per step while held (%), about four steps per second. |
| `temp_press_step` | no | `250` | Colour temperature change per press (K). |
| `temp_hold_step` | no | `100` | Colour temperature change per step while held (K), about four steps per second. |
| `double_press_time` | no | `500` | Longest time between the two presses of a double press (ms). |
