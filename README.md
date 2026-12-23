# 🏍️ Pathan Bike Racing 3D

A **real 3D** motorcycle racing game by **Waqas Mahsood**, built with Three.js.
Procedural 3D superbike and rider, curved 3D highway, dynamic shadows, traffic,
nitro, wheelies and coins. Emerald Gold theme, playable on mobile and desktop.

**▶ Play:** https://waqaskhan0125.github.io/bike-racing/

## Features
- Real 3D (Three.js): perspective camera, fog, hemisphere + directional light with shadows
- Detailed procedural superbike: torus tyres, gold rims, forks, tank, fairing, exhaust,
  mirrors, headlight/tail light; rider with helmet, visor, racing suit
- 6 locations: City, Mountain, Desert, Forest, Night (headlight beam), Coastal — unlock by best distance
- 6 modes: Traffic Racing, Free Ride, Time Trial checkpoints, Distance, Speed Challenge, Career levels
- 5 cameras: Chase, First Person, Close Rear, Front, Cinematic (C key / 📷 button)
- Traffic: cars, sports cars, trucks, buses, rickshaws, rival bikes — near-miss combo up to x8
- Garage: rotate/zoom bike, bike + helmet colours, engine/brake/handling upgrades with coins
- Weather (Clear/Rain/Fog), graphics quality (Low/Medium/High), achievements, saved progress
- Smooth analog steering: hold-ramp + smoothed input + lateral-velocity spring,
  lean spring, camera lag/roll, drag-to-steer on touch screens
- Slipstream nitro charging, wheelie stunt bonuses, rival position (P1/P2…),
  daily challenge, race grade S/A/B/C, combo timer bar
- Gradient sky dome, sun glow, procedural asphalt texture, guardrails,
  exhaust smoke, tyre marks, crash slow-motion
- Sound: WebAudio engine/wind/gear-shift/whoosh/coin/crash (off by default)

## Controls
| Action | Keyboard | Mobile |
|---|---|---|
| Steer | ◀ ▶ / A D | ◀ ▶ buttons or drag on screen |
| Gas | ▲ / W | GAS button |
| Brake | ▼ / S | BRAKE button |
| Nitro | SPACE / Shift | NITRO button |
| Wheelie | Hold E (above 75 km/h) | — |
| Camera | C | 📷 button |
| Pause | Esc | ⏸ button |

## Tech
Single `index.html` + Three.js 0.160.0 from CDN. All models are procedural
geometry — no external model/texture assets. Object pooling/recycling for
road segments, traffic and coins.

## v7 quality pass
- Clearcoat paint + generated environment reflections, layered two-tone fairing
  with gold pinstripes, dual headlights/DRL, tank pads, seat stitching,
  sprocket/caliper/lever detail, rider suit armour/stripes, helmet graphics
- Denser world: window-textured buildings with shop signs, traffic lights,
  direction signs, power-line poles, bridges and underpasses over the road,
  painted lane arrows, cat-eye reflectors, ground texture, birds
- Time-of-day progression (day → sunset → dusk) on City/Desert/Coastal:
  sun sinks, sky/fog shift, lamps/buildings/coins glow, headlight auto-on
- Traffic detail: brake lights when you close in, blinking indicators on
  lane changes, mirrors, plates, head/tail glow
- Game feel: speed-lines/vignette overlay, near-miss micro slow-mo,
  countdown camera sweep, crash camera orbit, win confetti, first-race tutorial
- Layered engine audio + nitro backfire (off by default), vibration toggle
