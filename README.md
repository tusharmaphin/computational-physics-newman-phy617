## Computational Physics Notes [Mark Newman]

# Computational Physics Notes

Structured study notes, derivations, and exercise implementations covering **Chapters 1–8 of Mark Newman's *Computational Physics*** alongside coursework notes for **PHY617 (Computational Physics)** at IIT Kanpur.

## Repository Structure

| Folder | Contents |
| :--- | :--- |
| `mark-newman/` | Chapter-by-chapter study notes, code snippets, and exercises from *Computational Physics* by Mark Newman (Chapters 1–8) |
| `phy617/` | Lecture notes, numerical method summaries, and assignment write-ups for PHY617 |

## Mark Newman Roadmap (Chapters 1–8)

| Chapter | Topic | Key Focus Areas | Status |
| :--- | :--- | :--- | :--- |
| **Ch 01** | Introduction | Role of computation in physics and workflow overview | Planned / Notes |
| **Ch 02** | Python Programming for Physicists | Loops, arrays, programming style, satellite altitude (Ex 2.2), Madelung constant (Ex 2.9), semi-empirical mass formula (Ex 2.10), primes (Ex 2.12) | Active |
| **Ch 03** | Graphics & Visualization | Plotting curves, scatter plots, density plots, and visual checks | Planned / Notes |
| **Ch 04** | Accuracy & Speed | Floating-point representation, rounding error, catastrophic cancellation, and algorithm complexity | Active |
| **Ch 05** | Integrals & Derivatives | Simpson's rule, Gauss-Legendre quadrature, Debye heat capacity (Ex 5.9), finite-difference stencils & error scaling (Ex 5.15), partial derivatives, noisy data | Active |
| **Ch 06** | Linear & Nonlinear Equations | Gaussian elimination, eigenvalue problems, and root-finding methods | Planned |
| **Ch 07** | Fourier Transforms | Discrete Fourier Transform (DFT), FFT algorithms, and spectral analysis | Planned |
| **Ch 08** | Ordinary Differential Equations | Euler, Runge-Kutta (RK4), adaptive step sizing, and coupled systems | Planned |

## PHY617 — Computational Physics

- **`phy617/lecture-notes/`** — Core derivations, stability notes, and topicwise summaries aligned with the course syllabus.
- **`phy617/assignments/`** — Problem-set notebooks and scripts organized by assignment number.

## File Naming Convention

- **Chapters:** `ch01-introduction/`, `ch02-python-basics/`, ..., `ch08-odes/`
- **Notebooks & scripts:** Lowercase with hyphens or underscores, e.g. `ex2-09_madelung_constant.py` or `ch05_quadrature_notes.ipynb`
- **Colab tip:** Keep plots rendered in cell outputs before saving to GitHub so graphs preview directly in the browser.

## Tools & Libraries

- **Python 3** — NumPy, SciPy, Matplotlib
- **Environment** — Google Colab notebooks synced with GitHub, plus standalone `.py` scripts

## Clone Locally

```bash
git clone [https://github.com/tusharmaphin/computational-physics-notes.git](https://github.com/tusharmaphin/computational-physics-notes.git)
cd computational-physics-notes
```

## Companion Repositories

- **`General-Notes-Scratchpad-Fun`** — NumPy-from-scratch ML experiments and playful side projects (e.g., Stochastic Episode Sampler).
- **`physics-lab-and-simulations`** — Experimental physics graphs, curve fits, error analysis, and standalone physics simulations.
