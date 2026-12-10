# TDBU Blind Card Plus

A Home Assistant dashboard card for **top-down/bottom-up (TDBU) blinds**, made for **MotionBlinds**.

MotionBlinds counts both rails from the bottom of the window, so `100` is the top of the window for the top rail too. The card reads the blinds that way by default and shows each window as it really is. It also works with other TDBU blinds, such as Hunter Douglas PowerView: set `invert_top: false` for those.

Each window gets one picture you can drag. The big **Both** window moves both blinds in the window together, and the small **Left** and **Right** windows move one blind at a time. Buttons always work on the whole room, and an open door only stops the blind from going *down*.

Make it look like your own blinds: pick the colours of the fabric, rails and frame, and how much light the fabric lets through. The glass shows the sky outside, following the sun from day to sunset to night, and turns greyer when it rains if you add a weather entity. Raindrops, snowflakes and hailstones then show on the glass too.

<a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=sebastiaan001&repository=tdbu-blind-card-plus&category=plugin" target="_blank" rel="noreferrer noopener"><img src="https://my.home-assistant.io/badges/hacs_repository.svg" alt="Open your Home Assistant instance and open this repository in HACS." /></a>

![Three MotionBlinds windows in one card, with the whole-house header, in the light theme](images/overview-light.png)

<p align="center">
  <img src="images/phone-dark.png" alt="The same MotionBlinds windows on a phone in dark mode" width="300">
  &nbsp;&nbsp;
  <img src="images/editor.png" alt="The visual editor in Home Assistant" width="380">
</p>

![The same blind through the day: light blue by day, orange at sunset, purple-blue at dusk, dark blue at night, and greyer in rain and clouds](images/sky.png)

