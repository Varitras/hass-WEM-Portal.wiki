# Services and Examples

## Services

### `wemportal.set_holiday`

Sets a holiday period in one request. The portal refuses a write that
carries only one of the two dates - it stores a holiday only as a pair.

Administrator only, like the expert service and for the same reason: it
changes a real setting on a heating system, and a service call is not covered
by the per-user entity permissions Home Assistant applies to the entities.

Entity ids below are placeholders - take yours from the device page.

```yaml
action: wemportal.set_holiday
data:
  begin_entity: date.heating_circuit_1_holiday_start
  begin: "2026-12-24"
  end_entity: date.heating_circuit_1_holiday_end
  end: "2027-01-02"
```

| Field | Required | Meaning |
|---|---|---|
| `begin_entity` | yes | The date entity holding the first day of the holiday. |
| `begin` | yes | First day of the holiday. |
| `end_entity` | yes | The date entity holding the last day. |
| `end` | yes | Last day of the holiday; must not be before `begin`. |

Both entities must belong to the same module — the portal addresses parameters
per module. A period ending before it starts is refused: the portal answers
such a pair with a success status and stores nothing.

Setting a date entity on its own works too: it writes both dates in one
request, keeping the other unchanged. Both ways read the result back. When
the portal accepted the request but kept another day, the call fails with
a message naming the day it kept, so an automation does not go on as if the
holiday were set. When the result cannot be read back, the call still
succeeds: a warning is logged and the written date - both, for
`set_holiday` - shows as unknown until the next update. An automation that depends on the holiday should check
the dates.

### `wemportal.set_expert_parameter`

Writes one expert parameter. Requires the expert feature to be enabled and the
parameter to sit in one of the slots — see [[Expert Write Access]]. It refuses while more than one
WEM Portal entry has expert write access on: one action cannot say which account
is meant.

```yaml
action: wemportal.set_expert_parameter
data:
  # Replace with YOUR own entityvalue. This one is a placeholder.
  entityvalue: "3A7F91C2E0B48D5619F2A0C7B4E83D105C2A"
  value: 30
```

| Field | Required | Meaning |
|---|---|---|
| `entityvalue` | yes | The parameter's hex ID from your own installation - see [Step 1](Expert-Write-Access#step-1-find-the-parameter). |
| `value` | yes | The new value: a number, or the word the portal shows for an option that is not a number - beside the scale (for example `Aus`) or on a dropdown of words. |

Administrator only. Runs synchronously and **raises on failure**, so an
automation can tell whether the write succeeded. It takes a few seconds for the
portal navigation.

## Examples

Entity ids below are placeholders - take the real ones from your device pages.

Get told about a fault:

```yaml
triggers:
  - trigger: state
    entity_id: sensor.your_heat_pump_has_errors
    to: "yes"
actions:
  - action: notify.notify # replace with your own notify action
    data:
      title: Heat pump
      message: "{{ states('sensor.your_heat_pump_error_messages') }}"
```

Heat the water a little more while there is solar surplus, and let it go back
afterwards:

```yaml
triggers:
  - trigger: numeric_state
    entity_id: sensor.your_grid_export_power
    above: 2000
    for: "00:10:00"
    id: surplus
  - trigger: numeric_state
    entity_id: sensor.your_grid_export_power
    below: 500
    for: "00:10:00"
    id: no_surplus
actions:
  - action: number.set_value
    target:
      entity_id: number.your_hot_water_normal_temperature
    data:
      value: "{{ 55 if trigger.id == 'surplus' else 48 }}"
```

Put your usual setpoint where the example says 48: nothing sets it back
unless an automation does.

Keep in mind that every write is a request against the portal's limit - an
automation that fires every few minutes adds up. See
[Polling and the portal's rate limit](How-Data-Updates#polling-and-the-portals-rate-limit).
