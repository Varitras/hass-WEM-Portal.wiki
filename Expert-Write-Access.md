# Expert Write Access

Some Fachmann/expert parameters — the heat pump's power limit
("Leistungsbegrenzung"), for instance — are only visible in the WEM Portal web
frontend and are **not exposed by the mobile API at all**. This optional
feature reads and writes them through the same web form the portal itself uses.

It is **disabled by default**. While disabled, no extra entities or services
exist and the integration behaves exactly as without it.

## How it works

- Reaching a parameter is a **minimal** web navigation: the Fachmann submenu,
  then the parameter's edit form. The session is cached in memory and reused
  while its last use is less than two hours ago — the login is the request the
  portal is most likely to reject.
- The new value is validated against the option list of **your device's own**
  edit form, so only values it actually accepts are sent.
- After writing, the form is read back to **verify** the value was applied.
  Unconfirmed writes raise an error.
- Only **one** expert operation runs per account at a time. A second write, or
  a write during the periodic read-back or a discovery, is refused rather than
  queued.
- A `403` on an **expert** request pauses only this feature, briefly — sensor
  polling keeps running. A 403 here is not proof of an IP-wide block; it can
  equally mean the portal did not accept that one request. A 403 seen by the
  **normal polling** is the real rate-limit signal and pauses everything.

## Step 1: find the parameter

Each writable parameter has a unique hex ID (`entityvalue`) that is **specific
to your installation** — treat it like a serial number and do not post it
publicly.

### Option A: let the integration find them (recommended)

1. `Settings > Devices & Services > WEM Portal > CONFIGURE`
2. Choose **`Discover expert parameters from the portal`**.
3. Tick the modules to search (e.g. *Wärmepumpe*) and submit. One module at a
   time is gentler on the portal.
4. Back on the settings form, each slot's ID field is now a dropdown of what
   was found, labelled `group / name (current value)` — for example
   `Pumpe / Leistung Heizen (100 %)`.

A discovery only runs when you ask for it, never in the background. The
module list is kept once you save the settings form, so later discoveries do
not fetch it again.
If it cannot run, the form says which of four things happened: another expert
operation is in progress, portal access is backing off after a 403, the search
failed, or it ran and found nothing.

Every editable parameter of the module is offered, including the ones the
portal shows alone under their own heading — *Betriebsart*, *Heizkennlinie*,
*So/Wi Umschaltung*, *Reset*. Earlier versions skipped those, and they had to
be entered by hand.

### Option B: read the ID from the portal yourself

Use this if discovery does not find the parameter you want — the slot ID fields
accept a typed-in value as well as a picked one.

