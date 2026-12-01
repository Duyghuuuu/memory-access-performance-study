# The Impact of Memory Access Patterns on Program Execution Time

## Project Overview

This repository contains the source code, raw experimental measurements, and reproducibility information for a Java-based experimental study investigating how sequential and random memory access patterns affect program execution time across different array sizes.

The study explores the relationship between memory access patterns, data size, and performance, with particular attention to memory locality and CPU cache behavior.

## Research Question

How do sequential and random memory access patterns affect program execution time for different array sizes?

## Experimental Environment

- Programming language: Java
- JDK version: 21
- Processor: 12th Gen Intel Core i3-1215U
- RAM: Approximately 8 GB
- Operating system: Windows

## Experimental Design

The experiment compares two memory access patterns:

- **Sequential access:** Array elements are accessed in their original order.
- **Random access:** Array elements are accessed using a pre-generated shuffled index order.

Five array sizes are tested:

| Array size | Data array memory |
|---|---:|
| 16,384 elements | 64 KB |
| 262,144 elements | 1 MB |
| 1,048,576 elements | 4 MB |
| 4,194,304 elements | 16 MB |
| 8,388,608 elements | 32 MB |

Each pattern is measured using five warm-up rounds and nine timed measurements per array size. The complete experiment was executed in three separate program runs.

In total, the dataset contains 270 timed measurements.

## Repository Structure

- `MemoryAccessExperiment.java` — Java source code used for the experiment.
- `experiment_results.txt` — Raw measurements from all three experimental runs.
- `README.md` — Project description and reproducibility information.

## How to Run

1. Install JDK 21 or a compatible Java version.
2. Download or clone this repository.
3. Open a terminal in the directory containing the Java source file.
4. Compile and execute:

```bash
javac MemoryAccessExperiment.java
java MemoryAccessExperiment
```

The program prints the timing measurements and statistical summaries for both access patterns.

## Measurement and Interpretation

Execution time is measured using Java's `System.nanoTime()` method. Results are reported as average nanoseconds per access.

These values represent amortized measurements from the custom benchmark. They should not be interpreted as direct measurements of individual physical memory-access latency.

## Limitations

The experiment uses a custom Java microbenchmark rather than a dedicated benchmarking framework such as JMH. Results may therefore be affected by JVM compilation, garbage collection, operating-system activity, CPU scheduling, and other background processes.

The reported array memory refers to the data array itself. Additional memory is required for the sequential and randomized index arrays.

The findings are interpreted as experimental observations on the tested system and should not be generalized to all processors or computing environments.

## Data and Code Availability

The Java source code and raw experimental measurements are publicly available in this repository to support inspection and reproducibility.

## Research Integrity

The results are reported from the collected experimental measurements. No measurements have been intentionally excluded or modified to produce a preferred outcome.

## Additional Control Experiment

An additional control experiment was conducted to examine three memory access patterns:

- **A – Direct Sequential Access:** `data[i]`
- **B – Indexed Sequential Access:** `data[sequentialOrder[i]]`
- **C – Indexed Random Access:** `data[randomOrder[i]]`

The experiment used five array sizes: 64 KB, 1 MB, 4 MB, 16 MB, and 32 MB.

For each access pattern, five warm-up rounds and nine timed measurements were performed per program execution. The experiment was conducted in three separate program executions. Random indices were generated and shuffled before timing.

### Combined Median Results

| Array Size | A: Direct | B: Indexed Sequential | C: Indexed Random | C/B Ratio |
|---|---:|---:|---:|---:|
| 64 KB | 0.127 | 0.545 | 0.668 | 1.23x |
| 1 MB | 0.108 | 0.396 | 0.789 | 1.99x |
| 4 MB | 0.477 | 1.137 | 6.453 | 5.67x |
| 16 MB | 0.303 | 0.829 | 9.543 | 11.51x |
| 32 MB | 0.288 | 0.842 | 9.942 | 12.32x |

All execution times are expressed in ns/access.

The results show that indexed random access became substantially slower than indexed sequential access as array size increased. However, the experiment did not directly measure cache misses or physical memory latency.

The comparison between direct and indexed sequential access should not be interpreted as a pure measurement of index-array overhead, because the JVM may optimize the two loop structures differently.

The raw measurements and source code are provided in this repository for reproducibility.

