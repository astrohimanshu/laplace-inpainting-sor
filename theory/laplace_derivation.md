# Mathematical Derivation: Laplace-Based Image Inpainting

This document presents the mathematical foundation behind the Laplace-based image inpainting method implemented in this repository.

The goal is to reconstruct missing pixels by solving a discretized partial differential equation using iterative numerical methods.

---

## 1. Continuous Model

We assume that inside the damaged region the image intensity function \( u(x,y) \) satisfies the Laplace equation:

```
∇²u(x,y) = 0
```

In two spatial dimensions:

```
∂²u/∂x² + ∂²u/∂y² = 0
```

This equation enforces zero curvature and produces a harmonic extension of surrounding pixel values.

Known pixels act as **Dirichlet boundary conditions**.

---

## 2. Spatial Discretization

The image domain is discretized on a uniform Cartesian grid:

```
x_i = i h
y_j = j h
```

Let:

```
u_{i,j} ≈ u(x_i, y_j)
```

denote the discrete pixel intensity at grid point (i, j).

---

## 3. Finite Difference Approximation

Using second-order central differences:

```
∂²u/∂x² ≈ (u_{i+1,j} - 2u_{i,j} + u_{i-1,j}) / h²
```

```
∂²u/∂y² ≈ (u_{i,j+1} - 2u_{i,j} + u_{i,j-1}) / h²
```

Substituting into the Laplace equation:

```
(u_{i+1,j} - 2u_{i,j} + u_{i-1,j}) / h²
+
(u_{i,j+1} - 2u_{i,j} + u_{i,j-1}) / h²
= 0
```

Multiplying by \( h² \):

```
u_{i+1,j}
+
u_{i-1,j}
+
u_{i,j+1}
+
u_{i,j-1}
-
4u_{i,j}
=
0
```

---

## 4. Five-Point Stencil

Rearranging:

```
u_{i,j}
=
(1/4)
(
    u_{i+1,j}
  + u_{i-1,j}
  + u_{i,j+1}
  + u_{i,j-1}
)
```

This is known as the **five-point finite difference stencil** for the 2D Laplace equation.

Each unknown pixel equals the average of its four nearest neighbors.

---

## 5. Linear System Formulation

Collecting all unknown damaged pixels into a vector \( u \), we obtain:

```
A u = b
```

Where:

- A is sparse
- A is symmetric
- A is strictly diagonally dominant
- A is positive definite

These properties guarantee convergence of standard iterative solvers.

---

## 6. Gauss–Seidel Iteration

The Gauss–Seidel update for each pixel:

```
u_{i,j}^{(k+1)} =
(1/4)(
    u_{i+1,j}^{(updated)}
  + u_{i-1,j}^{(updated)}
  + u_{i,j+1}^{(old)}
  + u_{i,j-1}^{(old)}
)
```

The method converges because the system matrix is diagonally dominant.

---

## 7. Successive Over-Relaxation (SOR)

To accelerate convergence, we introduce a relaxation parameter \( ω \), with:

```
1 < ω < 2
```

The SOR update rule:

```
u_{i,j}^{(k+1)} =
(1 - ω) u_{i,j}^{(k)}
+
(ω / 4)(
    u_{i+1,j}
  + u_{i-1,j}
  + u_{i,j+1}
  + u_{i,j-1}
)
```

The parameter \( ω \) modifies the spectral radius of the iteration matrix and can significantly reduce iteration count.

---

## 8. Convergence Criterion

The iteration is terminated when:

```
max_{i,j} |u_{i,j}^{(k+1)} - u_{i,j}^{(k)}| < ε
```

Where \( ε \) is a prescribed tolerance.

For diagonally dominant systems arising from elliptic PDE discretizations, SOR converges for:

```
0 < ω < 2
```

Optimal \( ω \) depends on grid size and system spectrum.

---

## 9. Interpretation in Image Reconstruction

This method produces:

- Smooth harmonic interpolation
- No artificial oscillations
- Stable convergence
- Edge smoothing due to Laplacian regularization

Limitations:

- Does not recover texture
- Does not reconstruct sharp edges
- Assumes smooth continuation of intensity

---

## 10. Summary

This approach demonstrates:

- PDE-based modeling
- Finite difference discretization
- Sparse linear system formulation
- Iterative solver design
- Convergence acceleration using SOR

The implementation provides a mathematically grounded foundation for understanding numerical methods applied to image processing.