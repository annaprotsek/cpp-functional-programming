# Functional Programming in Modern C++ (C++23)

A set of small programs exploring functional style in C++23: lambdas, functors, pure functions, pipelines with `std::ranges`, and common pitfalls (dangling ranges, lambda captures, forwarding ranges).

> Study project (university course).

| File | Topic |
|---|---|
| `part1/part1_variant8.cpp` | lambdas + algorithms: odd elements |
| `part2/part2_variant8.cpp` | `Power` functor and the equivalent lambda |
| `part3/part3_variant8.cpp` | pure function: sorted copy |
| `part4/part4_variant8.cpp` | a pipeline written two ways: mean of absolute values of negatives |
| `part5/task1_*.cpp` | `remove_if` |
| `part5/task2_lambda_capture.cpp` | lambda captures |
| `part5/task3_broken.cpp`, `task3_fixed.cpp` | `ranges::dangling` — broken vs. fixed |
| `part5/task4_broken.cpp`, `task4_fixed.cpp` | passing ranges as `R&&` — broken vs. fixed |
| `part6/part6_variant8.cpp` | player statistics analysis with `std::ranges` |

## Build (Windows, x64 Developer PowerShell)

```powershell
cmake --preset default
cmake --build --preset default
.\run_all.ps1
```

The intentionally non-compiling originals are separate targets:

```powershell
cmake --build build --target task3_broken
cmake --build build --target task4_broken
```
