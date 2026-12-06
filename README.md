![SkyWatch Card - now in the HACS default store](images/skywatch-banner.png)

# SkyWatch Card

A departure-board style Home Assistant card showing the nearest aircraft to your home, live.

![SkyWatch Card cycling through the filters, then opening the map and the information panel](images/skywatch-demo.gif)

<sub>Demo with sample flight data. Aircraft photo in the demo: Dan Wright via Pexels. In the card, live photos come from Planespotters.net.</sub>


- Airline name lit in its own brand colour, falling back to the callsign
- Where the flight departed and where it's going, with a calculated arrival time
- Callsign, aircraft type, registration, altitude, ground speed and distance from you
- Filter chips: LOCAL, COMMERCIAL, LIGHT, HELI, MIL
- **MAP** button (or tap anywhere on the card) for a live map, with the aircraft marker
  drawn as an airliner, light aircraft, helicopter or jet and rotated to its heading
- Map and marker switch between light and dark at sunrise and sunset
- **INFO** button for an information panel with a photograph of the actual aircraft, by registration
- Optional **Follow Me** (new in v1.1.0, **off by default**): a HOME / ME button that
  searches around your phone instead of your house. See [Follow Me](#follow-me-optional--off-by-default)

No account, no API key, no subscription. Free community ADS-B data and your own
Home Assistant home location.

## Quick start

About three minutes if you already use packages.

1. Copy [`skywatch.yaml`](skywatch.yaml) into `/config/packages/` and restart Home Assistant.
   New to packages? See [Install](#install).
2. Settings → **Marketplace** (HACS on Home Assistant 2026.10 and earlier), search
   **SkyWatch Card**, install it, then refresh your browser.
3. Edit a dashboard → **Add card** → search **SkyWatch Card**.

The full steps, including the recommended `recorder` exclusions, are under [Install](#install).

## Screenshots

Press **MAP** (or tap anywhere on the card) and a live map drops down beneath it. Press it again to close.

![Card with the map open](images/map.png)

The filter chips change what it looks for. Helicopters and military traffic are sparse, so
those two search much wider than the 25 nm local scan — the distance tells you how far away
it is.

| Light aircraft | Helicopter | Military |
|---|---|---|
| ![Light aircraft](images/light.png) | ![Helicopter](images/heli.png) | ![Military](images/military.png) |

Each category gets its own map marker, rotated to the aircraft's heading. Light aircraft,
military and many cargo flights have no published route, so those show "Route not published".
The military shot above was taken after sunset — the map and the marker follow `sun.sun`, so
they switch to dark together without any setting.

Press **INFO** for the full detail panel, including a photograph of that exact aircraft
matched by its registration, with the photographer credited and linking back to the
original.

<img src="images/info.png" width="420" alt="Aircraft information panel">

## Install

### 1. Sensors

Copy `skywatch.yaml` into your Home Assistant `packages` folder.

If you don't use packages yet, add this to `configuration.yaml` and create a folder
called `packages` beside it:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Restart Home Assistant. After a minute `sensor.nearest_plane` will show a callsign
(or the registration, if the aircraft sends no callsign), or `None` if the sky is quiet.

The raw sensors hold large attributes and should be kept out of the database.
Add this to `configuration.yaml`, merging it with any `recorder:` block you already have:

```yaml
recorder:
  exclude:
    entities:
      - sensor.nearest_plane_raw
      - sensor.nearest_plane_mil_raw
      - sensor.nearest_plane_wide_raw
```

#### Setup example

Your config folder should look like this:

```
/config
  configuration.yaml
  packages
    skywatch.yaml
```

A standard configuration.yaml with the SkyWatch lines added. The green lines (+) are the new ones. Leave out the + when you copy them, or copy from the blocks above.

```diff
 # Loads default set of integrations. Do not remove.
 default_config:

 # Load frontend themes from the themes folder
 frontend:
   themes: !include_dir_merge_named themes

 automation: !include automations.yaml
 script: !include scripts.yaml
 scene: !include scenes.yaml

+homeassistant:
+  packages: !include_dir_named packages
+
+recorder:
+  exclude:
+    entities:
+      - sensor.nearest_plane_raw
+      - sensor.nearest_plane_mil_raw
+      - sensor.nearest_plane_wide_raw
```

If you already have a `homeassistant:` or `recorder:` section, don't add a second one. Add the lines inside the ones you have:

```diff
 homeassistant:
   name: Home
   unit_system: metric
+  packages: !include_dir_named packages

 recorder:
   purge_keep_days: 10
+  exclude:
+    entities:
+      - sensor.nearest_plane_raw
+      - sensor.nearest_plane_mil_raw
+      - sensor.nearest_plane_wide_raw
```

Then go to Developer tools > YAML > Check configuration, and do a full restart.

### 2. Card

**Marketplace (Home Assistant 2026.11 and later):** Settings → **Marketplace**, search for
**SkyWatch Card**, open it and select **Install**. Reload your browser when it's done.

**HACS (Home Assistant 2026.10 and earlier):** SkyWatch Card is in the HACS default store.
Open HACS, search for **SkyWatch Card**, open it and select **Download**. Refresh your
browser when it's done.

[![Open in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=0xwilko&repository=skywatch-card&category=plugin)

**If it doesn't show up in the search:** in the Marketplace use **Add from link** with
`https://github.com/0xwilko/skywatch-card` (this needs a GitHub account connected in the
Marketplace). On HACS: three dots → Custom repositories → add the same link with type
*Dashboard* → install SkyWatch Card.

**Manual:** copy `skywatch-card.js` into `/config/www/`, then Settings → Dashboards →
three dots → Resources → Add resource, URL `/local/skywatch-card.js`, type
*JavaScript module*.

Add the card to a dashboard: Edit → Add card → search for **SkyWatch Card**. Or add it
by hand (Edit → Add card → Manual):

```yaml
type: custom:skywatch-card
```

## Card options

Everything can be set by point and click: edit the card and the settings screen shows the
title, Follow Me and the map look on top, with the rest under **Advanced**. In YAML every
option below is optional; these are the defaults.

```yaml
type: custom:skywatch-card
entity: sensor.nearest_plane
route_entity: sensor.nearest_plane_route
filter_entity: input_select.nearest_plane_filter
refresh_entity: sensor.nearest_plane_raw
refresh_interval: 15
title: SKYWATCH
map_zoom: 8
map_theme: auto      # auto | light | dark
# follow_entity: person.your_name   # optional - only needed for Follow Me (off by default)
```

`map_theme: auto` follows `sun.sun`, so the map is light by day and dark at night.

## Follow Me (optional — off by default)

**Follow Me is off by default.** Version 1.1.0 only adds the option for people who want it.
If you don't want it, you don't need to do anything: SkyWatch keeps searching around your
Home Assistant home location exactly as it does now, the card looks the same, and nothing
about your location changes. Nothing is switched on unless you set it up yourself and
press the button.

If you do want it, it lets SkyWatch show the nearest aircraft to wherever your phone is —
on holiday, at work, at an airshow — instead of only around your house.

**To set it up:**

1. Copy the v1.1.0 `skywatch.yaml` into your packages folder and restart Home Assistant.
   This adds a switch called **SkyWatch Follow Me**, which starts off.
2. Edit the card, open **Follow Me (optional, off by default)**, pick the person to
   follow from the list and select **Save**. No code needed.
3. A **HOME** button appears in the card's top bar. Tap it to switch to **ME**, and tap
   again to go back to **HOME**.

The button only appears when both steps are done. If you skip step 1, the card's settings
screen tells you the new `skywatch.yaml` is still needed. Leave the person empty and there
is no button at all.

Prefer YAML? Step 2 is the same as adding `follow_entity: person.your_name` in
**Show code editor**.

**What you'll see:**

- **HOME** — searching around your home location, as before.
- **ME** (amber) — searching around the person's phone. The map shows them instead of
  home, and the information panel says "mi from you".
- **ME · NO GPS** — switched on, but the phone hasn't sent a position yet (for example the
  Home Assistant Companion app has location turned off). SkyWatch keeps searching around
  home until a position arrives.

**Good to know:**

- The position comes from the person's phone through the Home Assistant Companion app
  (the same location `person.your_name` already shows in Home Assistant).
- There is one switch for the whole Home Assistant. If you turn it on, anyone who uses
  your dashboards sees SkyWatch following that person. Nobody outside your own Home
  Assistant can see it.
- Before the position is sent to adsb.fi it is rounded to 0.1 degrees — a square roughly
  11 km (7 miles) across, a little less east to west in the UK. Your exact position never
  leaves Home Assistant; it is only used there to work out which aircraft is nearest and
  how far away it is.
- Turning it back to **HOME** goes straight back to searching around your house.

## How the filters work

| Chip | What it searches |
|---|---|
| LOCAL | Nearest aircraft of any kind within 25 nm of home |
| COMMERCIAL | Nearest airliner or cargo flight within 25 nm |
| LIGHT | Nearest light aircraft within 25 nm |
| HELI | Nearest helicopter within 250 nm |
| MIL | Nearest military aircraft currently tracked, up to about 745 miles |

With Follow Me set to **ME**, "home" in this table means the followed person's position.

HELI and MIL search wider on purpose. Helicopters and military traffic are sparse, so a
25 nm search usually finds nothing; the distance shown tells you how far away it is.
The wide helicopter scan only runs while HELI is selected.

Changing filters costs no extra API call — the aircraft already fetched are re-sorted
locally.

## Scan radius

Set by `/dist/25` in the first URL block in `skywatch.yaml`, in nautical miles. It
appears twice in that block (once for home, once for Follow Me) — change both. The API allows up to 250. Larger radii return thousands of aircraft, so leave the
main scan small and let HELI and MIL do the wide searching.

## Roadmap

Setup currently needs a YAML package and a restart. A Home Assistant integration with a
proper config flow is in progress and will replace that step — install, answer a few
questions, done. The card itself won't change when that lands.

The YAML package is a normal, supported way to configure Home Assistant, not a
workaround. If you haven't used packages before, the steps above cover it from scratch.

## What to expect

- **Route not published** — the route database covers scheduled airline callsigns.
  Light aircraft, military, positioning and many cargo flights have no published route.
- **The arrival time is calculated, not scheduled.** It comes from the aircraft's
  current position and ground speed against the destination airport, in a straight line,
  so it usually runs a few minutes early of the real touchdown. It is not the airline's
  timetable.
- **Classification is a heuristic.** Categories come from the ADS-B emitter category, the
  military flag and the airline-style callsign pattern. It is right most of the time and
  will occasionally put an unusual aircraft in the wrong group.
- **Coverage varies.** Positions come from volunteer receivers. Low-level aircraft in
  thinly covered areas may not appear at all.
- Because the sensor carries `latitude` and `longitude`, the aircraft also shows on any
  Home Assistant map dashboard. Hide the entity there if you'd rather it didn't.

## Privacy

Your home coordinates are sent to adsb.fi as the centre of the search — that is how the
service returns nearby aircraft, and it is the only personal data involved. Callsigns of
nearby aircraft go to adsbdb for route lookups, and registrations to Planespotters when
you open the information panel. Nothing is sent anywhere else, and nothing is stored
outside your own Home Assistant.

**Follow Me is off by default** and changes none of this unless you turn it on. Only when
it is set to **ME** does the followed person's position go to adsb.fi instead of your home,
and it is rounded to 0.1 degrees (about 11 km / 7 miles) first. The exact position stays
in your Home Assistant. See [Follow Me](#follow-me-optional--off-by-default).

## Data sources

- Aircraft positions: [adsb.fi open data](https://github.com/adsbfi/opendata), free for
  personal, non-commercial use, rate limited to one request per second
- Routes and airline names: [adsbdb](https://www.adsbdb.com/)
- Aircraft photographs: [Planespotters.net](https://www.planespotters.net/photo/api),
  shown with the photographer's credit and linking back to the photo page as their terms
  require

These are volunteer-run services. If you get use out of this, consider running a receiver
and feeding them — that's where the data comes from.

## Using it?

If SkyWatch is running on your dashboard, a ⭐ on this repository is the simplest way to
let me know. It's the only usage count I get. Bugs, questions and missing airline colours
are welcome as issues.

## Licence

MIT
