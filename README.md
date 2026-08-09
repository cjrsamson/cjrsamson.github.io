# Justine Samson — Portfolio

Static site. No build step, no dependencies. `index.html` plus a `media/` folder.

```
index.html
media/
  tally-1.jpg  tally-2.jpg  tally-3.jpg
  bridgee-family.mp4   bridgee-family.jpg
  bridgee-restaurant.mp4  bridgee-restaurant.jpg
```

Total size: about 8 MB.

## Deploy free — pick one

### Vercel (you already use it for Tally)
1. Push this folder to a new GitHub repo, e.g. `cjrsamson/portfolio`.
2. On vercel.com: Add New → Project → import the repo.
3. Framework preset: **Other**. Leave build command empty, output directory `./`.
4. Deploy. You get `portfolio-xxx.vercel.app` and can attach a custom domain later.

### GitHub Pages
1. Push to a repo named `cjrsamson.github.io` (or any repo).
2. Repo → Settings → Pages → Source: `Deploy from a branch`, branch `main`, folder `/ (root)`.
3. Live at `https://cjrsamson.github.io`.

### Netlify
Drag this whole folder onto netlify.com/drop. Done.

## Notes

- **The ElevenLabs FAQ agent** is embedded in the Venteeve section and loads from
  `unpkg.com`. The widget may render inline in the bordered panel or float to the
  corner of the screen depending on the widget version — the copy in that panel
  works either way.
- **Videos** were re-encoded from HEVC to H.264 so they play in Chrome, Firefox and
  Edge (the originals were Safari-only). They use `preload="none"` with poster
  images, so nothing downloads until someone presses play.
- **BridgeeChat stack**: the title block currently describes the capability rather
  than the tools. Replace the `Stack` field in the BridgeeChat title block with the
  actual stack once you're ready to name it. Search for `BridgeeChat — live` in
  `index.html`.
- Fonts load from Google Fonts. Nothing else is fetched from a third party.
