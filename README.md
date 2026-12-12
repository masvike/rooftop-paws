# Rooftop Paws

A one-finger jumping game for the browser and the phone home screen: an orange kitten runs across night-time rooftops.

- **Tap** to jump, **hold** to jump higher, **tap again in the air** for a double jump
- Leap over the gaps between roofs and over chimneys (you can also land on top of a chimney)
- Catch fish: each one adds 10 to your score
- The run gets faster and the gaps wider the further you go
- Score = distance + fish × 10; your best score is saved on the device
- Sounds made in the browser, with an on/off button
- Works offline once installed

## Install on a phone

The game runs from GitHub Pages at `https://masvike.github.io/rooftop-paws/`.

- **iPhone:** open the address in Safari → Share → Add to Home Screen
- **Android:** open it in Chrome → ⋮ menu → Install app

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game (HTML, CSS and JavaScript in one file) |
| `manifest.webmanifest` | App name, colours and icons for "Add to Home Screen" |
| `sw.js` | Service worker that caches the game for offline play |
| `icon-*.png` | App icons |
| `tools/build.py` | Adds the web-app tags to a plain game page |

When you change `index.html`, also bump `VERSION` in `sw.js` so installed copies pick up the update.
