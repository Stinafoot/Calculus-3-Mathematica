# Calculus III - Mathematica Project

A 12-question computational mathematics project completed in Wolfram Mathematica for MA 2733 (Calculus III). Covers parametric curves, polar coordinates, surface visualization, vector calculus, and differential geometry - all implemented symbolically and graphically in a single notebook.

---

## Overview

Each question pairs a mathematical concept from Calculus III with a Mathematica implementation: symbolic differentiation, integration, parametric plotting, 3D surface rendering, and vector operations. Results are verified by comparing symbolic outputs against known answers.

**Co-authors:** Christina Barefoot (ceb1003) & Lillian Butts (lmb934)
**Course:** MA 2733-03 - Calculus III

---

## Questions

### Q1 - Spirograph Curves (Hypotrochoids)
Parametric equations modeled after Spirograph toy curves:

```
x(t) = (a − b)cos t + h·cos((a−b)/b · t)
y(t) = (a − b)sin t − h·sin((a−b)/b · t)
```

Three distinct curves overlaid on one plot using different `(a, b, h)` values - integer, rational, and irrational parameters explored. Plotted with `ParametricPlot` over `t ∈ [0, 2π]`.

---

### Q2 - Tangent Line to a Parametric Curve
Given `x = t⁴ + 1`, `y = t³ + 1` at `t = 2`:

- Computes `dy/dx` using the parametric derivative formula `y'(t)/x'(t)`
- Solves for the tangent line equation: **y = (3/8)(x + 7)**
- Plots the original parametric curve and tangent line together

---

### Q3 - Surface of Revolution (Parametric Curve)
Revolves `x = (2/3)√(t³)`, `y = 2√t` about the y-axis over `0 ≤ t ≤ √3`.

Uses the arc length surface area integral:

```
S = 2π ∫ x(t) √(x'(t)² + y'(t)²) dt
```

**Result: 28π/9**

---

### Q4 - Polar Curve (One Full Cycle)
Plots `r = 1 + 5cos(5θ/3)` using `PolarPlot`. Determines the exact interval `[0, 6π]` required to trace exactly one complete cycle of the rose-like curve.

---

### Q5 - Area Between Polar Curves
Plots `r₁ = 5 + 5cosθ` (cardioid) and `r₂ = 5sinθ` (circle) on the same graph. Computes the area inside `r₁` and outside `r₂`:

```
A = (1/2)∫₀^(π/2) (r₁² − r₂²) dθ
```

**Result: 25(4 + π)/4**

---

### Q6 - Volume of a Tetrahedron via Triple Product
Vertices: `P(1,2,−1)`, `Q(1,7,2)`, `R(2,4,−1)`, `S(0,3,2)`

Uses the scalar triple product formula (without the built-in `Parallelepiped[]` command):

```
V = (1/6)|PQ · (PR × PS)|
```

**Result: 1**

---

### Q7 - 3D Quadric Surface Identification
Plots `9x² − y² + 9z² − 54x − 4y − 54z + 4 = 0` using `ContourPlot3D` with `"SolarColors"`.

**Identified as: Hyperboloid of One Sheet**

---

### Q8 - Heart Surface
Plots the implicit surface:

```
((x² + (9/4)y² + z² − 1)³) − x²z³ − (9/80)y²z³ = 0
```

Over domain `[-3, 3]³`. Produces a 3D heart shape.

---

### Q9 - Vector Calculus on a Space Curve
Given `r(t) = ⟨e^(−t), 4eᵗ, te^(−t)⟩`, computes symbolically:

- `r′(t)` - velocity vector
- `T(t)` - unit tangent vector `r′(t) / |r′(t)|`
- `r′′(t)` - acceleration vector
- `r′(t) × r′′(t)` - cross product

All results simplified with `Simplify`.

---

### Q10 - Arc Length Parameterization
Given `r(t) = ⟨24sin t, −24cos t, 7t⟩`, finds the point 25π units along the curve from `(0, −24, 0)` in the direction of decreasing `t`.

Sets up the arc length integral and solves `L(t) = 25π`:

```
L(t) = ∫ₜ⁰ √(x′² + y′² + z′²) dt
```

**Result: t = −π → point (0, 24, −7π)**

---

### Q11 - Curvature of a 3D Curve
Graphs `r(t) = ⟨t², ln t, t ln t⟩` on `1 ≤ t ≤ 5` using `ParametricPlot3D`. Computes the curvature function using the cross product formula:

```
κ(t) = |r′(t) × r′′(t)| / |r′(t)|³
```

Evaluates at `t = 1` (corresponding to point `(1, 0, 0)`).

**Result: κ(1) = √(5/6) / 3**

---

### Q12 - Unit Tangent and Normal Vectors
Given `r(t) = ⟨sin²t, cos³t, sin³t⟩`, computes:

- `T(t)` - unit tangent vector `r′(t) / |r′(t)|`
- `N(t)` - unit normal vector `T′(t) / |T′(t)|`

Both evaluated at `t = 3π/4`:

| Vector | Value |
|--------|-------|
| **T**(3π/4) | ⟨−√2/√13, −3/√26, −3/√26⟩ |
| **N**(3π/4) | ⟨0, −1/√2, 1/√2⟩ |

---

## Topics Covered

| Topic | Questions |
|-------|-----------|
| Parametric curves and plotting | Q1, Q2, Q3, Q10, Q11 |
| Tangent lines | Q2 |
| Surface area of revolution | Q3 |
| Polar curves and area | Q4, Q5 |
| Vectors and cross/dot products | Q6, Q9 |
| 3D surface visualization | Q7, Q8 |
| Arc length parameterization | Q10 |
| Curvature | Q11 |
| Frenet-Serret frame (T, N) | Q9, Q12 |

---

## Requirements

- **Wolfram Mathematica** (any version supporting `ContourPlot3D`, `ParametricPlot3D`, `PolarPlot`)
- No external packages required - all built-in functions

## Usage

Open `FinalFinallfinal.nb` in Mathematica and run cells sequentially. Each question begins with `Remove["``*"]` to clear prior variable definitions and prevent conflicts between sections.

---

## File

| File | Description |
|------|-------------|
| `FinalFinallfinal.nb` | Complete Mathematica notebook with all 12 questions, code, and output plots |

---

## Authors

**Christina Barefoot** & **Lillian Butts** 
Mississippi State University - MA 2733-03, Calculus III
