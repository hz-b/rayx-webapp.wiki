# Reflectivity Curve

## Overview

The Reflectivity Curve feature calculates and visualizes the reflectivity of a mirror element across a range of photon energies (eV). It takes a single RML file as input, sweeps through a user-defined energy range, traces the beamline at each energy step, and plots the resulting reflectivity as an interactive curve.

---

## How It Works

### 1. Input

The user uploads an RML file that must contain exactly **two elements**:
- A **point source** that emits a configurable number of rays
- A **mirror element**

The user also configures the following parameters via the web interface:

| Parameter | Description | 
|---|---|
| `min_e` | Minimum photon energy (eV) |
| `max_e` | Maximum photon energy (eV) |
| `angle` | Grazing incidence angle (°) |
| `material` | Mirror substrate material (element symbol) |
| `density` | Substrate density |
| `roughness` | Substrate roughness |

**Available materials:** Ac, Ag, Al, Ar, As, At, Au, B, Ba, Be, Bi, Br, C, Ca, Cd, Ce, Cl, Co, Cr, Cs, Cu, Dy, Er, Eu, F, Fe, Fr, Ga, Gd, Ge, H, He, Hf, Hg, Ho, I, In, Ir, K, Kr, La, Li, Lu, Mg, Mn, Mo, N, Na, Nb, Nd, Ne, Ni, O, Os, P, Pa, Pb, Pd, Pm, Po, Pr, Pt, Ra, Rb, Re, Rh, Rn, Ru, S, Sb, Sc, Se, Si, Sm, Sn, Sr, Ta, Tb, Tc, Te, Th, Ti, Tl, Tm, U, V, W, Xe, Y, Yb, Zn, Zr

A sample **rml-file** can be found under `example_beamlines/reflectivity.rml'.

### 2. Beamline Generation

The app modifies the uploaded RML file with the user-supplied parameters and generates one beamline per energy step in the range `[min_e, max_e]`. Each beamline is identical except for the photon energy of the source.

### 3. Tracing & Electric Field Calculation

For each beamline, the app:
1. Traces the beamline using the RAY-X engine
2. Builds a pandas DataFrame from the ray data
3. Separates rays by their `last_element_id` to identify which element they last interacted with
4. Calculates the **total electric field strength** for both the source and the mirror by summing the magnitudes of the electric field components:

$$E = \sum \sqrt{|E_x|^2 + |E_y|^2 + |E_z|^2}$$

### 4. Reflectivity Calculation

The reflectivity at each energy step is calculated as:

$$R = \left|\frac{E_{\text{mirror}}}{E_{\text{source}}}\right|$$

This gives the fraction of the total emitted field strength that was reflected by the mirror.

### 5. Output

The results are collected into a DataFrame, sorted by energy, and plotted as an interactive Plotly curve:
- **X-axis**: Photon Energy (eV)
- **Y-axis**: Reflectivity (0–1)

The plot also includes a data table below the curve for debugging and inspection.