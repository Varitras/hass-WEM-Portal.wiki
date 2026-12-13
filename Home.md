# Weishaupt WEM Portal

This wiki covers the [hass-WEM-Portal](https://github.com/Varitras/hass-WEM-Portal)
Home Assistant integration. It brings a Weishaupt heating system into Home
Assistant through the WEM Portal: readings, settings you can change, fault
reporting and energy statistics.

There is no local API. Everything goes through Weishaupt's cloud, using the
two interfaces the portal offers itself: the mobile app's API and the web
frontend's expert view.

It is a fork of
[erikkastelec/hass-WEM-Portal](https://github.com/erikkastelec/hass-WEM-Portal).

## Supported devices

- Anything registered in the WEM Portal: the integration reads what the
  portal shows for an installation rather than a list of known models, so
  heat pumps and heating systems that appear there are covered as far as the
  portal exposes them.
- Tested end to end with a **Weishaupt Biblock heat pump (WBB 12)**. Reports
  from other models are welcome, especially if something is missing or looks
  wrong.
- On the web path, one device per account (see
  [Installation and Setup](Installation-and-Setup#choosing-a-mode)).

Requires **Home Assistant 2026.9.0** or newer.

## Pages

| Page | Content |
|---|---|
| [[Installation and Setup]] | Prerequisites, installation, setup fields, the three modes, options, changing the login, upgrading, removal |
| [[Entities]] | Entity types, the diagnostic sensors, weekly programmes, energy statistics, how entities are named |
| [[How Data Updates]] | The two sources, polling and the portal's rate limit, failed cycles, a broken expert page, known limitations |
| [[Services and Examples]] | `set_holiday`, `set_expert_parameter`, example automations |
| [[Expert Write Access]] | Reading and writing Fachmann parameters through the web frontend |
| [[Troubleshooting and Diagnostics]] | Symptoms, log messages, repairs, diagnostics, reporting a problem |
| [[How It Works]] | What is kept between restarts, how entities get their identity, how the energy statistics count, contributing |

## Where the facts come from

Unless a sentence says it was seen on an installation, it describes how the
integration behaves. Observations come from one WBB 12; another model may
behave differently. Reports from other models are welcome as an
[issue](https://github.com/Varitras/hass-WEM-Portal/issues).

This is a personal hobby project, shared as-is: not an official integration,
no warranty, and no support or maintenance is guaranteed. The developers are
not affiliated with Weishaupt. Use is at your own risk, especially the expert
write feature, which changes settings on your real heating system.
