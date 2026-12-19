# Funicular: Interactive Structural Mechanics

**Version:** 1.0.0 (Release Candidate)  
**Author:** Guilherme Menezes Pereira  
Civil Engineering Undergraduate, Universidade FUMEC (Brazil)  
Technical Diploma in Information Technology, COTEMIG (Brazil)

---

[Open Funicular](https://funicular-xi.vercel.app/) · [Portfólio em português](https://guilhermemenezespereira.com/projetos/funicular/) · [English portfolio](https://guilhermemenezespereira.com/en/projects/funicular/)

## Overview

**Funicular** is an interactive virtual laboratory for structural mechanics, applied physics, and computational experimentation. Built as a standalone, client-side web application (`index.html`), it transforms classical structural analysis concepts into real-time visual and mathematical experiments.

Designed with an engineering drafting-table aesthetic (warm technical paper, subtle millimeter grid, structural blue members, vermilion loads, and teal support reactions), Funicular prioritizes clarity, precision, and direct manipulation without backend dependencies or external build pipelines.

> **Educational Disclaimer:** Funicular is an independent educational, academic, and portfolio project. It is not certified structural engineering software and must not be used for professional structural design, code compliance, or engineering sign-off.

---

## Key Features

1. **Interactive Drafting Board (`Prancheta / Workspace`)**
   - 2D structural editor with pan, zoom, millimeter grid snapping, and node snapping.
   - Support for nodes, Euler-Bernoulli beams, truss members, pin/roller/fixed supports, concentrated loads, uniformly distributed loads (UDLs), and trapezoidal loads.
   - Real-time overlays for Axial Force (`N`), Shear Force (`V`), Bending Moment (`M`), Deformed Shape (with adjustable visual amplification), and Tension/Compression indicators.
   - Synchronized bottom `N/V/M` diagram strip, hover probe, 40-state Undo/Redo history, and full keyboard shortcuts.
   - 10 built-in classical structural experiments.

2. **Cross-Section Laboratory (`Seções / Cross-Sections`)**
   - Interactive parametric calculator for Rectangular, Solid Circular, Hollow Circular (Tube), I-Beam, and T-Beam cross-sections.
   - Computes cross-sectional area (`A`), centroid `(xc, yc)`, second moments of area (`Ix`, `Iy`), radii of gyration (`rx`, `ry`), and elastic section moduli (`Wx`, `Wy`).
   - Dimensioned, hatched SVG technical drawing with one-click assignment of `A` and `Ix` to selected or all structural members.

3. **Material Library (`Materiais / Materials`)**
   - Representative educational presets for Structural Steel (`E = 200 GPa`), Concrete C25 (`28 GPa`), Aluminum 6061-T6 (`69 GPa`), and Timber C30 (`14.5 GPa`).
   - Supports creating custom materials and assigning them directly to members.

4. **Structural Comparison Mode (`Comparar / Compare`)**
   - Side-by-side Model A (Baseline) vs. Model B (Variant) with synchronized dual SVG viewports.
   - Independent controls for span, loading, stiffness, and support conditions, paired with a live absolute and percentage delta table.

5. **Mathematical Validation Suite (`Validação / Validation`)**
   - 44 automated analytical benchmark checks executed directly in the browser.
   - Covers simply supported, cantilever, fixed-fixed, and continuous beams, trusses, portal frames, 30-degree rigid-body rotation invariance, linear superposition, cross-section formulas, instability/zero-length detection, and global equilibrium residuals.

6. **Professional A4 Engineering Report & Export**
   - Print-ready A4 technical report (`@page { size: A4; margin: 15mm; }`) with editable project title and author, vector diagrams, geometry/material/reaction/displacement tables, equilibrium verification, and limitations.
   - Export/Import JSON (`funicular.model.v1`), Export SVG, Export CSV, and URL hash sharing (`#model=...`).

---

## Mathematical Foundations

- **Solver:** 2D Direct Stiffness Method (DSM) for plane frames and trusses.
- **Beam Formulation:** Classical Euler-Bernoulli beam theory (linear elastic, small displacements, neglecting shear deformation).
- **Distributed & Interior Loads:** Exact fixed-end forces and clamped-clamped particular deflections.
- **Numerical Stability:** Gaussian elimination with partial pivoting, singularity/instability detection, and global static equilibrium verification.

---

## Run locally

Open index.html in a modern desktop browser. The solver runs locally. The interface requests Google Fonts and KaTeX from external CDNs. The local test run used browser fallback fonts with network requests disabled.

## Verification

The included test suite reported 44 passes and 0 failures in Chrome. See [test results](testes.tsv) and [validation screenshot](validacao.png). These internal checks do not establish professional suitability. This release copy reconnects the manual test button. The original Gemini Canvas export is preserved separately.

## Interface

![Funicular workspace](prancheta.png)

## Credits

Guilherme Menezes Pereira. Development assisted by Gemini Canvas. Release preparation and test-button correction assisted by Codex. MIT license.
