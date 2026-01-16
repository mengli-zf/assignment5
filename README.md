# Assignment 5 — Iterative Methods and Eigenvalue Computations

## Overview
This assignment contains three parts:

1. **Iterative Improvement**  
   Solve a linear system using LU factorization and iterative refinement.
   Output error convergence data to `iterative_improvement.dat`.

2. **Determinant + Bisection**  
   Use determinant sign changes to locate the smallest eigenvalue of a matrix
   via the bisection method.

3. **Arnoldi Eigenvalue Approximation**  
   Use the Arnoldi method to approximate the smallest eigenvalue and compare
   with the result from Part 2.

All programs are implemented in C and compiled using macOS Accelerate
(BLAS/LAPACK).

---

## Files

- `iterative_improvement.c`
- `det_bisection.c`
- `arnoldi_eigen.c`
- `iterative_improvement`
- `det_bisection`
- `arnoldi_eigen`
- `iterative_improvement.dat`

---

## Compilation

```bash
gcc -O2 -std=c11 iterative_improvement.c -o iterative_improvement \
    -framework Accelerate -Wno-deprecated-declarations

gcc -O2 -std=c11 det_bisection.c -o det_bisection \
    -framework Accelerate -Wno-deprecated-declarations

gcc -O2 -std=c11 arnoldi_eigen.c -o arno_

