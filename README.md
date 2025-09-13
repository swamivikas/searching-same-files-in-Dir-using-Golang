# Go Concurrency and Parallelism Demo

This little project is my take on exploring Go's concurrency features—goroutines, channels, and how they enable parallelism. It shows how to process tasks concurrently (like handling multiple files or computations) to speed things up, but also highlights the limits with real-world examples. I built it during a Go tutorial to see how Go makes this stuff easy and powerful.

## What It Does
The main.go program demonstrates:
- **Concurrency**: Running multiple goroutines to do work simultaneously (e.g., processing files in a directory in parallel).
- **Parallelism**: Using multiple CPU cores to execute those goroutines at the same time for real speed gains.
- A simple benchmark to show speedup vs. sequential processing.

It powerfully illustrates how Go's "share by communicating" model (via channels) avoids common pitfalls like race conditions, making concurrent code safer and more efficient.

## Why Useful?
Go's lightweight goroutines (cheaper than threads) let you handle thousands of tasks without much overhead. This project shows real gains—for example, processing 100 files might take 10s sequentially but only 3s with 4 cores in parallel.

## Amdahl's Law: The Efficiency Limit
Not everything can be parallelized forever—Amdahl's Law explains why. It says the max speedup is limited by the serial (non-parallel) parts of your code.

Formula: Speedup = 1 / ((1 - P) + (P / N))
- P = proportion of code that can be parallelized (e.g., 0.9 or 90%).
- N = number of processors/cores (e.g., 4).

Example: If 90% of your task is parallelizable on 4 cores, max speedup is ~3x (not 4x), because 10% stays serial. In this project, you'll see it in action—adding more goroutines hits a wall due to setup/overhead (the serial part). It's a reminder: profile your code to find and minimize serial sections for better efficiency.

## Setup and Run
1. **Clone/Navigate**: cd to this directory.
2. **Dependencies**: Run `go mod tidy` (if any).
3. **Run**: `go run main.go <directory-path>` (e.g., `go run main.go ../example-dir`).
   - It processes files concurrently and prints timings/ speedups.

## Lessons Learned
Go makes concurrency feel natural with goroutines and channels—no messy locks needed most times. But Amdahl's Law taught me you can't just throw more cores at everything—optimize the bottlenecks first. Fun project for seeing theory in practice!