1. Log into [wemportal.com](https://www.wemportal.com) and navigate to the
   Fachmann page showing the parameter (e.g. `Fachmann > Wärmepumpe`).
2. Press `F12`, select the element picker and click the **pencil/edit icon**
   next to the parameter.
3. In the highlighted `<input>`, the `onclick` attribute contains
   `WwpsParameterDetails.aspx` followed by `entityvalue=<long hex string>` —
   for example `entityvalue=3A7F91C2E0B48D5619F2A0C7B4E83D105C2A`. **That is an
   illustrative example, not a real ID; yours will be different.**
4. Copy only the hex string after `entityvalue=`, up to the next `&` or the
   end (at least 16 characters).

Alternatively, open the parameter's edit dialog and copy the same hex string
from the request URL in the developer tools **Network** tab.

## Step 2: enable it

1. `Settings > Devices & Services > WEM Portal > CONFIGURE`, then
   `Configure settings and expert slots`.
2. Enable `Expert write access via web`.
3. Fill in one or more of the ten slots. Each has a *name* (free text, becomes
   the entity's name after the device name, in title case) and an
   *entityvalue*. Leave unused slots empty;
   a slot with an ID but no name gets a default one.
4. Save — the integration reloads.

Each filled slot becomes a writable `number` entity. A new one starts **without
a value** unless periodic read-back is enabled — otherwise the value is only read
as part of a write. After a successful write (or the first periodic read), the
entity shows the verified value and its min/max tighten to the device's real
range.

### What the number means

The value, range and step are the ones the **portal displays**, not the ones it
posts internally. Those differ on many parameters: a heating curve shown as
`0.55` in a range of `0.05` to `1.50` is sent to the device as `55` in `5` to
`150`, and a delay shown in minutes is sent in seconds. The entity shows what
you see on the portal page; the translation happens underneath.

A parameter whose options are all words - an operating mode, say - has no
number to show. There the entity's number is the value the portal sends
for the option, not anything it displays, and it need not be the option's
place in the list - it can start at 0, so the first option may be 0,
not 1. `portal_value` says which word is set. Set such
a parameter by its word through the action, as below for *Aus*; a number
written to it chooses by that internal value.

Two attributes come with each entity, both read from the same dialog:

| Attribute | What it is |
|---|---|
| `portal_value` | The portal's own wording for the current selection |
| `factory_default` | The value the parameter left the factory with |

Both appear once the parameter has been read or written since the start,
`factory_default` only where the portal states one.

After a Home Assistant restart the entity restores its last **value**, but not
its range: bounds and step return to the permissive placeholders — the field
is a typing box again — until the parameter has been read or written once. A
stored range can be stale (a heating parameter's limits may depend on other
settings), and Home Assistant checks the published range before this
integration is asked, so a stale range could block exactly the write that
would fetch the current one.

`factory_default` is useful for spotting settings that have been changed. Home
Assistant cannot colour a number that differs from its default — a number
entity has no such option — but a dashboard card can compare against this
attribute and do it.

### Parameters with an "off" position

Some parameters offer a special value beside their numbers: a heating curve can
be set to *Aus*, a frost protection likewise. That is not a point on the scale
— the portal encodes it as `0` on one parameter and as `-32768` on the next —
so it is left out of the entity's range.

Two consequences:

- **The number entity cannot offer it**, and neither can Home Assistant's own
  range check. Set it through the action instead, naming the word the portal
  shows — case does not matter, unless two options differ only in case; then
  write it exactly as the portal does:

  ```yaml
  action: wemportal.set_expert_parameter
  data:
    entityvalue: "3A7F91C2E0B48D5619F2A0C7B4E83D105C2A"
    value: "Aus"
  ```

- **When the portal has the special value selected, the entity reads
  `unknown`** and `portal_value` says which one (`Aus`). That is not a failed
  read — a number entity simply cannot show a word.

Two limits worth knowing before you build on this:

- **Ten slots per account.** Only a parameter sitting in one of them can be
  read by the auto-poll or written by the service — the service is not a
  general write primitive for any parameter of the installation.
- **One expert account at a time.** The service is a single domain-wide
  registration with no account to target, so it refuses while more than one
  loaded account has expert write enabled. Polling and every other feature
  keep working for all of them; only the service is affected, and it says so
  rather than guessing which heating system to change.

## Number entity vs. service

|  | Number entity | `set_expert_parameter` |
|---|---|---|
| Runs | Synchronously | Synchronously |
| Failure | Raises, so an automation sees it | Raises, so an automation sees it |
| Permission | Home Assistant's normal entity permissions | Administrator only |

Both wait for the portal to confirm the write, which takes a few seconds — the
call returns when the new value has been read back. Only the caller waits;
polling, the other entities and the rest of Home Assistant are unaffected.

Either way, the value the portal confirmed is what the number entity for that
parameter shows from then on. The service used to leave it on the pre-write
value until the next read.

Successful writes do **not** notify by default (that gets noisy when setting
several values). Enable **`Notify on successful expert write`** if you want a
confirmation on success too. Failures are not notified: they are raised, so
whoever asked for the write hears about it.

> **Note on permissions:** the service is admin-only, but the same parameter is
> also a number entity, and Home Assistant has no way for an integration to
> restrict one. Anyone allowed to control that entity can write the parameter —
> treat the entity's permissions as part of the setting.

## Periodic read-back (optional, off by default)

To have the entities reflect the portal's current values without a write,
enable **`Poll expert parameters periodically`** and set an interval in minutes
(default 60, **minimum 15**). Every enabled expert number that is due is read
in one shared session, with a small random jitter so the timing is less regular. A
parameter that has been reported as failing to read is asked only once a
day until it answers again; a write that works brings it back at once. A
cycle is skipped while a write or a discovery is running.

> **Warning:** each read is a full Fachmann navigation. Polling too frequently
> can trigger a temporary 403 block, which pauses the expert feature until it
> clears. The 15-minute floor exists for this reason.

## Advanced options (only if you know what you are doing)

Two navigation steps are **skipped by default**, because the submenu alone
reaches the Fachmann level:

- **`Enable module selection`** — runs the icon-menu module selection first. The
  **`Module menu index`** field then chooses the module (empty falls back to
  `6`, the heat pump on the reference install).
- **`Enable security-code step`** — runs the Fachmann security-code unlock.
  Only for a portal that requires the code per session.

> **Warning:** leave both off unless reads or writes actually fail without
> them. They add requests — and thus 403 exposure — and exist only as a
> fallback for unusual setups.

## Safety notes

- Writes go to your **real heating system**, identical to changing the value in
  the portal itself.
- Recommended first test: write the parameter's **current** value (e.g. 30 if
  the portal shows 30) and check the portal still shows it afterwards.
- This path is heavier than the mobile API. Every read or write is a web
  navigation. It runs only on explicit writes and discoveries, or on the
  read-back timer if you enable it.

## About the entityvalue ID (background)

Derived by observation, not from vendor documentation — it may not hold for
every model.

- Part of the ID is an **address** (which category, which parameter) and part
  is **installation-specific**. The same parameter on another installation has
  a different ID. Never copy an ID from someone else: on your system it would
  address a *different* parameter, and writing to it could change something
  unintended.
- The ID also carries a **snapshot of the value** at the moment it was read.
  That part is not the address — the portal ignores it when opening the dialog,
  which is why a stored ID keeps working after the value changes.
- Do **not** "clean up" a stored ID by zeroing the value portion. The
  integration uses the full ID exactly as the portal does, and verifies the
  result by re-reading the form after every write.
