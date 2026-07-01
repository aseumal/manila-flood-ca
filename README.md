# When does Metro Manila flood?
### A cellular automaton investigation into urban flood thresholds

**Authors:** Anthony Seumal & Gil Orense
**Published:** 2026 · Asian Institute of Management, PhD Data Science

---

## What this is

A scrollytelling data investigation that asks one question: does Metro Manila flood gradually, or does it cross a threshold?

The answer, recovered from the simplest possible model, is a **directed-percolation phase transition** — a sharp but continuous onset at a critical wetting probability p_c ≈ 0.705, consistent with the published 1+1D directed-site-percolation value to three significant figures.

**[→ View the live scrollytelling page](https://aseumal.github.io/manila-flood-ca/)**

---

## The model

The deterministic backbone is **Wolfram Rule 250**: a cell activates if either lateral neighbour is active. The rule is made probabilistic by replacing its six wetting outputs with a probability **p**, while keeping the two dry outputs (000 and 010) at zero.

At p = 1 the model is exactly Rule 250. At p = 0 it collapses to Rule 0 (absorbing state). Sweeping p between 0 and 1 walks through the interior of the 8-dimensional binary rule cube — the only region where a phase transition can appear.

Under the 1+1D corridor assumption, this is the **Domany–Kinzel stochastic cellular automaton** on the site-directed-percolation diagonal (p₁ = p₂ = p).

| Regime | PAGASA warning | CA behaviour |
|---|---|---|
| p < p_c | Yellow | Absorbing state: wet activity dies out |
| p ≈ p_c | Orange | Critical filament: branching, neither dying nor spreading |
| p > p_c | Red | Active phase: persistent, system-level flood |

The order parameter follows the directed-percolation relation:

```
ρ ~ (p − p_c)^β,  β ≈ 0.276  (1+1D directed percolation)
```

---

## What the page contains

- **Anchoring concepts** — Rule 250 foundation, Domany–Kinzel connection, directed-percolation universality class, stochastic analogue of Wolfram's behavioural classes, and a 1D vs 2D scope note
- **7-step scrolling story** — animated Metro Manila schematic map driven by the CA; each step corresponds to a PAGASA warning level or a theoretical result
- **Rule family gallery** — all 256 elementary CA rules in context, showing where Rule 250 sits among its relatives (Rule 0, Rule 110, Rule 184, Rule 22, Rule 232, Rule 255)
- **Five questions summary** — what was investigated, what rule, three simulation views, what was learned, and four open extensions
- **References** — 6 primary sources (Wolfram 2002, Domany & Kinzel 1984, Jensen 2004, Hinrichsen 2000, Cook 2004, PAGASA 2012)

---

## Technical notes

The page is **fully self-contained**: all images are base64-embedded, all CSS and JavaScript are inline. No build step, no server, no dependencies. Open the HTML file directly in any browser.

**Scope:** The theoretical p_c ≈ 0.705485 applies to the 1+1D Domany–Kinzel corridor model. The Metro Manila map is a spatial visualisation and empirical motivation, not a hydrodynamic simulation. A full 2D geographic flood CA would require its own neighbourhood definition and threshold.

**This is a threshold model, not a flood forecast.** PAGASA warning thresholds are empirical anchors and interpretive references, not model inputs.

---

## References

1. Wolfram, S. (2002). *A New Kind of Science.* Wolfram Media. [Rule 250, four-class taxonomy]
2. Domany, E. & Kinzel, W. (1984). Equivalence of cellular automata to Ising models and directed percolation. *Physical Review Letters,* 53(4), 311–314.
3. Jensen, I. (2004). Low-density series expansions for directed percolation: III. *Journal of Physics A,* 37(27), 6899–6915. [p_c = 0.705485 for 1+1D site-DP]
4. Hinrichsen, H. (2000). Non-equilibrium critical phenomena and phase transitions into absorbing states. *Advances in Physics,* 49(7), 815–958.
5. Cook, M. (2004). Universality in elementary cellular automata. *Complex Systems,* 15(1), 1–40. [Rule 110 Turing completeness]
6. PAGASA (2012). Rainfall warning system. Philippine Atmospheric, Geophysical and Astronomical Services Administration.

---

## About the authors

**Anthony Seumal** is a PhD Scholar in Data Science at the Asian Institute of Management, where he also teaches Big Data and AI Agents in the MSDS program. He is Head of Software Quality at Cambridge University Press & Assessment Philippines and founder of Ministry of Testing Philippines and AI Testing Philippines.
[LinkedIn](https://linkedin.com/in/anthonyseumal) · [Medium @qualityinmind](https://medium.com/@qualityinmind) · [GitHub @aseumal](https://github.com/aseumal)

**Gil Orense** — co-investigator.

---

*A PhD Data Science activity · Asian Institute of Management · 2026*
