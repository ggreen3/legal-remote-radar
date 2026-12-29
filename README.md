# Legal Remote Radar

Live PWA that aggregates **remote / short-term legal jobs** from multiple public sources (Remotive, Jobicy, RemoteOK, Himalayas, Arbeitnow, Working Nomads). Built for a Kenya-based law graduate (remote-ready).

## Features
- Multi-source aggregation + dedupe + "NEW since last check" (local device baseline)
- Filters: keyword, short-term/contract, source
- PWA (installable, offline app shell)
- Auto-check + browser notifications

## Deploy
GitHub Pages (static). No server required (APIs are fetched client-side; CORS-enabled).

## Note
Remotive `category=legal` is unreliable (returns mixed categories), so this app filters by legal keywords across sources. Always confirm details on the source listing.
