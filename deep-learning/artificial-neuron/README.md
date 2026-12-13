# Artificial Neuron Simulator

Version: **1.0.0**

## Learning objective

Explore how two inputs, two weights and a bias affect the weighted sum and sigmoid activation of a single artificial neuron.

Open [index.html](index.html) locally in a browser. No installation or server is needed.

## Mathematics

- z = x1*w1 + x2*w2 + b
- a = 1/(1 + exp(-z))

Default inputs: x1=0.8, x2=0.5, w1=0.7, w2=-0.3, b=0.1. Expected z=0.51 and a≈0.6248064745.

All five parameters can be adjusted between -2 and 2 in steps of 0.1.

## Acceptance

The component was manually tested in Notion on 2026-12-14: diagram, sliders, live recalculation, reset and JavaScript self-check all passed (5/5). Numerical self-checks passed (3/3).

Mobile layout, keyboard accessibility and both color themes have not been independently validated. The component does not persist state.

## Changelog

- 1.0.0 — initial functional pilot, standalone HTML.
