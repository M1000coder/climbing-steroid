# 🧗 Climbing Steroid

**Rope, falls and training loads measured, not guessed.**

Twelve calculators with real formulas, live results, favourites, copyable summaries and JSON import/export — in one file that runs entirely in your browser. Built for climbers and boulderers who want the number now, not another account.

![Climbing Steroid](assets/hero.svg)

## Try it

Open `index.html`, or use the live page: https://m1000coder.github.io/climbing-steroid/

Pick a tool, type your numbers, read the result. Star your favourites; they are remembered on this device only.

## The 12 tools

- **Rope length needed** (m)
- **Quickdraws needed** (draws)
- **Fall factor** (factor)
- **Hangboard load** (kg)
- **Finger strength ratio** (% body weight)
- **Session volume** (moves)
- **Grade progress** (grades/year)
- **Chalk monthly** (g/month)
- **Shoe resole value** (€/session)
- **Approach time** (minutes)
- **Rest between attempts** (minutes)
- **Gym cost per visit** (€/visit)

## Honest limits

- Estimates from standard formulas and the assumptions shown in each field — verify critical values (safety, health, money) before acting.
- Nothing is uploaded: no account, no tracking, works offline after first load.
- Data lives in your browser's localStorage; export JSON to keep a copy.

## Run the tests

```bash
node tests/test.js
```
