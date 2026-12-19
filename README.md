# Streamed Studio 2026

A fan-made gradient studio and year-end recap maker. Not affiliated with, endorsed by or connected to Spotify.

[Browse presets](https://streamedstudio2026.vercel.app/#presets) · [Open the generator](https://streamedstudio2026.vercel.app/#generator)

<details>
<summary><strong>Try a motion effect</strong></summary>

Choose a preset, open the generator and switch to **Video**. Hover or drag across the preview, then try a second preset to compare how it reacts.

</details>

Works on phones, tablets and desktops. On touch screens, tap or drag on the Video preview to see each preset's effect.

- **Presets:** 30 grainy neon gradients (1080 × 1350) in a 3D drag reel with a full-screen preview.
- **Generator:** edit any preset or build your own pattern; palette, grain, softness, rotation, aspect ratio, 1080/2160 px PNG export, and a Video mode: a 6 s looping clip with a slow liquid flow and its own hover or tap effect per preset (ripple, lens, pinch, swirl, bend, tilt, colour shift, spotlight, glitch, light trail).
- **Loader:** preset prints flick past in a stack while a big percentage counts up with the fonts and images loading; then the screen lifts away. Shows at least 1.2 s, never more than 5 s.
- **Make your Wrapped:** fill three story pages (photo, name, stream total, top artists/songs, genre, cover arts) and download them as PNGs.

## Run it

It's a static site. Serve the folder with any static server, for example:

```
python3 -m http.server 8000
```

## Files

- `index.html` – the whole app (HTML, CSS, JS)
- `presets/` – full-size preset images, `thumbs/` – previews
- `bg/` – the three recap page backgrounds
- `fonts/` – web fonts (Brown Pro, Usual). These are commercial typefaces; check your licence before hosting them publicly.
