# Using the Control Page

The control page is what you'll open day to day at `http://beogram.local/` (or the adaptor's IP address).

## Front page

Shows what the deck is doing right now — playing/stopped, current track (CD only), and Play/Stop/Next/Previous buttons — and updates the moment something changes, without needing to refresh the page. 

The controls will change depending on the deck type you select.

If you've linked a [peer adaptor](Peer-Mode), its deck's controls appear here too, in their own card.

<p align="center"><img src="bgadaptor_bg.png" width="70%" alt="BGAdaptor control page front page, showing the Beogram card with State and Play/Stop/Next/Previous buttons, and the Settings section"></p>

## Settings menu

Everything else lives behind the settings menu on the control page:

- Linking your B&O product and Halo (see [Getting Started](Getting-Started), [Beoremote Halo](Beoremote-Halo))
- Device type and trigger source
- [Auto-Expand](Auto-Expand-Beolink) speaker
- [Peer](Peer-Mode) linking
- [Home Assistant / MQTT](Home-Assistant-MQTT)
- Firmware updates (see [Updating Firmware](Updating-Firmware))
- WiFi reset / factory reset

## Resetting things

- **Reset WiFi** — forgets your WiFi network and puts the adaptor back into first-time setup mode. Use this if you're moving the adaptor to a new network. Everything else (product link, Halo, MQTT, etc.) stays as you left it.
- **Factory reset** — wipes everything, including WiFi, and starts over from scratch.

> [!CAUTION]
> Factory reset can't be undone. If a [peer adaptor](Peer-Mode) is linked, it's unlinked first so it notices immediately — but every other setting (product link, Halo, MQTT, names) is gone for good.