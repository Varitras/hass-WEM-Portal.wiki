# How It Works

This page explains why the integration behaves the way it does. For how
often it asks the portal, see [[How Data Updates]]. For the gates a code
change has to pass, see
[tests/README.md](https://github.com/Varitras/hass-WEM-Portal/blob/master/tests/README.md).

## What is kept between restarts

Besides Home Assistant's own entity registry and recorder, each entry keeps
up to three small files in Home Assistant's `.storage` folder, named after the
entry:

| File ends in | What it holds | Why |
|---|---|---|
| `_modules` | The parameter lists the portal reported for each device | A start does not have to ask the portal for every list again; the lists are re-read daily or from the integration's menu. |
| `_scraper_device` | Which device the rows of the expert web page belong to (`web` and `both` mode) | The page does not name its device. Decided once, so the web entities never move to another device on a later start or mode change; which device that is, see [Choosing a mode](Installation-and-Setup#choosing-a-mode). |
| `_statistics` | The day cycle of each energy statistics group (see below) | A restart in the middle of a day must not count the day again. |

All three are deleted when the entry is removed, and when the login is
changed to another username - even if only the e-mail address changed (see
[Changing the login later](Installation-and-Setup#changing-the-login-later)).

If `_statistics` cannot be read, or `_scraper_device` in `web` or `both`
mode, the setup stops and Home Assistant retries it, rather than starting
without it and counting or assigning something twice. A file Home Assistant
cannot decode is set aside by Home Assistant as `.corrupt.<time>`:

- `_modules` and `_statistics` then start afresh, as on a first install.
- `_scraper_device` keeps the setup stopped in `web` and `both` mode. Restore
  a backup, or delete the `.corrupt` file to let the device be decided again;
  if another device is chosen, every web sensor moves to a new entity.

Sensors also restore their last unit after a restart, so a first answer
without a unit does not blank it for a cycle.

## How an entity gets its identity

Home Assistant tells entities apart by a unique ID that never changes. The
integration builds it from the entry, the device (except for expert
numbers) and a key:

| Entity | Key |
|---|---|
| Mobile API value | The portal's module name plus its internal parameter ID; in `both` mode a sensor value matched to a web row uses that row's key |
| Expert web page row | The panel heading plus the row's name, as the page shows them |
| Energy statistics group | The portal's group number |
| Expert number | A digest of the parameter's `entityvalue` ID, never the ID itself |

What follows from it:

- **In `api` and `web` mode, the `language` option renames entities, it does
  not replace them.** The name is built from what the portal reports, the key
  is not. In `both` mode the language also decides which API values are
  matched to a web row, so a change can turn a matched value into an entity
  of its own.
- **Web rows have no ID from the portal.** Their key is their label, so a
  change of the portal account's display language, or the portal rewording
  a row, gives new entities. The old ones stay, with their history, and can
  be removed in Home Assistant's entity settings. The integration logs a
  warning when it sees rows that look renamed.
- **The `entityvalue` ID stays out of the entity registry.** The unique ID
  is stored there, and the registry is often shared when reporting a
  problem, so it carries only a digest. The ID itself is kept in the entry's
  options, like the password: do not share `core.config_entries`. The
  diagnostics download leaves it out.

## How the energy statistics count

This describes 1.17.0b2 and later.

Each statistics group is a sensor with state class `total` and a
`last_reset` time - Home Assistant's way of saying "this value counts up
from zero, starting at this time". Home Assistant's long-term statistics
add up how much the value rose between two states. When `last_reset`
changes, the new value is counted from zero; a value that goes down
without a new `last_reset` is counted as negative energy. (A group the portal
sends without dates is a plain meter reading instead.)

The portal reports one total per day. The integration turns that into day
cycles:

- **A day's cycle starts at midnight** of the day the portal reports, in
  Home Assistant's time zone: `last_reset` is that midnight.
- **Within a cycle the value never goes down.** A smaller value from the
  portal is not shown; the sensor keeps the higher one. This keeps a
  short-lived wrong answer from being booked as negative energy.
- **A real reset needs confirmation.** If the portal's value is below 90 %
  of the shown value, and a read at least 30 minutes later still finds it
  there, a new cycle starts - with `last_reset` at the time the drop was
  first seen. A counter reset, for example after a power cut, then counts
  from zero instead of going negative. The sensor then shows the count
  since the reset; the Energy Dashboard keeps what came before.
- **The old day is closed before the new one starts.** When the portal
  switches to a new day, the old day's final value is published first,
  under the old `last_reset`, and then the new day's value - if the portal
  still reports the old day higher than the value shown; across a restart,
  only if the sensor was available before it. The last part of a day is therefore normally not lost, but it
  shows up early in the new day, at the first read that sees the new day.
- **Days in the past and implausible values are ignored:** a day older than
  the current cycle, a day after tomorrow, `--`, negative numbers.

The cycle of each group is saved before the sensors show the new value.
After a restart the cycle continues where it was, so a reset that was
already counted is not counted again.

The rule has one known price: a drop that a read at least 30 minutes later
still sees, and that then reverts, counts that day's energy twice. A drop
that is gone by that read changes nothing. Holding the value was preferred
over ever booking negative energy.

## Reporting a problem or contributing

- What to attach to a bug report:
  [Troubleshooting and Diagnostics](Troubleshooting-and-Diagnostics#reporting-a-problem).
- One script, `.github/scripts/check.sh`, runs every check locally: lint,
  format, type check, the test suite against a current Home Assistant and -
  when `MIN_HA_PYTHON` points to a second environment - the oldest
  supported one, and a mutation run. CI runs the same checks on
  every pull request. What each guard holds and what to do when one turns
  red is in
  [tests/README.md](https://github.com/Varitras/hass-WEM-Portal/blob/master/tests/README.md).
- Bug reports go to the
  [issue tracker](https://github.com/Varitras/hass-WEM-Portal/issues), pull
  requests to the
  [repository](https://github.com/Varitras/hass-WEM-Portal/pulls).
