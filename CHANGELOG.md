# Changelog

## 1.3.0 - 2026-12-03

- Issues card: with the [Homeray integration](https://github.com/DarkBeccio/homeray-integration) 1.1 or newer, a **Snooze** button (bell) on devices, silent devices, standby devices and batteries: 1 hour, 1 day, 1 week or until it is fine again. Snoozed devices leave the lists and go to a folded "Snoozed" list, where they can be woken earlier. Administrators only.
- Both cards have a visual editor in the dashboard (Home Assistant 2024.12 or newer); YAML keeps working as before.

## 1.2.1 - 2026-11-09

- Issues card: the Homeray integration now answers only administrators. For other users the card works as it does without the integration and stops asking for it.

## 1.2.0 - 2026-11-09

- Issues card: works with the new free [Homeray integration](https://github.com/DarkBeccio/homeray-integration). When it is installed the card adds a "Silent devices" panel (devices that look available but have sent nothing for hours) and uses its battery list, which also covers low/medium/high sensors and battery sensors that stopped reporting, and leaves out phones and home storage batteries. Silent devices count in the summary and can be ignored like the others.
- Without the integration nothing changes; the card asks for it once and then stops.
- README: comparison with the Maintenance dashboard of Home Assistant 2026.5.

## 1.1.0 - 2026-11-01

- Issues card: every device shows how long it has been unreachable ("for 3 days"), and the oldest outages come first.
- Issues card: new `grace` option (default 5 minutes): a device that dropped only a moment ago is not listed yet, so short drops do not raise an alarm.
- Issues card: TVs, speakers and other media players that are switched off go to a grey "Off or in standby" list instead of the red one (`standby_domains`, default `[media_player]`).
- Issues card: administrators can stop monitoring a device from the card (eye button, with confirmation); the label is created if missing. Ignored devices are listed at the bottom and can be monitored again.
- Issues card: the summary names the longest outage and when the check ran; its chips cover integrations, updates, batteries and standby, and jump to their panel.
- Issues card: devices with the same name get their model and a number; devices without an area say so.
- Issues card: on narrow screens the detail goes under the name instead of cutting it.
- Issues card: other packages can add row actions through `window.homerayIssueActions`.

## 1.0.2 - 2026-10-28

- Issues card: when the latest integration check fails, the summary no longer says "All good"; it shows "Check incomplete" and how old the previous result is.
- Issues card: several low-battery alarms of the same device count once.
- Issues card: the "other areas" chip counts areas, not devices.
- Issues card: an older integration answer arriving after a newer one is ignored.
- Issues card: the battery panel is titled "Low batteries", since binary alarms have no percentage.
- Issues card: the layout follows the width of the card, not of the window, so it stays readable in a narrow column.
- Automatic tests (`tests/cards.test.js`) and checks on every push.

## 1.0.1 - 2026-10-28

- Issues card: when the integrations cannot be read, or are still loading, the card says so instead of showing "All good". A failed later check keeps the previous result with a note.
- Issues card: editing the card options no longer clears the integration errors until the next check.
- Issues card: binary battery sensors that report "low" are now listed, without counting a device twice.
- Issues card: `exclude_label` now hides the device from updates and batteries too, not only from "not responding".
- Options are validated with clear errors: `battery` 0–100 (0 is now kept), `rows` 1 or more, gauge `min`/`max`/`warn`/`bad` numbers with `max` greater than `min`, `decimals` 0–6.
- Gauge card: opens with the keyboard (Enter/Space), shows a focus ring and reads the unit to screen readers; sensor values like "12abc" are no longer read as numbers.
- Timers are cleared when the card is removed.
- README: the "not responding" rule now describes exactly what the card checks.

## 1.0.0 - 2026-10-27

- First release: `homeray-issues-card` (issues dashboard) and `homeray-gauge-card` (ring gauge).
- English and Italian, picked from the Home Assistant language.
