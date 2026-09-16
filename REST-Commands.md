# REST Commands

For testing, or wiring BGAdaptor up to your own control system (a home automation setup, a macro button, etc.), you can send it commands directly over HTTP — no Home Assistant needed.

Use the adaptor's IP address rather than `beogram.local` for these — the DNS lookup for `.local` addresses can noticeably slow requests down.

| Command | Method | Endpoint |
|---|---|---|
| Play | POST | `<ip>/command/play` |
| Stop | POST | `<ip>/command/stop` |
| Next | POST | `<ip>/command/next` |
| Previous | POST | `<ip>/command/prev` |
| Standby | POST | `<ip>/command/standby` |

Example:

```bash
curl --location --request POST 'http://192.168.100.37/command/next'
```
