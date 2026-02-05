# Pivot Table Visualization Test Grid

This document outlines the test plan for the custom pivot table visualization. The goal is to ensure all features are working correctly across different configurations.

## Looker where the tests are completed
https://lookerstudio.google.com/u/2/reporting/16b300a6-cb75-444b-9161-aac2864806ff/page/7AcFF

## Table of Contents
1.  [Core Functionality Test Matrix](#1-core-functionality-test-matrix)
2.  [Dimensionality & Metric Count Tests](#2-dimensionality--metric-count-tests)
3.  [CSS Class Styling Tests](#3-css-class-styling-tests)

---

## 1. Core Functionality Test Matrix

This matrix tests core features against the four main layout types. "TBD" (To Be Done) should be replaced with "Pass" or "Fail" during testing.

| Feature | Metric as Columns | Metrics as Rows | Metrics placed 1st as Columns | Metrics placed 1st as Rows | Notes |
| --- | --- | --- | --- | --- | --- |
| **Data Display** | | | | | |
| Root Values | Pass | Pass | Pass | Pass | Are individual data points rendered correctly? |
| Row Subtotals | TBD | TBD | TBD | TBD | Are subtotals for row dimensions calculated and displayed correctly? |
| Column Subtotals | TBD | TBD | TBD | TBD | Are subtotals for column dimensions calculated and displayed correctly? |
| Row Grand Totals | TBD | TBD | TBD | TBD | Is the grand total for rows calculated and displayed correctly? |
| Column Grand Totals | TBD | TBD | TBD | TBD | Is the grand total for columns calculated and displayed correctly? |
| Overlapping Totals | TBD | TBD | TBD | TBD | Test the intersection cell of row and column grand totals. |
| **Sorting** | | | | | |
| Sort by Metric (ASC) | TBD | TBD | TBD | TBD | |
| Sort by Metric (DESC) | TBD | TBD | TBD | TBD | |
| Sort by Row Dimension (ASC) | TBD | TBD | TBD | TBD | |
| Sort by Row Dimension (DESC) | TBD | TBD | TBD | TBD | |
| Sort by Col Dimension (ASC) | TBD | TBD | TBD | TBD | |
| Sort by Col Dimension (DESC) | TBD | TBD | TBD | TBD | |
| **Formatting** | | | | | |
| Metric Value Formatting | TBD | TBD | TBD | TBD | e.g., currency, percentage, decimals. |
| Conditional Formatting | TBD | TBD | TBD | TBD | **Future Feature**: Test rules like `> x`, `< y`, `between x and y`. |
| **Advanced** | | | | | |
| Custom Aggregation | TBD | TBD | TBD | TBD | Test custom formulas (e.g., ratio of two metrics). |

---

## 2. Dimensionality & Metric Count Tests

This section tests how the pivot table handles various numbers of dimensions and metrics. These tests should be run for all layout types.

| Rule # | Row Dims | Col Dims | Metrics | Expected Behavior | Metric as Columns | Metrics as Rows | Metrics placed 1st as Columns | Metrics placed 1st as Rows |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1-10 | Renders a single cell/row/column with the grand total for each metric. | Pass | Pass | Pass | Pass |
| 2 | 1 | 0 | 1-10 | Renders a simple table with one level of row headers. | Pass | Pass | Pass[^1] | Pass |
| 3 | 0 | 1 | 1-10 | Renders a table with one level of column headers. | Pass | Pass | Pass[^1] | Pass |
| 4 | 1 | 1 | 1-10 | Renders a standard pivot table with one row and one column dimension. | Pass | Pass | Pass[^1] | Pass |
| 5 | 2-5 | 0 | 1-10 | Renders nested row headers. Check for correct indentation. | Pass | Pass | Pass[^1] | Pass |
| 6 | 0 | 2-5 | 1-10 | Renders nested column headers. Check for correct grouping. | Pass | Pass | Pass[^1] | Pass |
| 7 | 2-5 | 1 | 1-10 | Renders nested row headers and a single column dimension. | Pass | Pass | Pass[^1] | Pass |
| 8 | 1 | 2-5 | 1-10 | Renders a single row dimension and nested column headers. | Pass | Pass | Pass[^1] | Pass |
| 9 | 2-5 | 2-5 | 1-10 | Renders a complex table with multiple nesting levels on both axes. | Pass | Pass | Pass[^1] | Pass |
| 10 | 5 | 5 | 10 | **Stress Test**: Maximum complexity. Check rendering, performance, and correctness. | Pass | Pass | Pass[^1] | Pass |

[^1]: Metric Ordering in the body (header is fine)

Test for: 1+ rows, 1+ cols, 0 metrics: Renders only dimension headers with no metric values. Should not error. Doesn't seem possible in looker to select dims without selecting a metric (it defaults to row count)

---

## 3. CSS Class Styling Tests

This section lists the CSS classes available for custom styling. Testers should attempt to apply a custom style to each class to verify it works as expected.

TODO: build better test grid
