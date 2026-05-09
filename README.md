# Sea Wave Modeling - Numerical Algorithms

**Authors:** Tymoteusz Herkowiak, Marcin Panasko, Katarzyna Jaczewska

---

## Project Description

A project implementing a numerical solution to the **Laplace equation** for the velocity potential of a sea wave at constant depth, based on **small-amplitude linear wave theory**.

The main objective was to numerically solve the wave problem using a **custom implementation of Gaussian elimination with partial pivoting**. The Laplace equation was discretized using the **finite difference method**, resulting in a large sparse system of linear equations.

Due to the sparse nature of the matrix, a custom data structure was designed to efficiently store and operate on non-zero elements.

### Physical Parameters
- **Water depth**: 1.0 m
- **Wave amplitude**: 0.1 m
- **Gravitational acceleration**: 9.81 m/s²

---

## Repository Contents

| File / Folder                  | Description |
|-------------------------------|-------------|
| `Skrypt1.c`                   | Main C program – builds the sparse system, solves it with custom Gaussian elimination, and exports results |
| `wyniki_symulacji.csv`        | Output with numerical and analytical solutions (x, z coordinates) |
| `Wykres.py`                   | Python script generating static comparison plots |
| `Animacja.py`                 | Python script creating wave particle animation |
| `animacja.gif`                | Generated animation of wave motion |
| `Sprawozdanie falowanie.pdf`  | Full project report (methodology, verification, performance comparison with UMFPACK) |

---

## Requirements

- C compiler (e.g. gcc) with math library
- Python 3.x
- Python packages:
  ```bash
  pip install numpy matplotlib pandas scipy
  ```

## How to Run

### 1. Numerical Simulation (C)

```bash
gcc Skrypt1.c -o simulation -lm
./simulation
```

### 2. Comparison Plots

```bash
python Wykres.py
```

### 3. Wave Animation

```bash
python Animacja.py
```

---

## Project Highlights

- Custom sparse matrix representation
- Gaussian elimination with partial pivoting
- Comparison with SuiteSparse UMFPACK library
- Analytical verification using linear wave theory
- Visualization of velocity potential and particle trajectories
