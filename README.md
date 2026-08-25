# SILICON-network

An interactive 3D globe visualization of the SILICON network.

## Contents

- `index.html` — the full app: a single self-contained page (HTML + CSS + JS, data inlined). Originally `silicon_network_globe_12.html`.

## Running it

Opening `index.html` directly in a browser works. To serve it locally instead:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Dependencies

Loaded from CDN at runtime, so the page needs network access on first load:

- [globe.gl](https://globe.gl/) via jsDelivr
- Fraunces + IBM Plex Mono via Google Fonts