> **About this fork.** TDBU Blind Card Plus is based on [TDBU Blind Card](https://github.com/WackeySSL/tdbu_blind_card) by WackeySSL (Apache License 2.0), which was made for Hunter Douglas PowerView. Plus adds:
>
> - MotionBlinds counting by default (`invert_top`), switchable for the whole card or per room ([#3](https://github.com/WackeySSL/tdbu_blind_card/issues/3), offered upstream as [PR #4](https://github.com/WackeySSL/tdbu_blind_card/pull/4))
> - Editor fixes: button data and entities are kept, standard button names fixed (offered upstream as [PR #5](https://github.com/WackeySSL/tdbu_blind_card/pull/5))
> - Translations in Dutch, German, French, Spanish, Italian, Polish, Swedish, Norwegian and Portuguese (the original has English and Danish)
> - Your own colours for fabric, rails and frame, and the fabric's opacity, for the whole card or per room
> - Glass that follows the sun and, optionally, the weather, with raindrops, snowflakes and hailstones
> - "Moving…" is only shown while a blind keeps reporting, so it no longer sticks when the bridge misses the end of a move
>
> It uses its own card name, `custom:tdbu-blind-card-plus`, so it can run next to the original. All changes are listed in the [changelog](#changelog).

## Contents

- [Features](#features)
- [Installation](#installation)
- [Set it up with the visual editor](#set-it-up-with-the-visual-editor)
- [How the positions work](#how-the-positions-work)
- [YAML reference](#yaml-reference)
- [Examples](#examples)
- [Doors and windows](#doors-and-windows)
- [Upgrading from version 1](#upgrading-from-version-1)
- [Troubleshooting](#troubleshooting)
- [Changelog](#changelog)

## Features

- **Made for MotionBlinds.** Both rails are read the way MotionBlinds reports them, and "Moving…" goes away on its own when the bridge misses the end of a move. Tested with MotionBlinds through the Motionblinds Matter bridge.
- **Drag the rails.** Drag the top and bottom rails in the window picture. While you drag, the card shows how much of the window is covered. With the keyboard, focus a rail and use the arrow keys (5%), Page Up/Down (20%) or Home/End (all the way).
- **Two blinds in one window.** "Both" moves the left and right blinds together. "Left" and "Right" move one blind. When the two blinds stand differently, the big window shows each side as it really is.
- **Buttons for the whole room.** Use the standard Up · Stop · Down buttons, or make your own: run a script, activate a scene, or move to fixed positions.
- **Door and window safety.** If the door behind a blind is open, the bottom rail can't be moved down, by dragging or with a button. You can still move it up.
- **One room or the whole house.** Use one card per room, or put every room in a single card, grouped by floor. The whole-house header has *All up* and *All down* buttons and shows how many rooms are down.
- **Your own colours.** Set the fabric, rail and frame colours to match your blinds, and how much light the fabric lets through, for the whole card or per room.
- **A window that shows the sky.** The glass follows the sun: light blue by day, orange at sunrise and sunset, dark blue at night. Add a weather entity and clouds, rain and fog make it greyer, with raindrops, snowflakes or hailstones on the glass.
- **Visual editor.** You can set up everything without YAML. Pick blinds, sensors and scripts from lists, and add, remove and reorder rooms and buttons.
- **Light and dark themes**, phone and desktop layouts, and English, Danish, Dutch, German, French, Spanish, Italian, Polish, Swedish, Norwegian and Portuguese text. The card follows your Home Assistant language.

## Installation

### HACS (recommended)

1. Open **HACS** in Home Assistant.
2. Open the menu (⋮) at the top right and choose **Custom repositories**.
3. Add `https://github.com/sebastiaan001/tdbu-blind-card-plus` with the type **Dashboard**.
4. Search for **TDBU Blind Card Plus**, open it and choose **Download**.
5. Reload your browser. On the phone app, pull down to refresh, or clear the app's frontend cache.

HACS adds the resource for you.

### Manual

1. Download `tdbu_blind_card_plus.js` from the [latest release](https://github.com/sebastiaan001/tdbu-blind-card-plus/releases/latest).
2. Copy it to `/config/www/tdbu_blind_card_plus.js`.
3. Go to **Settings → Dashboards → ⋮ → Resources → Add resource**. Enter the URL `/local/tdbu_blind_card_plus.js`, choose the type **JavaScript module**, and save.
4. Reload your browser.

## Set it up with the visual editor

1. Open a dashboard, choose **Edit dashboard**, and then **Add card**.
2. Search for **TDBU Blind Card Plus**.
3. For each room:
   - **Bottom rail** and **Top rail**: pick the cover entities for the window. If the window has two blinds, pick a [cover group](https://www.home-assistant.io/integrations/cover.group/) here so "Both" moves them together.
   - **Two blinds in the window**: pick the left and right blind's own entities. This adds the small Left and Right windows.
   - **Top rail reports 100 at the top of the window**: leave it on for MotionBlinds. Turn it off for blinds such as Hunter Douglas PowerView.
   - **Door / window sensor** and **Door is behind**: pick the sensor and the blind it sits behind.
   - **Buttons**: leave them as they are for Up · Stop · Down, or add your own.
4. To put several rooms in one card, use **Add room**. Rooms with the same **Floor** are grouped under one heading. Turn on **Show whole-house header** to get All up and All down.

## How the positions work

MotionBlinds gives both rails a position counted from the bottom of the window:

| Rail | Entity | Position |
| --- | --- | --- |
| Top rail | `top` (the "top" cover) | `100` = rail at the top of the window, `0` = rail at the bottom |
| Bottom rail | `bottom` (the "bottom" cover) | `100` = blind fully up, `0` = blind fully down |

The card reads the blinds this way by default (`invert_top` is on).

### Hunter Douglas PowerView and others

Some integrations, such as Hunter Douglas PowerView, count the top rail from the top of the window: `0` is the top. Turn off `invert_top` for the whole card, or for one room (in the editor: **Top rails report 100 at the top of the window** under General, or the same switch in a room). A room's own setting wins over the card's.

### Button positions

Button positions in the card config always count the top rail from the top of the window, whatever the blind reports:

| Rail | Button position |
| --- | --- |
| Top rail | `top: 0` = rail at the top of the window, `top: 100` = rail at the bottom |
| Bottom rail | `bottom: 100` = blind fully up, `bottom: 0` = blind fully down |

So *fully down* is `top: 0, bottom: 0`, and *fully up* is `top: 0, bottom: 100`. Blinds that only move from the bottom need just `bottom`.

## YAML reference

### Card

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | string | **required** | `custom:tdbu-blind-card-plus` |
| `rooms` | list | **required** | One or more rooms, see below |
| `title` | string | `Whole house` | Title of the whole-house header |
| `show_header` | boolean | `true` with 2+ rooms | Show the whole-house header |
| `all_up` | entity | – | Script or scene for the **All up** button |
| `all_down` | entity | – | Script or scene for the **All down** button |
| `menu` | list | – | Extra items in the header's ⋯ menu: `name`, `icon`, `entity` (script, scene or automation) and optional `data` |
| `icon` | icon | `mdi:home` | Icon of the whole-house header |
| `language` | string | your HA language | `en`, `da`, `nl`, `de`, `fr`, `es`, `it`, `pl`, `sv`, `nb` or `pt`. Forces the card's language |
| `fabric_color`, `rail_color`, `frame_color` | colour | theme colours | Colours of the fabric, the rails and the window frame, as `"#rrggbb"` or any CSS colour. Each room can set its own. See [Your own colours](#your-own-colours) |
| `sun_glass` | boolean | `true` | The glass follows the sun (`sun.sun`). Set `false` to use `glass_color` or the theme colour instead |
| `weather` | entity | – | Weather entity. Clouds, rain, fog and snow make the glass greyer (with `sun_glass`), and rain, snow and hail show on the glass |
| `rain_drops` | boolean | `true` | Raindrops, snowflakes and hailstones on the glass, when `weather` is set. Set `false` to leave them out |
| `glass_color` | colour | theme colour | Fixed glass colour, used when `sun_glass` is `false`. Each room can set its own |
| `fabric_opacity` | number | `100` | How solid the fabric looks, `10` to `100`. `100` = blackout; lower lets the window show through, like a light-filtering fabric. Each room can set its own |
| `invert_top` | boolean | `true` | Top rails report `100` at the top of the window, as MotionBlinds does. Set `false` for blinds such as Hunter Douglas PowerView. Applies to every room. See [How the positions work](#how-the-positions-work) |

### Room

| Option | Type | Description |
| --- | --- | --- |
| `name` | string | Room name. Defaults to the blind's friendly name |
| `icon` | icon | Room icon |
| `floor` | string | Rooms with the same floor are grouped under one heading |
| `floor_icon` | icon | Icon for the floor heading (set it on the floor's first room) |
| `bottom` | entity | Bottom rail of the window (a cover, or a cover group for two blinds). **Required**, unless both `left_bottom` and `right_bottom` are set |
| `top` | entity | Top rail of the window (a cover or cover group). Leave it out for bottom-up blinds |
| `invert_top` | boolean | Set it for one room when it differs from the card: `false` for a top rail that reports `0` at the top of the window, such as PowerView. Applies to `top`, `left_top` and `right_top` |
| `fabric_color`, `rail_color`, `frame_color`, `glass_color`, `fabric_opacity` | colour / number | This room's own colours and opacity. Leave them out to use the card's |
| `left_bottom`, `left_top` | entity | The left blind's own entities |
| `right_bottom`, `right_top` | entity | The right blind's own entities |
| `left_name`, `right_name` | string | Labels under the small windows. Default: Left / Right |
| `door` | entity | `binary_sensor` that is `on` when the door or window is open |
| `door_side` | string | `both` (default), `left` or `right`: the blind the door sits behind |
| `buttons` | list | Buttons for the room. Leave it out for Up · Stop · Down. `[]` shows no buttons |

### Button

| Option | Type | Description |
| --- | --- | --- |
| `name` | string | Button text |
| `icon` | icon | Button icon |
| `script` | entity | Script to run |
| `entity` | entity | Scene, script, button or automation to run instead of `script` |
| `position` | map | Move the room's blinds: `top` and/or `bottom`, see [Button positions](#button-positions) |
| `action` | string | `stop`: stop all blinds in the room |
| `door_check` | boolean | Block the button while the door is open. Buttons with `position` work this out themselves. Set it on scripts and scenes that move the blind down |
| `data` | map | Variables passed to a script, or data for an automation |

## Examples

### One MotionBlinds blind, standard buttons

```yaml
type: custom:tdbu-blind-card-plus
rooms:
  - name: Office
    top: cover.office_top
    bottom: cover.office_bottom
```

### Hunter Douglas PowerView (top rail counted from the top)

```yaml
type: custom:tdbu-blind-card-plus
invert_top: false         # every room below
rooms:
  - name: Living room
    top: cover.living_top
    bottom: cover.living_bottom
  - name: Study
    top: cover.study_top
    bottom: cover.study_bottom
  - name: Bedroom         # a MotionBlinds blind in the same card
    top: cover.bedroom_top
    bottom: cover.bedroom_bottom
    invert_top: true
```

### Two blinds in one window, with a terrace door

```yaml
type: custom:tdbu-blind-card-plus
rooms:
  - name: Living room
    icon: mdi:sofa
    top: cover.living_top            # cover group: both top rails
    bottom: cover.living_bottom      # cover group: both bottom rails
    left_top: cover.living_left_top
    left_bottom: cover.living_left_bottom
    right_top: cover.living_right_top
    right_bottom: cover.living_right_bottom
    door: binary_sensor.terrace_door
    door_side: right
    buttons:
      - name: Up
        icon: mdi:arrow-collapse-up
        position: { top: 0, bottom: 100 }
      - name: Privacy
        icon: mdi:arrow-collapse-down
        position: { top: 50, bottom: 0 }
      - name: Down
        icon: mdi:arrow-collapse-down
        position: { top: 0, bottom: 0 }
```

### Your own colours

Make the card look like your blinds. Here a light grey, light-filtering fabric with black rails and frame, and a dark blue blackout blind in the bedroom:

```yaml
type: custom:tdbu-blind-card-plus
fabric_color: "#d9d9d6"
rail_color: "#151515"
frame_color: "#151515"
fabric_opacity: 70
rooms:
  - name: Living room
    bottom: cover.living_room_bottom
    top: cover.living_room_top
  - name: Bedroom
    bottom: cover.bedroom_bottom
    top: cover.bedroom_top
    fabric_color: "#3b4a6b"
    fabric_opacity: 100
```

In the visual editor, open **Colours** and turn on **Use own colours** to get a colour picker for each part and a slider for the fabric's opacity. Each room has the same under **Own colours for this room**. Turn the switch off to go back to the theme colours.

**Glass and the sun.** By default the glass shows the sky: light blue by day, an orange glow when the sun is near the horizon, purple-blue at dusk and dark blue at night. It uses the `sun.sun` entity that Home Assistant has by default. Add `weather: weather.home` (or pick it in the editor under **Sky and weather**) and the glass turns greyer with clouds, rain, fog or snow. Raindrops show on the glass when it rains (more and bigger when it pours), snowflakes when it snows and hailstones with hail. Turn **Drops on the glass** off (`rain_drops: false`) if you don't want them. Turn **Glass follows the sun** off (`sun_glass: false`) for a fixed `glass_color`.

![Raindrops, heavy rain, rain at night, snowflakes and hailstones on the glass](images/weather.png)

You can also set the colours in a theme with `tdbu-fabric-color`, `tdbu-rail-color` and `tdbu-frame-color`. Colours set on the card win over the theme.

### The whole house, grouped by floor, with your own scripts

```yaml
type: custom:tdbu-blind-card-plus
title: Whole house
all_up: script.blinds_all_up
all_down: script.blinds_all_down
menu:
  - name: Update positions
    icon: mdi:update
    entity: automation.blinds_update_positions
    data: { skip_condition: true }
rooms:
  - name: Kitchen
    icon: mdi:chef-hat
    floor: Ground floor
    floor_icon: mdi:home-floor-0
    bottom: cover.kitchen_bottom
    left_bottom: cover.kitchen_left
    right_bottom: cover.kitchen_right
  - name: Dining room
    icon: mdi:silverware-variant
    floor: Ground floor
    top: cover.dining_top
    bottom: cover.dining_bottom
    door: binary_sensor.dining_door
    buttons:
      - { name: Up, icon: mdi:arrow-collapse-up, script: script.dining_up }
      - { name: Down, icon: mdi:arrow-collapse-down, script: script.dining_down, door_check: true }
  - name: Bedroom
    icon: mdi:bed
    floor: First floor
    floor_icon: mdi:home-floor-1
    top: cover.bedroom_top
    bottom: cover.bedroom_bottom
```

## Doors and windows

When `door` is `on`:

- the room shows a **Door open** label;
- the bottom rail can't be dragged lower, in "Both" or on the door's side (`door_side`). Up still works;
- buttons that would move the blind down show a lock, and the card says why when you press them. Buttons with `position` work this out themselves. For scripts and scenes, set `door_check: true`;
- **All down** says which rooms are skipped. Your script decides whether they are actually skipped, so add the door check to the script as well.

The card only blocks what it sends itself. Automations and scripts still need their own door checks.

## Upgrading from version 1

This section is about the original card. **TDBU Blind Card Plus does not register the version 1 name** `tdbu-mushroom-style-card`; set `type: custom:tdbu-blind-card-plus` and the old options are still converted automatically. Version 1 was made for PowerView, so a converted card gets `invert_top: false`.

### What changes

| Version 1 | Version 2 |
| --- | --- |
| `type: custom:tdbu-mushroom-style-card` | `type: custom:tdbu-blind-card-plus`. Plus does not register the old type, so change it in your YAML |
| One card per blind | One card per room, or the whole house in one card |
| An open door locked the whole card | An open door only stops the blind from going **down**. Up still works |
| `show_buttons` (up, stop, down on the left) | Buttons under the window. Standard: Up · Stop · Down |
| `slider_width` | Not used. The window picture sizes itself |
| No visual editor | Visual editor |

### Step by step

1. **Update the card.** In HACS, open TDBU Blind Card and download version 2.0.0. If you installed it manually, replace `tdbu_blind_card.js` and add `?v=2` to the resource URL so browsers fetch the new file.
2. **Reload the browser.** On phones, refresh or clear the frontend cache in the app. Your existing cards now run on version 2.
3. **Optional: switch to the new format.** Open an old card in the editor and press **Save**, and it's stored in the new format. Or change the YAML yourself:

| Version 1 | Version 2 |
| --- | --- |
| `name: Kitchen` | `rooms: [{ name: Kitchen, … }]` |
| `entity_bottom: cover.x_bottom` | `bottom: cover.x_bottom` |
| `entity_top: cover.x_top` | `top: cover.x_top` |
| `disable_if_sensor_open: binary_sensor.door` | `door: binary_sensor.door` |
| `show_buttons: false` | `buttons: []` |
| `slider_width: 100px` | Remove it |

Before:

```yaml
type: custom:tdbu-mushroom-style-card
name: Kitchen blind
entity_top: cover.kitchen_top
entity_bottom: cover.kitchen_bottom
disable_if_sensor_open: binary_sensor.kitchen_door
show_buttons: true
slider_width: 100px
```

After:

```yaml
type: custom:tdbu-blind-card-plus
rooms:
  - name: Kitchen blind
    top: cover.kitchen_top
    bottom: cover.kitchen_bottom
    door: binary_sensor.kitchen_door
```

4. **Optional: combine blinds.** If two old cards were the left and right blind of one window, put them in one room. Use `left_*` and `right_*` for the two blinds, and a [cover group](https://www.home-assistant.io/integrations/cover.group/) for `top` and `bottom` (see the [example](#two-blinds-in-one-window-with-a-terrace-door)).

## Troubleshooting

- **"Custom element doesn't exist: tdbu-blind-card-plus"**: the resource isn't loaded. Check **Settings → Dashboards → Resources**, then reload the browser and clear the cache. Version 1.0.x registered a different name than its README said; 2.0.0 fixes that ([#1](https://github.com/WackeySSL/tdbu_blind_card/issues/1)).
- **The rails are upside down**: check that `top` and `bottom` aren't swapped. The top rail uses the top entity.
- **Only the top rail moves the wrong way, or a closed blind shows as "Up"**: the card counts your top rail the wrong way round. MotionBlinds needs `invert_top` on, which is the default. PowerView needs `invert_top: false` on the card or the room ([#3](https://github.com/WackeySSL/tdbu_blind_card/issues/3)).
- **A MotionBlinds window shows the wrong position after a move**: the card shows what Home Assistant reports. The Motionblinds Matter bridge sometimes misses the last position of a move. "Moving…" then goes away after 2 minutes, but the position stays at the bridge's last report until the next update.
- **The door doesn't block anything**: the sensor must be `on` when the door is open (device class door, window or opening).
- **Something else**: add `debug: true` to the card, and every command it sends is written to the browser console. Then [open an issue](https://github.com/sebastiaan001/tdbu-blind-card-plus/issues).

## Changelog

### 1.6.0

- Editor: sun, weather and drops are grouped under **Sky and weather**, and **Door is behind** only shows once a door sensor is picked.
- The ⋯ menu also closes when you click outside the card.
- Keyboard: Page Up/Down move a rail 20%, Home/End all the way, next to the arrow keys.
- Fix: the "Documentation" link in the card picker pointed to the original card; it now opens this repository.
- Fix: error messages now name the card `tdbu-blind-card-plus`, as in your dashboard YAML.
- Fix: the card stops its timers when you leave the dashboard, and picks up again when you come back.
- Fix: in the editor, turning a room's own colours on or off no longer drops that room's `invert_top`.

### 1.5.0

- Drops on the glass: raindrops when it rains (more and bigger when it pours), snowflakes when it snows, hailstones with hail. They only show on the open part of the window, not through the fabric. Needs the `weather` entity; turn it off with `rain_drops: false`.
- The `weather` entity also works with `sun_glass: false`, for the drops only.

### 1.4.0

- The glass follows the sun: light blue by day, orange at sunrise and sunset, dark blue at night. On by default; turn it off with `sun_glass: false`.
- Optional `weather` entity: clouds, rain, fog and snow make the glass greyer.
- `glass_color` for a fixed glass colour when the sun is off, for the whole card or per room.

### 1.3.0

- Your own colours: `fabric_color`, `rail_color` and `frame_color` for the whole card or per room, with colour pickers in the visual editor. Without them the card looks as before.
- `fabric_opacity`: make the fabric see-through (light-filtering) or solid (blackout), for the whole card or per room.
- Theme variables `tdbu-rail-color` and `tdbu-frame-color`, next to the existing `tdbu-fabric-color`.

### 1.2.0

- New languages for the card and the editor: German, French, Spanish, Italian, Polish, Swedish, Norwegian and Portuguese. Norwegian also works with `no` and `nn`.

### 1.1.0

- Made for MotionBlinds: `invert_top` is now on unless you set it to `false`. **PowerView users: add `invert_top: false` to the card.** Cards converted from version 1 get `invert_top: false` by themselves.
- README written for MotionBlinds first, with new screenshots.
- The repository is now `sebastiaan001/tdbu-blind-card-plus`.

### 1.0.0

First release of TDBU Blind Card Plus, based on TDBU Blind Card 2.0.1.

- Own card name `custom:tdbu-blind-card-plus` and file `tdbu_blind_card_plus.js`, so it can run next to the original. The version 1 name `tdbu-mushroom-style-card` is not registered.
- Editor: button data and entities are kept when you edit a button, and the standard button names are fixed.
- Dutch translation (card and editor).
- "Moving…" is only shown while the blind has reported in the last 2 minutes. Some integrations (MotionBlinds via Matter) leave a blind on opening/closing long after it stopped.
- New option `invert_top`, for the whole card or per room, for top rails that report `100` at the top of the window, such as MotionBlinds ([#3](https://github.com/WackeySSL/tdbu_blind_card/issues/3)). Also in the visual editor.

### Original TDBU Blind Card (WackeySSL)

The versions below are from the original card that this one is based on.

#### 2.0.1

- Release made after the HACS validation passed, as required for the HACS default list. The card is the same as 2.0.0.

#### 2.0.0

- New card `custom:tdbu-blind-card`: one window per room with draggable rails, "Both" plus Left and Right.
- Visual editor.
- Several rooms in one card, grouped by floor, with a whole-house header (All up, All down and an ⋯ menu).
- Buttons can run scripts and scenes, move to positions or stop. Standard buttons: Up · Stop · Down.
- An open door only stops the blind from going down, and only on the door's side.
- English and Danish.
- Version 1 cards keep working. The old type is converted automatically.
- Fixes "Custom element not found: tdbu-blind-card" ([#1](https://github.com/WackeySSL/tdbu_blind_card/issues/1)).
- HACS: the repository is now set up as a dashboard plugin.

#### 1.0.1, 1.0.0

- First versions: one blind per card, with up, stop and down buttons.

## License

[Apache License 2.0](LICENSE)
