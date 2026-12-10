# Streamed Studio 2026

A fan-made gradient studio and year-end recap maker. Not affiliated with, endorsed by or connected to Spotify.

- **Presets:** 30 grainy neon gradients (1080 × 1350) in a 3D drag reel with a full-screen preview.
- **Generator:** edit any preset or build your own pattern; palette, grain, softness, rotation, aspect ratio, 1080/2160 px PNG export, and a Video mode with a hover effect per preset.
- **Make your Wrapped:** fill three story pages (photo, name, stream total, top artists/songs, genre, cover arts) and download them as PNGs.

## Run it

It's a static site. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

then open http://localhost:8000.

## Files

- `index.html` – the whole app (HTML, CSS, JS)
- `presets/` – full-size preset images, `thumbs/` – previews
- `bg/` – the three recap page backgrounds
- `fonts/` – web fonts (Brown Pro, Usual). These are commercial typefaces; check your licence before hosting them publicly.
