# SVD Calculator

A single-file, client-side web application that computes the **Singular Value Decomposition (SVD)** of any real matrix up to 6×6. It calculates the **U**, **Σ**, and **Vᵀ** matrices, along with singular values, rank, and condition number—all running entirely in the browser with zero server calls.

![Dark-themed SVD calculator UI](https://img.shields.io/badge/UI-Dark_Mode-1a1a2e?style=flat-square) ![No dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen?style=flat-square) ![Single file](https://img.shields.io/badge/delivery-single__HTML-blue?style=flat-square)

---

## Features

- **Rectangular Matrices** — Supports any combination of rows and columns up to 6×6 (e.g., 2×3, 4×3, 5×2).
- **Full Decomposition** — Computes the complete **U** (m×m), **Σ** (m×n), and **Vᵀ** (n×n) matrices.
- **Singular Values Visualization** — Displays a bar chart showing the relative magnitudes of each singular value.
- **Summary Statistics** — Shows matrix rank, condition number, Frobenius norm, and count of non-zero singular values.
- **Reconstruction Verification** — Validates the result by computing ‖A − UΣVᵀ‖.
- **Orthogonality Check** — Verifies that UᵀU ≈ I and VᵀV ≈ I.
- **Preset Examples** — Cycle through 6 curated matrices (rectangular, diagonal, rank-deficient, sparse, symmetric).
- **Random Generator** — Instantly fill the matrix with random values.
- **Keyboard Friendly** — Tab navigation between cells, `Enter` to move to the next cell, `Ctrl+Enter` to decompose.
- **Responsive Design** — Works on desktop and mobile screens.
- **Zero Dependencies** — Everything is self-contained in a single `.html` file.

---

## How to Use

1. **Open the file** — Save the HTML file and open it in any modern web browser (Chrome, Firefox, Safari, Edge).
2. **Set dimensions** — Click the **Rows (m)** and **Columns (n)** buttons to set the matrix size.
3. **Enter your matrix** — Click on each cell and type a number. You can also:
   - Click **Random** to generate a random matrix.
   - Click **Example** to load a pre-built matrix.
   - Click **Clear** to reset all cells.
4. **Decompose** — Press the **Decompose** button (or `Ctrl+Enter`).
5. **View results** — Scroll down to see:
   - Summary panel (rank, condition number, Frobenius norm, non-zero σ count).
   - A bar chart of singular values.
   - The full **U**, **Σ**, and **Vᵀ** matrices.
   - Reconstruction error verification.
   - Orthogonality checks for U and V.

---

## Algorithms Used

All linear algebra is implemented from scratch in vanilla JavaScript using 64-bit floating-point arithmetic.

### 1. Transposition for Rectangular Support
If the input matrix has fewer rows than columns (m < n), the matrix is internally transposed so the algorithm always operates on an m ≥ n matrix. The final U, Σ, and Vᵀ are swapped/transposed back to match the original dimensions.

### 2. Eigenvalue Computation via QR Algorithm
The core math leverages the relationship: **the eigenvalues of AᵀA are σ² (the squared singular values)**. 
- AᵀA is computed (always symmetric positive semi-definite).
- **Hessenberg Reduction** — AᵀA is reduced to upper Hessenberg form via Householder reflections.
- **QR Iteration with Wilkinson Shifts** — The eigenvalues are iteratively extracted, detecting converged 1×1 blocks (real eigenvalues) and 2×2 blocks (complex pairs, which are forced to zero for this symmetric matrix).

### 3. Right Singular Vectors (V)
The eigenvectors of AᵀA form the columns of V. These are extracted via Gaussian elimination with partial pivoting on (AᵀA − λI). Because repeated eigenvalues can produce non-orthogonal eigenvectors, a **Gram-Schmidt orthogonalization** pass ensures V is strictly orthogonal.

### 4. Left Singular Vectors (U)
- For each non-zero singular value σᵢ, the left singular vector is computed as **uᵢ = (1/σᵢ) A vᵢ**.
- If m > rank, the remaining columns are filled using the **null space of Aᵀ**, orthogonalized against existing U columns.
- A fallback uses standard basis vectors if additional columns are still needed.

### 5. Verification
- **Reconstruction**: Computes ‖A − UΣVᵀ‖∞ (max element-wise error).
- **Orthogonality**: Checks ‖UᵀU − I‖∞ and ‖VᵀV − I‖∞.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Structure | HTML5 |
| Styling | CSS3 + Tailwind CSS (CDN) |
| Logic | Vanilla JavaScript (ES6) |
| Fonts | Google Fonts (Space Grotesk, JetBrains Mono) |
| Icons | Font Awesome 6 (CDN) |

---

## Limitations

- **Maximum size is 6×6** — The UI and iteration limits are tuned for matrices of this scale.
- **Numerical precision** — Uses standard 64-bit floats. Ill-conditioned matrices or near-zero singular values may show reduced precision.
- **Real inputs only** — The input matrix must have real entries. Complex input matrices are not supported.
- **Defective matrices** — Matrices with repeated singular values rely on Gram-Schmidt to enforce orthogonality, which may lose precision for extremely ill-conditioned cases.

---

## Project Structure

Since everything is in a single file, there's no build step or folder structure:
 
```bash
svd-calculator/
└── index.html 
```
---