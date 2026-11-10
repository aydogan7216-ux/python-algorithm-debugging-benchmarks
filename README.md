# Python Algorithm Debugging & Code Verification Benchmarks

A curated collection of algorithmic problem benchmarks designed to evaluate code correctness, identify subtle logical/edge-case bugs, and document root-cause analyses.

## Repository Structure

Each module contains:
- `buggy_solution.py`: Initial implementation containing realistic logic, boundary, or performance flaws.
- `fixed_solution.py`: Refactored, optimal, and edge-case-safe implementation.
- `test_cases.py`: Unit tests (`unittest`) covering standard inputs, edge cases, and stress boundaries.
- `analysis.md`: Root-cause breakdown, time/space complexity comparison, and verification notes.

## Modules

1. **Sliding Window Maximum (`01_sliding_window_max`)** — Monotonic deque optimization & empty/boundary input handling.

## Running Tests

```bash
python -m unittest discover -s . -p "test_cases.py"