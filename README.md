# TUIASI_OCS_TEAM11_2025
A comprehensive Python framework for solving Optimization and Constraint Satisfaction problems, developed by Team 11 at the Faculty of Automatic Control and Computer Engineering (TUIASI).

## Table of Contents
- [About the Project](#about-the-project)
- [Installation](#installation)
- [Usage](#usage)
  - [Running Examples](#running-examples)
  - [Developing with the Framework](#developing-with-the-framework)
- [Folder Structure](#folder-structure)
- [Results](#results)

---

## About the Project

This project implements a versatile suite of stochastic, evolutionary, and heuristic optimization algorithms designed to find optimal or near-optimal solutions across continuous and discrete search spaces. The framework treats objective functions as "oracles" and elegantly handles variable bounds and feasibility constraints.

Inspired by laboratory studies and course concepts, the framework provides robust, structured implementations of:
- **Random Search (RS):** Includes extensive variations such as Classical, Adaptive, Self-Adaptive, and Population-based strategies designed to escape local minima using controlled step sizes.
- **Canonical Genetic Algorithms (CGA):** Features binary-encoded chromosomes, roulette-wheel selection, bit-flipping mutation, and customizable crossover operations for combinatorial problems.
- **Real-Valued Genetic Algorithms (RGA):** Optimized for continuous multi-dimensional search spaces directly using floating-point representations.
- **Differential Evolution (DE):** Advanced stochastic optimization algorithms utilizing differential mutation over population vectors.

Beyond the algorithms, the framework features a uniform testing suite capable of running against established benchmarks. It has been thoroughly evaluated on classical complex test functions—including the Ackley, Griewank, Rastrigin, Rosenbrock, and Sphere functions in various dimensions (e.g., 5D and 10D). Results are tracked into structured datasets and rendered as detailed analytical convergence plots.

---
## Installation

To set up the project, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/A2-Dobre-Roxana-Elena/Optimization-and-Constraint-Satisfaction-Framework.git
   cd Optimization-and-Constraint-Satisfaction-Framework
   ```

2. Create a virtual environment (optional but recommended):
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:

   On **Windows**:
   ```bash
   venv\Scripts\activate
   ```

   On **macOS/Linux**:
   ```bash
   source venv/bin/activate
   ```

4. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

5. Install the framework in editable mode:
   ```bash
   pip install -e .
   ```

   This ensures that changes to the framework code are reflected immediately.

---

## Usage

### Running Examples

To run the example scripts located in the `examples` folder, use the following command:
```bash
python examples/example_canonical_ga.py
```

### Developing with the Framework

You can import the framework in your scripts like this:
```python
from framework.algorithms.canonical_ga import CGA, CGAAdaptiveV2, CGAGreedy
```

---

## Folder Structure

```
TUIASI_OCS_TEAM11_2025/
├── examples/                # Example scripts sample of using library
│   └── example_canonical_ga.py
├── framework/               # Core framework code
│   ├── algorithms/          # Optimization algorithms
│   │   ├── random_search/             # Stochastic Optimization Algorithm
│   │   ├── canonical_ga/              # Classic Genetic Algorithm
│   │   ├── real_ga/                   # Real-Valued Genetic Algorithm
│   │   └── differential_evolution/    # Differential Evolution Algorithm
│   ├── benchmarks/          # Definition of benchmark functions  
│   └── utils/               # Utility functions
├── results/                 # Benchmark results
│   ├── csv/                 # CSV data
│   └── images/              # Visualizations
├── test/                    # Test integrity of framework components
├── config_test_run.py       # Change configuration of running test
├── run_benchmark.py         # Run benchmarks
├── view_results.py          # Generate visualizations
├── requirements.txt         # Project dependencies
├── setup.py                 # Package installation script
└── README.md                # This file
```

---

## Results
Benchmark results, including CSV files and visualizations, are stored in the following location:

[🔗 Results Folder](https://drive.google.com/drive/folders/1jUsQWJ9Azn6kFF2dqu41ntUk4YKcYyNc)
