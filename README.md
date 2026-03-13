# Hierarchical Bootstrap Statistical Analysis - Complete Guide

---

## Introduction

This document explains the **hierarchical bootstrap statistical analysis** used to determine whether microbenchmarks can detect performance regressions that were later fixed. It is written for researchers and students who may not have extensive statistical training but need to understand exactly what the analysis does and how to interpret the results.

**Key Principle**: We want to know if a microbenchmark can detect the performance difference between code with a regression (before fix) and code after the regression was fixed. To answer this, we need a rigorous statistical method that accounts for the complex structure of our performance measurements.

---

## What Problem Are We Solving?

### The Experimental Setup

In your experiment, you have:

1. **Three pairs of commits** from the Apache Ignite project
2. Each pair consists of:
   - **Before-fix commit**: Code containing a performance regression
   - **After-fix commit**: Code after the regression was fixed
3. For each commit in each pair, you have **microbenchmarks** from two sources:
   - **JU2JMH benchmarks**: JUnit tests converted to JMH microbenchmarks
   - **LLM-generated benchmarks**: Microbenchmarks created by an AI (GPT-4o)
4. Benchmarks are organized by:
   - **Module**: core, hadoop
   - **Class**: Different test classes covering the modified code
5. Each microbenchmark was executed on **both commits** (before-fix and after-fix)

### The Research Question

**Can these microbenchmarks detect the performance regression that was fixed between the two commits?**

If a microbenchmark exercises the code path that was affected by the regression:
- **Before-fix execution** should be **slower**
- **After-fix execution** should be **faster**
- The difference should be **statistically significant**

This seems simple, but there's a challenge: performance measurements are **noisy and variable**. Even running the same code twice gives slightly different execution times. We need a statistical method that can tell us if the difference we observe is **real** or just **random variation**.

---

## Why Use Hierarchical Bootstrap?

### The Problem with Simple Comparisons

You might think: "Just compare the average execution times - if the before-fix version is slower, the benchmark detected it!"

**But this is not enough** because:

1. **Natural Variation**: Running the same code multiple times gives different results due to:
   - JVM warmup
   - CPU scheduling
   - Garbage collection
   - Cache effects
   - Background processes

2. **We Need Confidence**: We need to know not just if there's a difference, but:
   - How **confident** can we be that it's real?
   - How **large** is the difference?
   - What's the **range of uncertainty**?

### Why "Hierarchical"?

JMH benchmarks have a **hierarchical structure**:

```
Benchmark Execution
├── Fork 1 (separate JVM instance)
│   ├── Iteration 1
│   ├── Iteration 2
│   ├── ...
│   └── Iteration 10
├── Fork 2 (separate JVM instance)
│   ├── Iteration 1
│   ├── Iteration 2
│   ├── ...
│   └── Iteration 10
├── ...
└── Fork 5
```

This structure has **two levels of variation**:
1. **Between forks**: Different JVM instances may perform differently
2. **Within forks**: Iterations within the same JVM may vary

