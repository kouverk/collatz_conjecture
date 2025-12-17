# Collatz Conjecture Visualization

![Collatz 10 Million - Normalized](collatz_10million.png)
*Iteration counts for inputs 2 to 10,000,000 with x-axis normalized to [0, 1]*

![Collatz 10 Million - Labeled](collatz_10million_labeled.png)
*Same data with actual input numbers on the x-axis*

## The Collatz Conjecture

The Collatz conjecture (also known as the 3n+1 problem) is one of the most famous unsolved problems in mathematics. It's deceptively simple:

1. Start with any positive integer n
2. If n is even, divide it by 2
3. If n is odd, multiply it by 3 and add 1
4. Repeat

The conjecture states that no matter what number you start with, you will always eventually reach 1.

For example, starting with 6:
```
6 → 3 → 10 → 5 → 16 → 8 → 4 → 2 → 1
```

Despite its simplicity, no one has been able to prove this is true for all numbers. Paul Erdos famously said, "Mathematics may not be ready for such problems."

## What This Visualization Shows

These plots show the **stopping time** (number of iterations to reach 1) for every integer from 2 to 10,000,000. Each dot represents one starting number:

- **X-axis**: The starting number
- **Y-axis**: How many steps it took to reach 1

The striking diagonal bands in the visualization arise from the structure of the Collatz function. Numbers that share similar binary representations tend to follow similar trajectories, creating these beautiful patterns.

## Performance with Numba

Computing 10 million Collatz sequences in pure Python would take several minutes. This project uses **Numba** to speed things up dramatically.

Numba is a just-in-time (JIT) compiler that translates Python functions into optimized machine code at runtime. By adding the `@njit` decorator to a function, Numba compiles it to native code that runs at speeds comparable to C or Fortran.

```python
from numba import njit

@njit
def collatz_iterations(n):
    count = 0
    while n != 1:
        if n % 2 == 0:
            n = n // 2
        else:
            n = 3 * n + 1
        count += 1
    return count
```

With Numba, computing all 10 million sequences takes just a few seconds instead of minutes. The notebook gracefully falls back to pure Python if Numba isn't available.

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install numpy matplotlib tqdm numba
```

Note: Numba requires Python 3.12 or earlier (3.13 doesn't have prebuilt wheels yet). If you have trouble installing Numba, the notebook will still work without it - just slower.

## Usage

Open `collatz_visualization.ipynb` in Jupyter or VS Code and run all cells.
