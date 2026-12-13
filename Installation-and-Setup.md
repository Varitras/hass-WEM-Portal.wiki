# Installation and Setup

## Installation

### Prerequisites

- **Home Assistant 2026.9.0** or newer.
- A **WEM Portal account** with your heating system registered in it - if the
  WEM app on your phone shows it, the integration can see it.
- For [expert write access](Expert-Write-Access) only: the installation's
  Fachmann access in the portal.

### HACS (custom repository)

[![Open your Home Assistant instance and open this repository in HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Varitras&repository=hass-WEM-Portal&category=integration)

1. In [HACS](https://hacs.xyz/), add
   `https://github.com/Varitras/hass-WEM-Portal` as a custom repository
   (category: Integration), or use the button above.
2. Install it and restart Home Assistant.
3. Continue with [Setup](#setup).

### Manual install

Copy everything from `custom_components/wemportal/` in this repository into
`<config directory>/custom_components/wemportal/`, then restart Home Assistant.

```text
custom_components
└── wemportal
    ├── __init__.py
    ├── ...
    └── wemportalapi.py
```

## Setup

[![Open your Home Assistant instance and start setting up this integration.](https://my.home-assistant.io/badges/config_flow_start.svg)](https://my.home-assistant.io/redirect/config_flow_start/?domain=wemportal)

`Settings > Devices & Services > Add integration >` search for
**Weishaupt WEM Portal**.

| Field | Meaning |
|---|---|
| `username` | The email address you log into the WEM Portal with. |
| `password` | Your portal password. |
| `language` | Language for entity names: `en` or `de`. Defaults to `en`. |
| `mode` | Where readings come from — see [below](#choosing-a-mode). Defaults to `api`. |

The credentials are checked before anything is saved: with the mobile API's
login in `api` and `both` mode, with the web frontend's in `web` mode. The
two are separate logins, and one working says nothing about the other. The
same check runs again if you change the mode later. In `both` mode a web
login that fails shows up afterwards, as the *web access is not working*
repair.

Everything else is under `CONFIGURE` once the integration is added.

### Changing the login later

`Settings > Devices & Services`, WEM Portal, the three dots on the entry,
**Reconfigure**. It takes a new password, and also a **different username** -
for when the e-mail address of your portal account changed - so you do not have
to delete and re-add the integration. The new login is checked before anything
is saved, and a login another WEM Portal entry already uses is refused.

A different username is treated as a different installation, even when it is
only the e-mail address that changed: what the integration remembered about the
old one is dropped, the **expert parameter slots** included, since their IDs
belong to the old heating system. Enter them again in the options if you use
them. If the new login really is a different installation, its devices appear
as new ones; the old ones can then be deleted from their device pages.

This is not the same as the **re-authentication** Home Assistant asks for when
a login stops working: that one only accepts a new password for the same
account.

## Choosing a mode

| Mode | Source | Use it when |
|---|---|---|
| `api` | Mobile API only | **Default, and the right answer for most people.** Covers every device on the account and everything the app shows. |
| `web` | Expert web page only | You want readings the app does not show and do not need the API ones. |
| `both` | Both | You want the union. Costs both request budgets. |

> **One device per account on the web path.** The scraper reads a single expert
> page and the portal decides which device that page shows. Which device its
> sensors are filed under is decided once, the first time it is needed, and
> kept: the first device the mobile API reported, if one is known then - which need
> not be the one the page showed - and otherwise a placeholder device, which
> stays even after a later switch to `both`. A warning is logged once if
> several devices are known at that point. `api` mode covers every device
> correctly. Resolving it means driving the portal's device selector, which
> needs a multi-device account to develop against; upstream issue #43 has been
> open for that reason since 2022.

## Options reference

`Settings > Devices & Services > WEM Portal > CONFIGURE`, then
`Configure settings and expert slots`.

### Polling

The intervals are entered in seconds and held to between 60 s and one week.
The table shows the defaults.

| Option | Default | Notes |
|---|---|---|
| `scan_interval` | 30 min | Web scraping. Below 15 min is not recommended. |
| `api_scan_interval` | 5 min | Mobile API. Should not go below 3 min. |
| `statistics_interval` | 1 h | Energy statistics (1.17.0b1 or later), read with the API polling (`api` and `both` modes), so never more often than `api_scan_interval`. Each read is several requests per device. |
| `language` | `en` | `en` or `de`. |
| `mode` | `api` | Re-validated against the portal when changed. |

### Menu actions

- **`Search the portal for new API parameters`** — marks the cached parameter
  lists for a re-read on the next update. Which parameters a module has is
  discovered once and cached for 24 hours, so activating an input or output in
  the portal is otherwise not visible until the next day. Makes no portal
  request of its own. Concerns the mobile API only; the web scraper re-reads
  the whole page every cycle anyway.
- **`Discover expert parameters from the portal`** — see
  [Expert write access](Expert-Write-Access).

### Expert write access

All of these are described in [their own section](Expert-Write-Access):
`Expert write access via web`, ten name/ID slot pairs,
`Poll expert parameters periodically` + interval,
`Notify on successful expert write`, and two advanced navigation switches
with the module index the first of them uses.

## Upgrading

Update through HACS, or copy the files again for a manual install, and
restart Home Assistant. The
[changelog](https://github.com/Varitras/hass-WEM-Portal/blob/master/CHANGELOG.md)
says for each release what changes for you; read it before an upgrade that
skips several versions. Two examples of what it marks:

- 1.10.0 migrates the config entry on its first start and asks for a backup
  of the Home Assistant configuration beforehand.
- 1.15.0b1 changed the states of *Has Errors* to `yes` / `no` and of *Error
  Messages* without a fault to `none`; automations comparing against the old
  spellings need the new ones.

## Removing the integration

1. `Settings > Devices & Services`, WEM Portal, the three dots on the entry,
   **Delete**. This removes the entry with its devices and entities, and also
   what the integration kept for it on disk: the cached module list, the stored
   web device id, the energy statistics' day cycles, and its repair issues.
   Nothing is changed in the WEM Portal. An open expert-write notification
   stays until you dismiss it.
2. If it was installed through HACS, remove it there as well, then restart
   Home Assistant.
