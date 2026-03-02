# Laplace Image Inpainting using Successive Over-Relaxation (SOR)

This project implements image inpainting by solving the **discrete Laplace equation** using finite differences and the **Successive Over-Relaxation (SOR)** method.

Rather than relying on high-level image processing libraries, the reconstruction is performed by directly discretizing a partial differential equation (PDE) and solving the resulting sparse linear system iteratively.

The objective is to demonstrate numerical solver implementation, convergence analysis, and mathematically grounded image reconstruction.

---

## Problem Formulation

Given an image with missing pixels, we assume that inside the damaged region the image satisfies the Laplace equation:

```
∇²u(x, y) = 0
```

In two dimensions:

```
∂²u/∂x² + ∂²u/∂y² = 0
```

Known pixels act as Dirichlet boundary conditions, and the solution inside the missing region is obtained as a harmonic extension of surrounding intensities.

---

## Finite Difference Discretization

Using second-order central differences:

```
∂²u/∂x² ≈ (u_{i+1,j} - 2u_{i,j} + u_{i-1,j}) / h²
∂²u/∂y² ≈ (u_{i,j+1} - 2u_{i,j} + u_{i,j-1}) / h²
```

Substituting into the Laplace equation gives:

```
u_{i+1,j} + u_{i-1,j} + u_{i,j+1} + u_{i,j-1} - 4u_{i,j} = 0
```

Rearranging:

```
u_{i,j} =
(1/4) (
    u_{i+1,j}
  + u_{i-1,j}
  + u_{i,j+1}
  + u_{i,j-1}
)
```

This produces a sparse linear system:

```
A u = b
```

---

## Iterative Solver

The linear system is solved using:

- Gauss–Seidel iteration  
- Successive Over-Relaxation (SOR)

The SOR update rule is:

```
u_{i,j}^{(k+1)} =
(1 - ω) u_{i,j}^{(k)}
+ (ω / 4) (
    u_{i+1,j}
  + u_{i-1,j}
  + u_{i,j+1}
  + u_{i,j-1}
)
```

where:

- 1 < ω < 2  
- ω accelerates convergence  
- Convergence depends on the spectral radius of the iteration matrix  

The iteration terminates when:

```
max_{i,j} |u_{i,j}^{(k+1)} - u_{i,j}^{(k)}| < ε
```

---

## Results

The notebook demonstrates:

- Original image  
- Artificial diagonal scratch damage  
- Binary mask visualization  
- Inpainted reconstruction using SOR  
- Convergence curve (log-scale residual decay)  

### Observations

- The solution produces smooth harmonic interpolation.  
- SOR converges significantly faster than Gauss–Seidel.  
- Reconstruction preserves global structure.  
- High-frequency textures are smoothed due to Laplacian regularization.  
- Convergence behavior matches theoretical expectations for diagonally dominant systems.  

---

## Why This Project Matters

This implementation demonstrates:

- PDE-based modeling  
- Finite difference discretization  
- Sparse linear system solving  
- Iterative numerical methods  
- Convergence analysis  
- Relaxation parameter tuning  

Instead of calling a black-box inpainting function, the solver is built from first principles to understand the mathematical and computational foundations.

---

## Project Structure

```
laplace-inpainting-sor/
├── notebooks/
│   └── image_inpainting_sor.ipynb
├── theory/
│   └── laplace_derivation.md
├── data/
│   └── lighthouse_matrix.txt
├── results/
├── pyproject.toml
├── uv.lock
├── requirements.txt
└── README.md
```

---

## Installation

Using uv:

```
uv sync
```

Using pip:

```
pip install -r requirements.txt
```

---

## Dependencies

- numpy  
- matplotlib  

---

## Future Extensions

- Poisson inpainting  
- Anisotropic diffusion  
- Conjugate Gradient solver  
- Adaptive relaxation parameter selection  
- Color image support  

---

## Author

**Himanshu**
Computational Data Science  

Focused on numerical methods, optimization, and mathematically grounded computational systems.

GitHub: https://github.com/astrohimanshu      
LinkedIn: https://linkedin.com/in/astrohimanshu