# Rithu

A birthday surprise website for Rithu, made for 5 December 2026. Most people will open it on a phone, so it's built mobile-first.

## What's in it

- **Gift screen.** People tap "Open your surprise" to start. The tap also lets the background video play with sound on phones.
- **Video background.** Rithu's video plays behind the whole page. It darkens as you scroll and clears again partway down.
- **Photo story by year (2023, 2024, 2026).** Each photo has its own scroll animation:
  1. Unwrap: a circle opens like a gift
  2. Reach: flies in toward you
  3. Doors: two Kalamkari-blue panels slide apart
  4. Flip: a card turns over
  5. Focus: blurry and pale, then sharp, with jasmine blooming on the frame
  6. Swing: hangs from a pin and sways into place
  7. Strips: the photo builds itself from sliding slices
- **Little-Rithu clip** in a polaroid. Tap it to hear its sound.
- **Birthday letter** that appears word by word.
- **Cake.** Tap the candles to blow them out, and a celebration starts.
- **Extras:** falling jasmine flowers, confetti, balloons you can pop, hearts wherever you tap, a music on/off button, and a "Send this wish" share button.

If someone has reduced motion turned on in their phone settings, the page shows everything without the animations.

## Open it

Double-click `index.html`, or serve the folder:

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Change the wording

Near the bottom of `index.html`:

```js
const WISH = {
  from: 'Your family', // who the wish is from (end of the letter)
  age: null,           // set a number, e.g. 5, to light that many candles
};
```

Photo captions and the letter are plain text in `index.html`. Search for the line you want to change.

## Put it online with GitHub Pages

1. On GitHub, open the repository's **Settings → Pages**.
2. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
3. After a minute or two the site is live at `https://<your-username>.github.io/Rithu/`.

Note: if the repository is public, anyone with the link can see the photos.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole site (HTML, CSS and JavaScript in one file) |
| `assets/rithu.mp4` | Background video (H.264, 720p, ~8 MB, converted from the iPhone .MOV) |
| `assets/little-rithu.mp4` | Polaroid clip (~1.8 MB) |
| `assets/photo1–7.jpg` | Photos resized for phones (~0.2–0.5 MB each) |
| `assets/poster.jpg`, `assets/little-poster.jpg` | Still frames shown while the videos load |

The original full-size photos and videos stay in the folder but are left out of git (see `.gitignore`). The site doesn't use them. The videos were converted from iPhone HEVC to H.264 so they also play on Android.
