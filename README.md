# 🦖 ADIN T-Rex Runner

A tiny endless runner starring ADIN's geometric T-rex mascot — jump the cacti,
duck the birds, and see how far the little rex can run before the desert wins.

![ADIN T-Rex Runner mid-play](screenshot.png)

## Play

Open `index.html` in any browser. That's it — one self-contained file, no
install, no internet needed. Works on phone and desktop.

## Controls

| Action | Desktop | Phone |
|---|---|---|
| Jump (hold = higher) | `Space` / `↑` | Tap |
| Duck / slam down | `↓` | Swipe down |
| Pause | `P` or ⏸ button | ⏸ button |
| Mute | `M` or 🔊 button | 🔊 button |
| Start / restart | `Space` / `Enter` | Tap |

## What's inside

- **Geometric faceted T-rex** drawn entirely in code (canvas polygons) in
  ADIN blue — running legs, tiny arm, teeth, duck pose, X-eyes on crash.
- **Obstacles:** single and clustered cacti (one grows a flower), plus purple
  pterodactyls at two heights after score 220 — duck under the high ones,
  don't jump into them.
- **Day–night cycle** that slowly shifts the whole palette: starry ADIN-navy
  night → dawn → bright desert day → dusk, with sun, moon, parallax
  mountains and dunes.
- **Score** top-right, high score saved in `localStorage`, flash + blip every
  100 points, speed that keeps creeping up.
- **Sound:** tiny WebAudio bleeps (jump / milestone / crash), mutable,
  remembered between visits. No audio files.
- Retina-crisp, responsive, no page scroll while playing.

Add `?demo=1` to the URL and the rex plays by itself (attract mode — also
how the screenshot above was taken).

## Status

Honest status: complete and playable, verified in headless Chrome
(start → jump → pause → crash → game over, zero console errors, desktop +
mobile portrait screenshots checked). Not published anywhere yet — drop the
single `index.html` on the ADIN site or any static host when ready.

Built by **ADIN** — [adin-company.netlify.app](https://adin-company.netlify.app)
