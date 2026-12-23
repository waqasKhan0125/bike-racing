# 🏍️ Pathan Bike Racing

A pseudo-3D highway bike racing game by **Waqas Mahsood** — behind-the-bike view,
perspective road with curves and hills, traffic overtaking, near-miss combos,
nitro, wheelies and coins. Emerald Gold theme, playable on mobile and desktop.

**▶ Play:** https://waqaskhan0125.github.io/bike-racing/

## Features
- Pseudo-3D road: curves, hills, rumble strips, lane markings, fog
- Detailed sport bike + rider from behind, leaning into steering, wheelie balance
- Traffic: cars, PATHAN truck, rickshaws — overtake for near-miss combo (up to x8)
- Nitro boost with FOV/speed effect, coins, milestones, day-to-dusk sky
- Billboards, street lamps, trees, city skyline and mountains with parallax
- Premium glass HUD, big speedometer, countdown start, pause, best score
- Sound effects (WebAudio, off by default)

## Controls
| Action | Keyboard | Mobile |
|---|---|---|
| Steer | ◀ ▶ / A D | ◀ ▶ buttons |
| Gas | ▲ / W | GAS button |
| Brake | ▼ / S | BRAKE button |
| Nitro | SPACE / Shift | NITRO button |
| Wheelie | Hold E (above 78 km/h) | Hold WHEELIE |
| Pause | P / Esc | ⏸ button |

## Tech
Single self-contained `index.html` — HTML, CSS and JavaScript Canvas.
No frameworks, no external assets. Fixed-timestep physics, DPR-crisp fullscreen.

## Run locally
Open `index.html` in any browser, or serve the folder with any static server.
