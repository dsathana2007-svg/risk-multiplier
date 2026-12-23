# Risk Multiplier

A 2D push-your-luck climbing game built as a single self-contained HTML5 file. Climb higher to raise your points multiplier, or bank your winnings before you slip and fall. Virtual points only.

## Levels

| Level | Name | Base Risk | Risk / Step | Multiplier / Step | Target Score | Special Mechanic |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Green Hills | 10% | +3% | +0.2× | 700 pts | Sunny sky & gentle climbs |
| 2 | Stormy Cliffs | 15% | +5% | +0.4× | 900 pts | 25% wind gust chance (+10% risk) & rain |
| 3 | Volcano Peak | 20% | +7% | +0.8× | 1200 pts | One-use fall shield & rising embers |

## Gameplay & Formulas

- Each level gives you **5 runs** to hit the target score.
- Each successful **Climb** increments the step count and raises both your multiplier and fall risk:
  - `multiplier = 1 + levelMultiplier × step`
  - `bankNow = round(100 × multiplier)`
  - `fallRisk = min(95, baseRisk + riskPerStep × step + (wind ? 10 : 0))`
- **Bank** locks in your current payout and advances to the next run.
- Falling loses all unbanked points for that run (unless protected by the Volcano Peak shield).

## Features

- Crisp DPR-aware HTML5 Canvas rendering with parallax mountains, drifting clouds, rain streaks, and volcano embers
- Procedural **Web Audio API** sound effects with a **Sound on/off** toggle
- Automatic **Light / Dark theme** support (`prefers-color-scheme` and `data-theme`)
- **Reduced motion** support via `prefers-reduced-motion: reduce`
- Accessible status updates with `aria-live="polite"`
- Direct level selector from the intro screen

## Run Locally

No build step or dependencies required — open `index.html` directly in any modern web browser.
