# Neon Cat's Cradle

Stretch glowing neon strings between your fingertips. A single-file web app that uses **MediaPipe Hands** to track both hands through your webcam and **p5.js** to draw elastic, glowing "cat's cradle" strings between them.

**Live demo:** https://ameer-sys.github.io/neon-cats-cradle/

## How it works
- **Camera:** asks for webcam permission and shows the feed mirrored, like a mirror.
- **Hand tracking:** MediaPipe Hands tracks up to two hands (21 landmarks each), with smoothing to cut jitter.
- **Strings:** each string is a quadratic curve whose control point is a damped spring pulled toward a sagging midpoint. Slack strings sag, wobble, look thicker and shift toward cyan. Stretched strings go taut and thin and shift through magenta to yellow.
- **Glow:** Canvas `shadowBlur` plus additive (`lighter`) blending, with a cyan → magenta → yellow gradient along each string.
- **Sparks:** touching a left fingertip to a right fingertip sets off a particle burst and a shockwave ring.

## Controls
| Key | Toggle |
|-----|--------|
| `V` | Camera feed on/off (off = midnight-blue background with glowing hand silhouettes) |
| `L` | Laser-beam strings (white-hot core + halo) vs. soft elastic strings |
| `P` | Fingertip-touch sparks |
| `C` | CRT scanline overlay |
| `S` | String pattern: cradle → parallel → web (all 25 connections) |
| `H` | Hide/show the panel (tap the screen to bring it back on mobile) |

## Run locally
Browsers only give camera access on `https://` or `localhost`:
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Performance notes
- `pixelDensity(1)` keeps high-DPI screens from rendering 4× the pixels.
- Frames go to MediaPipe only when the previous one is done, so frames never queue up.
- The lighter model (`modelComplexity: 0`) is used on phones.
- Particles fake their glow with layered discs instead of `shadowBlur`, and the CRT overlay is drawn once to an offscreen buffer.

All processing happens in your browser. No video leaves your device.
