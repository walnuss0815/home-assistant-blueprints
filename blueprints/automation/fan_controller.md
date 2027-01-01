# Fan Controller (Humidity, with runtime limits)

[![Open your Home Assistant instance and show the blueprint import dialog with a specific blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fwalnuss0815%2Fhome-assistant-blueprints%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Ffan_controller.yaml)

Turns a bathroom fan on at high humidity and off again once the room is dry or the maximum runtime is reached. Fans turned on by hand get the same limits, so a forgotten fan does not run all day.

- **Reference sensor:** optional, compares with another room instead of using fixed limits, so the fan does not run endlessly on humid days.
- **Room use:** optional, also starts the fan when a light or presence sensor has been on for a while.
- **Quiet hours and blocks:** optional, no automatic start at night or while a window is open.

No helpers are needed.

## Requirements

- Home Assistant 2024.10 or newer
- At least one humidity sensor and one fan (`fan` or `switch`)

## How it works

### Start

The fan starts when the highest humidity rises above the turn-on limit, or when the room has been in use for the start delay. If quiet hours or a block prevented the start, it starts when they end and the humidity is still high or the room is still in use.

### Stop

| Reason | Behavior |
| ------ | -------- |
| Dry and empty | The fan stops when the humidity is below the turn-off limit, the room is not in use, and both the overrun and the minimum runtime are over. |
| Maximum runtime | Always stops the fan. It may then stay off, see below. |
| Turned off by hand | It may then stay off, see below. |
| Block starts | Stops the fan at once. It may start again when the block ends. |

After the maximum runtime or a stop by hand, the next automatic start depends on the room at the moment of the stop:

- **Humidity not above the turn-on limit and room not in use:** the fan starts again as usual, e.g. the next time the humidity rises above the turn-on limit.
- **Otherwise, or if no humidity sensor is available:** the fan does not start automatically until the room has been dry and empty at the same time.

Turning it on by hand is always possible.

### Turned on by hand

In a dry, empty room the fan stops after the minimum runtime. Otherwise it stops as in the table above. This also works during quiet hours and blocks. Only a block that starts later stops it.

### Several fans

All fans of one automation act as one group with a shared runtime. For independent fans, create one automation each.

## Inputs

### Fans & humidity

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `fans` | yes | | Fans or switches of the room. |
| `humidity_sensors` | yes | | The highest value counts. Unavailable sensors are ignored. |
| `humidity_on` | no | 70 % | The fan starts above this humidity. |
| `humidity_off` | no | 60 % | The room counts as dry below this humidity. Must be lower than `humidity_on`. |

### Reference sensor

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `reference_sensor` | no | none | Humidity sensor in another room. Replaces the two limits above. While it is unavailable they are used again, and each fan start logs a warning. |
| `reference_on_offset` | no | 15 | The fan starts this many percentage points above the reference. |
| `reference_off_offset` | no | 5 | The room counts as dry below the reference plus this value. Must be lower than `reference_on_offset`. |

### Runtime

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `min_runtime` | no | 5 min | The fan runs at least this long, unless it is turned off by hand or by a block. |
| `overrun` | no | 10 min | How long the fan keeps running after the room is dry and empty. |
| `max_runtime` | no | 1 h | The fan is always turned off after this time, including the overrun. |

### Start by room use

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `room_entities` | no | none | Lights and motion, occupancy or presence sensors. The room is in use while any of them is on. |
| `room_delay` | no | 5 min | The fan starts when the room has been in use for this long. |

### Quiet hours & blocks

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `quiet_from` / `quiet_until` | no | `00:00:00` | No automatic start in this time, may span midnight. Same start and end disables quiet hours. |
| `block_entities` / `block_states` | no | none / `on` | While any entity has one of the states, the fan is not started automatically. When a block starts, a running fan is turned off. |

## Known limitations

- Minimum and maximum runtime are checked once per minute, so the fan can run up to a minute longer.
- If the room gets dry before the minimum runtime is over, the fan stops at the minimum runtime without the full overrun.
- If no humidity sensor is available, the fan runs until the maximum runtime.
- After a Home Assistant restart, or when a fan was unavailable, the runtime counts from zero.
- Saving this automation during the overrun drops the overrun timer. The fan then stops at the maximum runtime at the latest.
- If a room entity is already on when Home Assistant starts, it starts the fan only after the room was empty once.
- The automation uses its own "last triggered" time to remember that the fan must stay off. Running it by hand with "Run actions" clears that.
- A fan turned off by hand just below the turn-on limit starts again as soon as the humidity rises above it, even by a small change.
- A fan turned off by hand while a block is active may start again when the block ends.
