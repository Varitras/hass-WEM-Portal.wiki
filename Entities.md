# Entities

Entities are created from whatever your installation actually reports, so the
exact list depends on your heat pump, its modules and the mode you choose.

## What it is for

- **Seeing the heat pump next to everything else** - temperatures, operating
  states and faults on the same dashboards and in the same history as the rest
  of the house.
- **Being told about a fault** - the *Has Errors* and *Error Messages*
  sensors below are made for a notification automation (in `api` and `both`
  mode).
- **Energy Dashboard** - consumption and heat output as energy totals.
- **Acting on the house** - setpoints as number entities, so an automation can
  raise the hot-water temperature while there is solar surplus, or a holiday
  period can be set from a presence or calendar automation.

Controls, weekly programmes and energy statistics come from the mobile API,
so they exist in `api` and `both` mode; in `web` mode the portal's own
entities are sensors only. The expert numbers (see [[Expert Write Access]]) exist in every
mode.

| Entity type | What it is |
|---|---|
| **Sensor** | Every reading the portal offers: temperatures, pressures, speeds, operating hours, states. |
| **Number** | A setpoint you can change — room setpoint, hot-water temperature, and anything else the portal marks as writable with a numeric range. |
| **Select** | A parameter with a fixed list of choices, e.g. the operating mode or a hot-water push duration. |
| **Switch** | A genuine on/off parameter. |
| **Date** | Holiday start and end. The portal stores them only as a pair, so setting one sends both; [`set_holiday`](Services-and-Examples#wemportalset_holiday) sets a whole period at once. |

**Room setpoints.** The reduced, normal and comfort temperature of a heating
circuit share one range, and the portal keeps them in that order. A value
that would reach or cross its neighbour is refused. Such a write first reads
the circuit's other room setpoints that the portal reports and takes a few
seconds; if they cannot be read, it fails. An automation or scene that moves several of them has to
keep the order at every step: upwards the higher one first, downwards the
lower one.

## Diagnostic entities

Three per device, and they stay available when a device is offline or
unreachable — they are what explains why. Like every entity built from the
portal's readings, they do go unavailable once two update cycles in a row
have failed. They come from the mobile API's device status, so
they exist in `api` and `both` mode; the web page has no such read, and in
`web` mode there are none:

- **Connection Status** — what the portal says about reaching the device.
- **Has Errors** — `yes` / `no`, shown as *Yes* / *No* in Home Assistant's
  language. When a status read fails, this reports
  *unknown* rather than `no`: "no fault" because nothing is known is the one
  direction a fault sensor must never fail in.
- **Error Messages** — every active fault. The full list is in the `Errors`
  attribute; the state itself is capped by Home Assistant at 255 characters and
  says how many it had to drop. Without a fault it is `none`, shown as *No
  fault*.

These three are named in Home Assistant's own language, not by the
`language` option: they are the same on every installation, so Home
Assistant's translations can name them. An automation compares against the
states as listed (`online`, `offline`, `busy`, `wrong_secret`, `unknown`;
`yes`, `no`; `none`), whatever the language.

## Weekly programmes

Heating and hot-water programmes become a sensor whose state is the readable
week, collapsing consecutive days that are alike:

```
MO 00:00-06:00 Komfort, 06:00-10:10 Normal, 10:10-13:30 Absenk,
13:30-24:00 Komfort; DI-SO 00:00-24:00 Komfort
```

The level names are the portal's own words, not a table in this repository, so
they follow your portal's language. Attributes carry the full detail:
`Schedule` (per day), `CircuitTimesDay` and `PossibleValues` (as the device
reports them) and `Raw_JSON`. A week too long for Home Assistant's limit of
255 characters shows as `Programmed`; `Schedule` still has every window.

These are **read-only**. Change a programme in the WEM Portal app; the
integration re-reads it about once an hour.

## Energy statistics

Each statistics group - consumption, heat output - is an energy sensor
for the current day (state class `total`, starting again at midnight), ready
for the Energy Dashboard. They are read once an hour, or as often as
`statistics_interval` says (1.17.0b1 or later); each read is several
requests per device.

From 1.17.0b2 on:

- A small drop of the day's value is not shown: the sensor keeps the higher
  value.
- If the heating system's counter drops below 90 % of the value shown and
  the next read at least half an hour later still finds it there, a new
  count starts from the time the drop was first seen (a counter reset, for
  example after a power cut); only then does the shown value go down. The
  sensor then shows the count since the reset, while the Energy Dashboard
  keeps the energy from before. A drop that is gone by that read changes
  nothing.
- At the day change, the old day's final value is published before the new
  day's, when the portal still reports it higher than the value shown. The
  last part of the day is then not lost; the Energy Dashboard shows it early
  in the new day, at the first read that sees the new day. After a restart
  this works only if the sensor was available before it.

## How entities are named

- **Entity names follow the `language` option, not Home Assistant's.** They
  are built at runtime from what the portal reports, in English or German;
  Home Assistant's own language setting does not translate them. With `en`, a
  word the built-in vocabulary does not know keeps the portal's German
  spelling. The exceptions are the integration's own names: the three
  diagnostic sensors and an expert slot without a name of its own follow
  Home Assistant's language.
- **Web rows (`web` and `both` mode) are keyed by the portal's labels**, the panel heading
  plus the row's name. Changing the language of your portal account, or the
  portal rewording a row, creates new entities; the old ones keep their
  history.
