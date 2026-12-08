# Factor Constellations

A browser game that teaches factor analysis through 11 short missions, built for M.A. Psychology (PSY8103P, Practical I).

**Play:** open `index.html` in any modern browser, or use the GitHub Pages link once Pages is switched on.

## What it covers

| Mission | Concepts |
|---|---|
| 1 Spot the Constellations | Correlation matrix, latent factor |
| 2 Loading Lab | Factor loading, squared loading |
| 3 Communality Forge | Communality (h²), uniqueness |
| 4 Eigenvalue Tower | Eigenvalue, variance explained |
| 5 The Gatekeeper | Bartlett's test of sphericity, KMO |
| 6 Wring the Towel | Factor extraction, PCA vs PAF |
| 7 Scree Summit | Kaiser rule, scree plot, parallel analysis |
| 8 Rotation Dial | Rotation, simple structure, orthogonal vs oblique |
| 9 Name the Stars | Interpreting loadings, cross-loadings, factor scores, reification |
| 10 Explore or Confirm | EFA vs CFA, fit indices |
| 11 The Grand Constellation | The whole procedure, in order |

Every mission uses one teaching dataset: six exam-attitude items (three test-anxiety items, three study-discipline items), N = 250. The numbers are constructed for teaching and are internally consistent; they are not data from a real study.

## How it works

- Each mission mixes short teaching cards with hands-on challenges (sliders, drag-and-drop, a rotation dial, a scree plot to tap).
- Stars: no slips = 3, one or two slips = 2, more = 1. XP streaks double at 3 in a row and triple at 5.
- Progress is saved in the browser (localStorage) on the device being used.
- Sound effects are synthesised in the browser; the speaker button mutes them. Reduced-motion settings are respected.

It is a single self-contained HTML file. The only external request is Google Fonts.
