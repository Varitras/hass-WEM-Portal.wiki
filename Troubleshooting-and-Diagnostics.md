# Troubleshooting and Diagnostics

**Enable debug logging first:** `Settings > Devices & Services`, find WEM
Portal, click the three dots on the card, choose `Enable debug logging`.

| Symptom | Likely cause |
|---|---|
| Setup says the portal is refusing this network | The IP is rate-limited. Waiting is the only fix; retrying prolongs it. |
| A sensor shows *unknown* for a cycle | The portal answered without that parameter. Deliberate: a stale reading is not shown as current. |
| Web-only sensors go *unknown* together | Three scrapes in a row failed. They come back on the next successful one. |
| A setpoint shows 0 while the heat pump is idle | The portal shows `--` there: no setpoint without demand. Read as 0, like a pump's `Aus`; a counter showing `--` stays *unknown*, since Home Assistant would take a 0 as a reset; an energy statistics sensor keeps its last value (1.17.0b2 or later). |
| Asked to re-authenticate although the password is right | In `web` mode, repeatedly receiving the login form again can trigger re-authentication, even if the portal caused the problem; in `both` mode, web login failures alone do not trigger it. The mobile API treats HTTP 400 and HTTP 200 with an unsuccessful JSON `Status` as credential failures unless the response message announces maintenance; HTTP 403, server errors, and network failures do not count. |
| A new parameter does not appear | Parameter lists are cached for 24 hours. Use `Search the portal for new API parameters`. |
| Expert discovery says another operation is running | The auto-poll or a write holds the per-account lock. Try again in a moment. |

## Log messages

| Message begins with | Level | Meaning |
|---|---|---|
| `Two rows of the WEM Portal expert page produce the same sensor` | Warning, once per row and Home Assistant run | Two rows of the expert page have the same panel heading and name; the later one's value is shown. If every panel is headed alike ("Info"), it is the portal's [broken page](How-Data-Updates#a-broken-expert-page) and needs no report: from 1.15.0b1 to 1.16.0b1 the warning was logged for such a page even though the page was then skipped. Sensors named "info ..." left behind by such a page can be deleted. Otherwise please report it with the panel headings of your expert page. |
| `Web scraper failed, using the API only until it works:` | Info | `both` mode: the web half failed, the reason follows. Logged once per failure and again when the reason changes, not on every retry. |
| `The web scraper works again.` | Info | `both` mode: the web half is back. |

Home Assistant's default log level hides the info lines; set the
integration's log level to info, or enable debug logging, to see them.

## Repairs

Some problems show up under `Settings > System > Repairs` and clear
themselves once the cause is gone:

| Repair | Meaning |
|---|---|
| WEM Portal is refusing requests (rate limit) | The IP is blocked; polling is paused and resumes by itself. |
| WEM Portal web access is not working | In `both` mode, the web half keeps failing while the API half still delivers. |
| Expert parameter … cannot be requested | A slot holds an ID that is not a readable parameter ID. Fix or clear it in the options. |
| Expert parameter … keeps failing to read | One parameter failed three reads in a row; usually a wrong ID, sometimes the portal refusing it. |

The two expert repairs come from the periodic read-back only, which is off
by default.

## Diagnostics

`Settings > Devices & Services`, WEM Portal, the three dots on the entry,
**Download diagnostics**. The file leaves out the username, password, session
cookie, expert parameter IDs and the discovery cache, and replaces device IDs
with `device_1`, `device_2` and so on.

## Reporting a problem

Please attach the diagnostics file and the debug log — **with your
`entityvalue` IDs, email address and device id removed from the log**.
The device id also sits inside entity ids such as `sensor.<id>_...`, which
Home Assistant's own log lines name. The diagnostics file already leaves all
of them out, but keeps the names you gave your expert slots: look through
both files before attaching them.
