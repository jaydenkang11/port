# 리스본과 칼리컷: 대항해교역기 (v59 Static Web Build)

Zero-build static web package ready for **GitHub Pages** or **Cloudflare Pages**.

## Deploy
1. **GitHub Pages:** Upload all files in this folder (`index.html`, `assets/`, `music/`) to your repository root (or `docs/`), then enable **Settings → Pages → Deploy from branch**.
2. **Cloudflare Pages:** Drag and drop this folder directly into **Workers & Pages → Create → Upload assets**.

## Adding Background Music (Optional)
Drop your 3 MP3 tracks into `music/` and wire their relative paths (`./music/...`) into the game's BGM list if desired.

## Adding More Mediterranean Panorama Strips
Drop additional wide strips into `assets/med_panos/` and stitch them into `assets/med_panorama_long.webp`.

## Key v59 Features
- Full static asset extraction (`./assets/...`) — lean `index.html` with no 8 MB single-file limit
- Seamless `5120×640` non-repeating Mediterranean oil panorama (`assets/med_panorama_long.webp`)
- Seasonal day/night ratios (`60:40` summer, `50:50` spring/autumn, `40:60` winter) synced 1:1 with voyage days
- Upper-corner anchored sun & lunar-phased moon + dense `160`-star clear-night sky with subtle Milky Way band
- `1.5×` slower visual sailing playback (days, rations, and economy unchanged)
- Taller full-bleed `4:5` portrait port arrival cards (`assets/arrive_*.webp`) with overlaid bottom buttons
