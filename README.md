# TUIASI_OCS_TEAM11_2025

A Python framework for optimization algorithms developed by Team 11.

---

## Table of Contents
- [Installation](#installation)
- [Usage](#usage)
  - [Running Examples](#running-examples)
  - [Developing with the Framework](#developing-with-the-framework)
- [Folder Structure](#folder-structure)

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
