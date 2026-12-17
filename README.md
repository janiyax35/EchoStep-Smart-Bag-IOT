# EchoStep Smart Bag: sample landing page

> **This is a sample, not the final website.** It is a first draft to show the client the idea and collect feedback. The product name "EchoStep", the text and the specs are placeholders until the real details are agreed.

A landing page for a smart school bag for blind and low-vision students. An ultrasonic sensor on the front strap detects obstacles and warns the student with beeps or vibration, faster as an obstacle gets closer.

## What's on the page

- **360° product view**: the real bag turns as you move the mouse across it (or swipe on a phone), with buttons for Back, Side, Front and Other side and labels on the sensor and battery pack. It is built from 119 frames taken from a turntable video.
- **"Hear what the student hears" demo**: drag the obstacle closer and the browser plays the warning beeps, from slow to a steady stop tone.
- How it works, features, button and sound guide, specifications, FAQ and a sample contact form (it does not send anything).

## Run it locally

It is a static site: `index.html` plus the `frames/` folder. No build step.

```powershell
python -m http.server 8000
```

Then open http://localhost:8000.

## Hosting

Any static host works (Vercel, Netlify, GitHub Pages, Cloudflare Pages). Serve the repository root as-is.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole page: HTML, CSS and JavaScript |
| `frames/f000.webp` – `frames/f118.webp` | 360° frames, 720 × 900 WebP, about 2 MB in total |

## Copyright

© 2026 Janith Deshan. All rights reserved. See [LICENSE](LICENSE).

Designed and built by **Janith Deshan** · [janith.dev](https://janith.dev) · [GitHub](https://github.com/janiyax35) · [LinkedIn](https://linkedin.com/in/janithdeshan)
