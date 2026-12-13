# Escaping Sharp Valleys
### A stochastic-differential-equation view of mini-batch SGD

A self-conducted investigative study, written after my bachelor's degree.

> **Note:** This is a personal learning project. The ideas are well known
> (see Jastrzębski et al., Xie et al., Zhu et al.). It is my attempt to derive
> and check them myself, not new research.

## Question
Why does noisy mini-batch SGD leave sharp minima exponentially faster than wide ones,
and when does the continuous SDE model stop being valid?

## Highlights
- SGD → SDE with temperature ∝ η/B.
- Eyring–Kramers escape time ~ exp(B·w² / (η·σ²)): width, not depth, protects a minimum.
- A 1D double-well example gives ~3×10¹⁹ difference in escape time.
- Monte Carlo check: simulated mean escape ≈ 7.3×10³ vs. 7.4×10³ predicted.
- The model fails as ηλ_max → 2.

## Contents / Reproduce
(same layout as above; `python code/mc_escape.py`)

## Limitations
1D hand-built example; no experiments on real networks; Gaussian noise assumed.

## Licence
Text and figures: CC BY 4.0. Code: MIT.