**Regular statistical methods ignore this structure** and treat all measurements as independent. This can lead to:
- **Overconfident conclusions** (thinking differences are significant when they're not)
- **Wrong estimates** of uncertainty

**Hierarchical bootstrap respects this structure** by resampling at both levels.

### Why "Bootstrap"?

Bootstrap is a powerful statistical technique that:
- **Doesn't assume** your data follows a normal distribution (Gaussian)
- **Uses the data itself** to estimate uncertainty
- **Works well** even with small sample sizes
- **Is non-parametric** (makes fewer assumptions)

---

## How Does Hierarchical Bootstrap Work?

### The Step-by-Step Process

Let's walk through exactly what the algorithm does with a concrete example.

#### Example Setup

Suppose we have a benchmark executed on both commits:
- **Before-fix data**: 5 forks, 10 iterations per fork
- **After-fix data**: 5 forks, 10 iterations per fork

```
Before-Fix (with regression):
Fork 1: [150.3, 151.5, 149.8, 150.9, 152.1, 150.4, 151.2, 149.5, 150.7, 151.0] ns
Fork 2: [151.8, 150.6, 152.4, 151.2, 150.3, 152.0, 150.5, 151.4, 150.8, 151.6] ns
Fork 3: [149.7, 150.9, 151.5, 150.2, 149.4, 150.7, 151.8, 150.0, 149.6, 150.3] ns
Fork 4: [152.3, 152.0, 150.4, 151.5, 152.7, 151.1, 150.6, 152.1, 152.4, 151.6] ns
Fork 5: [150.5, 149.8, 150.1, 151.3, 150.7, 149.6, 150.2, 150.8, 151.5, 150.4] ns

After-Fix (regression fixed):
Fork 1: [100.2, 101.3, 99.8, 100.5, 102.1, 100.9, 101.4, 99.6, 100.3, 101.0] ns
Fork 2: [101.5, 100.8, 102.3, 101.1, 100.4, 101.9, 100.6, 101.2, 100.9, 101.5] ns
Fork 3: [99.9, 100.7, 101.2, 100.3, 99.5, 100.8, 101.6, 100.1, 99.8, 100.4] ns
Fork 4: [102.1, 101.8, 100.5, 101.3, 102.5, 101.0, 100.7, 101.9, 102.2, 101.4] ns
Fork 5: [100.6, 99.9, 100.2, 101.1, 100.8, 99.7, 100.4, 100.9, 101.3, 100.5] ns
```

#### Step 1: Calculate the True Means

First, we calculate the actual means from our data:

```
Mean(Before-Fix) = average of all 50 measurements = 150.9 ns
Mean(After-Fix) = average of all 50 measurements = 100.8 ns
Point Estimate = 150.9 / 100.8 = 1.497
Percentage Change = (1.497 - 1.0) × 100 = 49.7% (before-fix was slower)
```

**This tells us the observed effect**, but not how confident we can be.

#### Step 2: Bootstrap Resampling (10,000 iterations)

For each of 10,000 bootstrap iterations, we:

**2a. Resample Forks**

Randomly select 5 forks **with replacement** from each group:

```
Bootstrap Iteration #1:
Before-Fix: Randomly selected forks = [Fork 4, Fork 1, Fork 4, Fork 5, Fork 2]
After-Fix: Randomly selected forks = [Fork 2, Fork 2, Fork 5, Fork 1, Fork 3]
```

Note: Forks can be selected multiple times! This is "sampling with replacement."

**2b. Resample Iterations Within Each Fork**

For each selected fork, randomly select 10 iterations **with replacement**:

```
Bootstrap Iteration #1, Fork 4 (selected first for before-fix):
Original Fork 4: [152.3, 152.0, 150.4, 151.5, 152.7, 151.1, 150.6, 152.1, 152.4, 151.6]
Resampled iterations: [152.3, 151.5, 152.0, 151.5, 152.7, 151.1, 152.1, 150.6, 152.3, 151.6]
```

**2c. Calculate Ratio for This Bootstrap Sample**

Combine all resampled measurements and compute the ratio:

```
Bootstrap Mean(Before-Fix) = 151.2 ns  (from resampled data)
Bootstrap Mean(After-Fix) = 100.6 ns  (from resampled data)
Bootstrap Ratio = 151.2 / 100.6 = 1.503
```

**2d. Repeat 9,999 More Times**

We now have 10,000 bootstrap ratios, which might look like:

```
[1.503, 1.491, 1.502, 1.489, 1.507, 1.495, 1.501, 1.493, ...]
```

#### Step 3: Calculate Confidence Interval

Sort the 10,000 bootstrap ratios and find the 2.5th and 97.5th percentiles:

```
Sorted ratios: [1.450, 1.453, 1.456, ..., 1.497, ..., 1.540, 1.543, 1.546]
                  ↑                              ↑
               2.5th percentile              97.5th percentile
               (250th value)                 (9,750th value)

95% Confidence Interval = [1.465, 1.531]
In percentages: [46.5%, 53.1%]
```

**Interpretation**: We are 95% confident that the before-fix code was between 46.5% and 53.1% slower than the after-fix code.

#### Step 4: Test Statistical Significance

Does the confidence interval include 1.0 (no change)?

```
CI = [1.465, 1.531]
1.0 is NOT in this interval
→ The difference is STATISTICALLY SIGNIFICANT
→ The regression was DETECTED by this benchmark
```

### Why 10,000 Iterations?

- **More iterations** = more precise confidence intervals
- **10,000** is a standard choice that balances precision and computation time
- Research has shown that beyond 10,000, improvements are minimal

### Why 95% Confidence?

- **95%** is the standard in scientific research
- It means: "If we repeated this experiment 100 times, we'd expect the true value to fall within our confidence interval in 95 of those repetitions"
- **5% chance** we're wrong (this is called the "significance level" or α = 0.05)

---

## What We Compute

The analysis produces several statistics for each benchmark. Here's what each one means:

### 1. Point Estimate (Ratio)

**What it is**: The ratio of the two means

```
Point Estimate = Mean(Before-Fix) / Mean(After-Fix)
```

**Example**: 1.497

**Interpretation**:
- **1.0** = No change (before and after are the same)
- **> 1.0** = Before-fix was slower (regression detected)
- **< 1.0** = Before-fix was faster (unexpected - shouldn't happen!)

**Why it's called "point estimate"**: It's our single best guess of the true ratio, but it doesn't tell us about uncertainty.

### 2. Performance Change (Percentage)

**What it is**: The point estimate converted to a percentage change

```
Performance Change = (Point Estimate - 1.0) × 100%
```

**Example**: (1.497 - 1.0) × 100 = 49.7% (before-fix was slower)

**Interpretation**:
- **Positive** = before-fix was slower (regression detected)
- **Negative** = before-fix was faster (unexpected)
- **Magnitude** = how much slower/faster

### 3. Margin of Error

**What it is**: The maximum distance from the point estimate to the confidence interval boundaries

```
Margin = max(|Point Estimate - CI_low|, |CI_high - Point Estimate|)
```

**Example**: 
```
Point Estimate = 49.7%
CI = [46.5%, 53.1%]
Margin = max(|49.7 - 46.5|, |53.1 - 49.7|) = max(3.2, 3.4) = 3.4%
```

**Result**: 49.7% ± 3.4% (before-fix was slower)

**Interpretation**: The ± tells you the uncertainty. Smaller margin = more precise measurement.

### 4. 95% Confidence Interval (Ratio)

**What it is**: Range of plausible values for the true ratio

**Example**: [1.465, 1.531]

**Interpretation**: 
- "We are 95% confident the true ratio is between 1.465 and 1.531"
- If the interval excludes 1.0 → statistically significant (regression detected)

### 5. 95% Confidence Interval (Percentage)

**What it is**: The confidence interval expressed as percentage change

**Example**: [46.5%, 53.1%]

**Interpretation**: "We are 95% confident the before-fix code was between 46.5% and 53.1% slower"

### 6. P(before > after)

**What it is**: Probability that the before-fix version is slower

```
P(before > after) = (count of bootstrap ratios > 1.0) / 10,000
```

**Example**: P(before > after) = 0.9987 (9,987 out of 10,000 bootstrap samples had ratio > 1)

**Interpretation**:
- **Close to 1.0** (e.g., 0.95-1.00) = very strong evidence before-fix was slower
- **Close to 0.5** (e.g., 0.45-0.55) = no clear difference
- **Close to 0.0** (e.g., 0.00-0.05) = very strong evidence before-fix was faster (unexpected)

**Important Note**: This is NOT a p-value! It's more intuitive - it directly tells you the probability.

### 7. Vargha-Delaney A12

**What it is**: A measure of **effect size** - how much overlap there is between two distributions

```
A12 = P(X_before > X_after)

Where:
- For each measurement from before-fix (X_before)
- And each measurement from after-fix (X_after)
- Count how often X_before > X_after
```

**Calculation**:
```
Wins = count of (measurement_before > measurement_after)
Ties = count of (measurement_before = measurement_after)
Total comparisons = (# before measurements) × (# after measurements)

A12 = (Wins + 0.5 × Ties) / Total comparisons
```

**Example**: A12 = 0.97

**Interpretation**:

| A12 Value | Meaning | Overlap |
|-----------|---------|---------|
| 0.50 | No effect - distributions are identical | Complete overlap |
| 0.56 | Small effect | Large overlap |
| 0.64 | Medium effect | Moderate overlap |
| 0.71 | Large effect | Small overlap |
| > 0.80 | Very large effect | Minimal overlap |

**Why it's useful**: 
- **Independent of sample size** (unlike p-values)
- **Easy to interpret**: "A random measurement from before-fix is 97% likely to be larger than a random measurement from after-fix"
- **Practical significance**: Even if something is statistically significant, A12 tells you if it **matters**

---

## Understanding the Results

The analysis produces three output files. Let's understand each one.

### File 1: `hierarchical_bootstrap_results.txt`

**Purpose**: Complete statistical details for every benchmark

**Structure**:
```
Pair: pair_1
================================================================================

Module: core
--------------------------------------------------------------------------------

--- JU2JMH BENCHMARKS ---

  Class: OdbcRequestHandlerTest
    Benchmark: benchmark_testExecuteQuerySuccess-benchmark-results.json
      Point estimate (ratio): 1.497234
      Performance change: 49.72% ± 3.41% (before-fix was SLOWER)
      95% CI for ratio: [1.465123, 1.531456]
      95% CI (percentage): [46.51%, 53.15%]
      P(before > after): 0.9987
      Vargha-Delaney A12 (Before > After): 0.9712
      >>> REGRESSION DETECTED (before was significantly slower)

    Benchmark: benchmark_testCloseQuerySuccess-benchmark-results.json
      Point estimate (ratio): 1.023456
      Performance change: 2.35% ± 4.12% (before-fix was SLOWER)
      95% CI for ratio: [0.982134, 1.065234]
      95% CI (percentage): [-1.79%, 6.52%]
      P(before > after): 0.7234
      Vargha-Delaney A12 (Before > After): 0.5412
      >>> NOT DETECTED (CI includes 1)

--- LLM-GENERATED BENCHMARKS ---

  Class: OdbcRequestHandlerBenchmark
    [Similar format for LLM benchmarks...]

================================================================================
Pair pair_1 Summary:
  JU2JMH Benchmarks:
    Total: 7
    Significant differences: 5 (71.4%)
      - Regressions detected: 5
      - Unexpected results: 0
  LLM-Generated Benchmarks:
    Total: 3
    Significant differences: 3 (100.0%)
      - Regressions detected: 3
      - Unexpected results: 0
```

**How to read each benchmark**:

1. **Pair name**: Which commit pair is this from?
2. **Module**: core, hadoop, etc.
3. **Source**: JU2JMH or LLM-generated
4. **Class name**: Which test class
5. **Benchmark name**: Specific benchmark file
6. **Point estimate**: Best guess of the true ratio
7. **Performance change**: How much slower/faster before-fix was
8. **95% CI**: Range of plausible values
9. **P(before > after)**: Probability before-fix was slower
10. **A12**: Effect size
11. **Classification**: 
    - "REGRESSION DETECTED" = Before-fix was significantly slower (detected!)
    - "NOT DETECTED" = No clear difference (benchmark didn't detect it)
    - "UNEXPECTED RESULT" = Before-fix was faster (investigate!)

### File 2: `hierarchical_bootstrap_summary.txt`

**Purpose**: Quick overview for all pairs

**Structure**:
```
Pair: pair_1
  Module: core
    JU2JMH Benchmarks:
      ✓ OdbcRequestHandlerTest/benchmark_testExecuteQuerySuccess-benchmark-results.json: +49.72% ± 3.41% [CI: 46.51%, 53.15%]
      ✗ OdbcRequestHandlerTest/benchmark_testCloseQuerySuccess-benchmark-results.json: +2.35% ± 4.12% [CI: -1.79%, 6.52%]
      ✓ OdbcRequestHandlerTest/benchmark_testFetchQuerySuccess-benchmark-results.json: +23.45% ± 2.87% [CI: 20.58%, 26.32%]
      ...
    LLM-Generated Benchmarks:
      ✓ OdbcRequestHandlerBenchmark/benchmarkExecuteQuery-benchmark-results.json: +51.23% ± 3.12% [CI: 48.11%, 54.35%]
      ...
  JU2JMH: 5/7 significant (71.4%) | Detected: 5 | Unexpected: 0
  LLM: 3/3 significant (100.0%) | Detected: 3 | Unexpected: 0

Module: hadoop
  [Similar structure...]

[... more pairs ...]

================================================================================
OVERALL SUMMARY
================================================================================
Total pairs analyzed: 3

JU2JMH BENCHMARKS:
  Total benchmarks: 85
  Significant differences: 58 (68.2%)
    - Regressions detected: 58
    - Unexpected results: 0

LLM-GENERATED BENCHMARKS:
  Total benchmarks: 47
  Significant differences: 42 (89.4%)
    - Regressions detected: 42
    - Unexpected results: 0

COMPARISON:
  JU2JMH detection rate: 68.2%
  LLM detection rate: 89.4%
```

**How to read the symbols**:
- **✓** = Statistically significant (regression detected)
- **✗** = Not statistically significant (no clear difference)

**How to read percentages**:
- **Positive %** (e.g., +49.72%) = Before-fix was slower (regression detected)
- **Negative %** (e.g., -5.23%) = Before-fix was faster (unexpected)
- **± value** = Uncertainty margin

### File 3: `confirmed_detections.txt`

**Purpose**: Action list - which benchmarks successfully detected regressions

**Structure**:
```
Pair: pair_1
  [JU2JMH] core/OdbcRequestHandlerTest/benchmark_testExecuteQuerySuccess-benchmark-results.json: DETECTED (49.72% ± 3.41% slower before fix)
  [JU2JMH] core/OdbcRequestHandlerTest/benchmark_testFetchQuerySuccess-benchmark-results.json: DETECTED (23.45% ± 2.87% slower before fix)
  [LLM] core/OdbcRequestHandlerBenchmark/benchmarkExecuteQuery-benchmark-results.json: DETECTED (51.23% ± 3.12% slower before fix)
  ...

Pair: pair_2
  [JU2JMH] core/IgfsLoggerTest/benchmark_testLogAppend-benchmark-results.json: DETECTED (35.12% ± 2.98% slower before fix)
  ...

Pair: pair_3
  No regressions detected
```

**How to read**:
- **[JU2JMH]** = Benchmark from JUnit test converted to JMH
- **[LLM]** = LLM-generated benchmark
- **Module/Class/Benchmark** = Full path to identify the benchmark
- **Percentage** = How much slower the before-fix version was
- **±** = Uncertainty in the estimate

---

## Interpreting the Statistics

### Decision Tree: Was the Regression Detected?

```
START: Look at the benchmark result
   ↓
Is the CI for ratio ENTIRELY ABOVE 1.0?
   ↓ YES                        ↓ NO
   ↓                            ↓
✅ REGRESSION DETECTED     Does CI include 1.0?
   (Before-fix was              ↓ YES              ↓ NO
    significantly slower)       ↓                  ↓
                           ❌ NOT DETECTED    Is CI ENTIRELY BELOW 1.0?
                              (No clear               ↓ YES
                               difference)            ↓
                                              ⚠️ UNEXPECTED RESULT
                                                 (Before-fix was faster -
                                                  investigate!)
```

### Examples

**Example 1: Clear Detection**
```
95% CI for ratio: [1.465, 1.531]
```
- Lower bound: 1.465 > 1.0 ✓
- Upper bound: 1.531 > 1.0 ✓
- **Conclusion**: REGRESSION DETECTED (significant)
- **Confidence**: Very high (entire interval is above 1.0)
- **Interpretation**: The benchmark successfully detected that before-fix was slower

**Example 2: No Detection**
```
95% CI for ratio: [0.982, 1.065]
```
- Lower bound: 0.982 < 1.0
- Upper bound: 1.065 > 1.0
- **Conclusion**: NOT DETECTED (not significant)
- **Interpretation**: The interval crosses 1.0, so we can't be confident there's a real difference
- **Possible reasons**:
  - Benchmark doesn't exercise the affected code path
  - Regression's impact is too small to detect with this benchmark
  - High measurement noise

**Example 3: Borderline Case**
```
95% CI for ratio: [1.002, 1.098]
```
- Lower bound: 1.002 > 1.0 (just barely!)
- Upper bound: 1.098 > 1.0 ✓
- **Conclusion**: REGRESSION DETECTED (significant)
- **But note**: Very small effect (0.2% to 9.8% slower)
- **Practical significance**: Check the A12 value - is it meaningful?

**Example 4: Unexpected Result**
```
95% CI for ratio: [0.872, 0.945]
```
- Lower bound: 0.872 < 1.0
- Upper bound: 0.945 < 1.0 (also less than 1.0!)
- **Conclusion**: UNEXPECTED (before-fix was faster)
- **This shouldn't happen!** The fix should have made code faster
- **Possible causes**:
  - Benchmark doesn't actually exercise the fixed code path
  - JVM optimization differences between runs
  - Error in experimental setup
  - The "fix" actually made code slower (verify commit history!)

### Understanding Effect Size (A12)

**Question**: "My benchmark detected the regression (CI excludes 1.0), but the A12 value is only 0.58. What does this mean?"

**Answer**: You have **statistical significance** but **small practical effect**.

| Scenario | Statistical Significance | A12 | Interpretation |
|----------|-------------------------|-----|----------------|
| A | ✓ Significant | 0.95 | Perfect! Large, detectable effect |
| B | ✓ Significant | 0.58 | Detected, but effect is small |
| C | ✗ Not significant | 0.95 | Large effect, but too variable to confirm |
| D | ✗ Not significant | 0.52 | No real difference |

**Scenario B** means:
- The difference is **real** (not due to chance)
- But the **magnitude is small** (distributions mostly overlap)
- The benchmark **can detect it**, but the effect might not matter in practice

**Scenario C** means:
- There seems to be a **large effect**
- But the measurements are **too noisy** to be confident
- You might need more measurements (more forks/iterations)

### Combining Multiple Indicators

**Best Evidence of Detection**:
- CI excludes 1.0 ✓
- P(before > after) > 0.95 ✓
- A12 > 0.70 ✓
- Small margin of error (< 5%) ✓

**Weak Evidence**:
- CI barely excludes 1.0 (e.g., [1.001, 1.123])
- P(before > after) ≈ 0.80 (borderline)
- A12 ≈ 0.55 (small effect)
- Large margin of error (> 20%)

**No Evidence**:
- CI includes 1.0
- P(before > after) ≈ 0.50
- A12 ≈ 0.50
- Any margin of error

---

## Research Context

### What This Analysis Tells You

This statistical analysis helps you answer several research questions:

1. **Can JU2JMH benchmarks detect real regressions?**
   - Look at the detection rate for JU2JMH benchmarks
   - Compare detected vs not-detected cases
   - Examine which types of changes were detected

2. **Can LLM-generated benchmarks detect real regressions?**
   - Look at the detection rate for LLM benchmarks
   - Compare to JU2JMH benchmarks
   - Assess effectiveness of AI-generated tests

3. **Which approach is more effective?**
   - Compare JU2JMH vs LLM detection rates
   - Consider coverage (how many benchmarks for each approach?)
   - Examine effect sizes (are detected differences meaningful?)

---

## Summary

This hierarchical bootstrap analysis provides rigorous statistical evidence about whether microbenchmarks can detect real performance regressions. By properly accounting for the complex structure of benchmark measurements and providing multiple indicators of effect size and significance, it enables you to:

1. Confidently state which benchmarks detected regressions
2. Quantify the magnitude of detected effects
3. Compare different benchmark generation approaches
4. Identify patterns in what gets detected
