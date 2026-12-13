# How Data Updates

## Two sources

| Source | Used in mode | What it delivers |
|---|---|---|
| Mobile API | `api`, `both` | Readings, controls, weekly programmes, energy statistics and the device status behind the diagnostic sensors, for every device on the account |
| Expert web page | `web`, `both` | The rows of the portal's expert view as sensors, for one device per account |

The expert numbers of [[Expert Write Access]] use the web frontend too, in
every mode, but only when you write, run a discovery or switch the periodic
read-back on.

## Polling and the portal's rate limit

Weishaupt blocks an IP address that sends **too many requests**. The exact
limit is not known and may change. The block is per IP, not per account, and
waiting is the only cure — every retry during it makes it last longer.

The integration is built around that:

- A `403` seen by the **normal polling** pauses all outbound requests for 15
  minutes. One on an expert request pauses only that feature - it is not
  proof of an IP-wide block (see
  [Expert write access (web)](Expert-Write-Access)).
- A **login** turned away once is not taken for that block: the next login
  usually goes through. For the API login that holds when the refusal is a
  bare page with no answer from the portal itself, and it costs that one
  cycle; a refused web login costs only the scrape, which tries again no
  sooner than five minutes later. A second refusal of the same login in a
  row pauses everything as above.
- The setup and re-authentication dialogs refuse to send anything while that
  pause is active, and say so — deleting and re-adding the integration to "fix"
  a block is the one thing that reliably prolongs it.
- Repeated failures back off progressively instead of retrying at full speed.
- A web scrape waits until the portal has fetched the device's current values
  (1.17.0b1 or later): it asks every 2 seconds until the portal says they are there, at most six
  times (four on a tested installation). With the two requests for the page
  itself, a scrape is up to eight requests, ten with a fresh login, and a
  few more when a kept session has run out and the scrape logs in again.
- Parameter lists are discovered once and re-read daily, not every cycle.
- Weekly programmes refresh hourly, statistics hourly unless
  `statistics_interval` says otherwise. Statistics are fetched with the API
  reads, so never more often than `api_scan_interval`. After a start both
  are fetched soon, rather than holding up Home Assistant's start;
  until then a programme sensor shows only its programmed windows, without
  level names.

A single failed cycle does not take the entities with it. The portal answers a
poll with an error now and then and the next one succeeds; at a 30-minute
interval, going unavailable for that would cost half an hour of every graph.
The second consecutive failure does show as unavailable. Single devices
and the web half of `both` mode are handled separately:

| Situation | What you see |
|---|---|
| The portal reports a device as `offline` or `wrong_secret` | Its entities are unavailable at once, except its three status sensors, which say why. |
| A device still counts as reachable but stops sending its readings | Its readings show as unknown after half an hour, or after two API intervals if those are longer, so nothing old is presented as current. |
| `both` mode: the web scrape fails while the API works | After three failed scrapes in a row the web-only sensors show as unknown; the other entities stay available. |

**What this means for your settings:** the intervals below are floors, not
recommendations. Halving an interval doubles the requests. If you run several
Home Assistant instances, or the WEM app on your phone, from the same
connection, they share the same budget.

## A broken expert page

The portal now and then sends the expert page with every panel headed "Info"
instead of its module, and the next page is normal again (seen on a WBB 12).
Web rows are keyed by heading and row name, so taken as a page it would
relabel every row.

- Since 1.15.0b1 such a page is recognised - the same rows under fewer headings
  than the page before - and skipped like a failed scrape.
- The first page after a start has nothing to be compared with and is used
  as it comes.
- In `both` mode the skip is logged at info level, as a failed web scrape and
  its return (see
  [Troubleshooting and Diagnostics](Troubleshooting-and-Diagnostics#log-messages)).

## Known limitations

- **Cloud only.** Everything goes through Weishaupt's WEM Portal; there is no
  local connection, and no data while the portal or your internet is down.
- **A request limit per IP address.** The portal blocks an IP that sends too
  many requests; see
  [Polling and the portal's rate limit](#polling-and-the-portals-rate-limit).
- **Values are as fresh as the portal has them.** A shorter scan interval does
  not make the heat pump report more often, it only spends requests.
- **Maintenance windows.** During announced portal maintenance there are no
  new values; the integration recognises it and does not ask for your
  password.
- **Expert write access is web-only** and needs the installation's Fachmann
  access in the portal.
- **Holiday dates are only kept as a pair** - see
  [`set_holiday`](Services-and-Examples#wemportalset_holiday).
- **Weekly programmes are read-only.**
- **Web rows (`web` and `both` mode) are keyed by the portal's labels.**
  Changing the language of your portal account, or the portal rewording a row,
  creates new entities; the old ones keep their history.
- **Entity names follow the `language` option, not Home Assistant's.** They
  are built at runtime from what the portal reports, in English or German;
  Home Assistant's own language setting does not translate them. With `en`,
  a word the built-in vocabulary does not know keeps the portal's German
  spelling. The
  exceptions are the integration's own names: the three diagnostic sensors
  and an expert slot without a name of its own follow Home Assistant's
  language.
