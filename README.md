# Neoclassical Cost–Technology Evolution Model

An interactive economic model and visualizer illustrating how costs decline as technology and quality improve over time — grounded in neoclassical growth theory.

Built by **Max Ruskowski**.

## Live Demo

> Deployed via GitHub Pages: `https://maxfido.github.io/neoclassical-tech-cost-model`

## The Model

The visualizer implements a full neoclassical cost-technology framework combining three compounding mechanisms:

| Mechanism | Equation | Source |
|---|---|---|
| Total Factor Productivity | A(t) = A₀ · e^{λt} | Solow (1956) |
| Wright's Law (learning curve) | C(N) = C₀ · N^{−b} | Wright (1936), Arrow (1962) |
| Quality-adjusted pricing | P*adj = P_nom / Q(t) | Nordhaus (2007) |
| Long-Run Average Cost | LRAC = FC(t)/q + c₀/A(t) + d₀·q/A(t) | Cost minimisation |

### Key Constraints

**Growth & Productivity Parameters**
- `λ ≥ 0` — TFP growth rate (Solow residual; advanced economies: 1–3%/yr)
- `0 < LR < 1` — Learning rate per doubling of cumulative production (empirical: 10–35%)
- `γ ≥ 0` — Quality improvement rate (electronics: 3–8%/yr)
- `0 < α < 1` — Capital share in Cobb-Douglas (US empirical: ~0.33)
- `g > 0` — Production volume growth rate (drives learning-curve traversal)
- `δ ≥ 0` — Fixed-cost annual decay rate

**Cost Structure Parameters**
- `A₀ > 0` — Initial TFP level (strict: A₀ = 0 collapses output)
- `FC₀ > 0` — Initial fixed costs (creates economies of scale)
- `c₀ > 0` — Variable cost coefficient (base marginal cost per unit)
- `d₀ > 0` — Diseconomy-of-scale coefficient (**required** for U-shaped LRAC)
- `N₀ > 0` — Initial cumulative production stock
- `T > 0` — Time horizon in years

## Features

- **4 interactive charts**: LRAC curves, Wright's Law learning curve, cost & technology indices, cost-reduction decomposition
- **12 adjustable parameters** with economic constraint labels and justifications
- **Animated timeline** — play through the full projection horizon
- **Light / dark mode** toggle
- **Real-world benchmarks**: semiconductors, solar PV, Li-ion batteries, hard disk drives

## Usage

Open `index.html` directly in any modern browser — no build step, no dependencies beyond Chart.js (loaded from CDN).

## References

- Solow, R. (1956). A contribution to the theory of economic growth. *QJE*.
- Arrow, K. (1962). The economic implications of learning by doing. *RES*.
- Wright, T. (1936). Factors affecting the cost of airplanes. *Journal of Aeronautical Sciences*.
- Nordhaus, W. (2007). Two centuries of productivity growth in computing. *Journal of Economic History*.
- Gollin, D. (2002). Getting income shares right. *JPE*.
