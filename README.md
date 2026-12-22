# 🏍 Pathan Bike Racing

A professional 2D endless motorcycle racing game built with plain **HTML, CSS and JavaScript (Canvas)** — no frameworks, no external assets, no build step. Just open `index.html` and ride.

Part of [Waqas Mahsood's](https://github.com/waqasKhan0125) portfolio projects, styled in his Emerald Gold theme (deep green + gold).

## ▶ Play

- **Online:** enable GitHub Pages on this repo (Settings → Pages → Deploy from a branch → `main` → `/ (root)`), then visit `https://waqaskhan0125.github.io/Bike-Racing-Game/`
- **Locally:** download/clone and open `index.html` in any modern browser.

## 🎮 How to play

Overtake traffic, collect gold coins, pop wheelies and burn nitro. Near misses build your combo multiplier — but one crash ends the ride.

| Action | Keyboard | Mobile |
| --- | --- | --- |
| Accelerate | `D` / `→` | ▶ button |
| Brake | `A` / `←` | ◀ button |
| Change lane | `W` / `S` or `↑` / `↓` | ▲ ▼ buttons |
| Nitro boost | `Space` / `Shift` | NITRO button |
| Wheelie | hold `E` (above 55 km/h) | WHEELIE button |
| Pause | `P` / `Esc` | ⏸ Pause button |

## ✨ Features

- **Detailed hand-drawn bike & rider** — spinning spoked wheels, emerald fairing with gold stripe, helmet with visor, exhaust, engine and animated lean/wheelie physics (lean too far and you flip!)
- **Parallax world** — gradient sky, glowing sun, drifting clouds, snow-capped mountains, a lit city skyline, trees and street lamps, all scrolling at different speeds
- **Traffic system** — multi-lane cars with their own speeds, headlights, horns when you approach fast, near-miss detection with combo scoring
- **Coins & combo** — coin arcs and lines, combo multiplier up to x8, coins refill a little nitro
- **Nitro boost** — blue flame, particle trail, speed lines, refillable meter
- **Progressive difficulty** — traffic gets denser and top speed rises the further you ride
- **Professional HUD** — score, coins, distance, combo indicator, circular speedometer, nitro bar, best-score saving (localStorage)
- **Start / pause / game-over screens** with final stats and instant restart
- **Optional sound** — WebAudio engine hum that follows your speed, coin/near-miss/crash effects, muted by default
- **Fully responsive** — 16:9 canvas that fits phone screens, on-screen touch controls on touch devices
- **Smooth 60 fps** — `requestAnimationFrame` with delta-time physics, so gameplay speed is identical on every display

## 🛠 Tech

- HTML5 Canvas 2D for all rendering (every sprite is drawn in code)
- Vanilla JavaScript — no libraries
- CSS custom properties, glassmorphism HUD pills, responsive layout
- WebAudio API for synthesized sound (no audio files)

## 📁 Structure

```
Bike-Racing-Game/
├── index.html   ← the whole game (HTML + CSS + JS)
└── README.md
```

## 👨‍💻 Author

**Waqas Mahsood** — Software Engineer, Pakistan
[GitHub](https://github.com/waqasKhan0125) · [Portfolio](https://waqaskhan0125.github.io/Portfolio-khan/) · [LinkedIn](https://www.linkedin.com/in/muhammad-waqas-a47bb5448)
