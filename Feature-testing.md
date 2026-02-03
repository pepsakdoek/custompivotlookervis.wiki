# Pivot Table Visualization Test Grid

This document outlines the test plan for the custom pivot table visualization. The goal is to ensure all features are working correctly across different configurations.

## Table of Contents
1.  [Core Functionality Test Matrix](#1-core-functionality-test-matrix)
2.  [Dimensionality & Metric Count Tests](#2-dimensionality--metric-count-tests)
3.  [CSS Class Styling Tests](#3-css-class-styling-tests)

---

## 1. Core Functionality Test Matrix

This matrix tests core features against the four main layout types. "TBD" (To Be Done) should be replaced with "Pass" or "Fail" during testing.

| Feature | `layoutMetricFirstRow` | `layoutMetricRow` | `layoutMetricFirstColumn` | `layoutMetricColumn` | Notes |
| --- | --- | --- | --- | --- | --- |
| **Data Display** | | | | | |
| Root Values | TBD | TBD | TBD | TBD | Are individual data points rendered correctly? |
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

| Row Dims | Col Dims | Metrics | Expected Behavior |  `layoutMetricFirstRow` | `layoutMetricRow` | `layoutMetricFirstColumn` | `layoutMetricColumn` | 
| --- | --- | --- | --- | --- | --- | --- | --- | --- | 
| 0 | 0 | 1-10 | Renders a single cell/row/column with the grand total for each metric. | TBD | TBD | TBD | TBD | 
| 1 | 0 | 1-10 | Renders a simple table with one level of row headers. | TBD | TBD | TBD | TBD | 
| 0 | 1 | 1-10 | Renders a table with one level of column headers. | TBD | TBD | TBD | TBD | 
| 1 | 1 | 1-10 | Renders a standard pivot table with one row and one column dimension. | TBD | TBD | TBD | TBD | 
| 2-5 | 0 | 1-10 | Renders nested row headers. Check for correct indentation and subtotaling. | TBD | TBD | TBD | TBD | 
| 0 | 2-5 | 1-10 | Renders nested column headers. Check for correct grouping and subtotaling. | TBD | TBD | TBD | TBD | 
| 2-5 | 1 | 1-10 | Renders nested row headers and a single column dimension. | TBD | TBD | TBD | TBD | 
| 1 | 2-5 | 1-10 | Renders a single row dimension and nested column headers. | TBD | TBD | TBD | TBD | 
| 2-5 | 2-5 | 1-10 | Renders a complex table with multiple nesting levels on both axes. | TBD | TBD | TBD | TBD | 
| 5 | 5 | 10 | **Stress Test**: Maximum complexity. Check rendering, performance, and correctness. | TBD | TBD | TBD | TBD | 
| 0-5 | 0-5 | 0 | Renders only dimension headers with no metric values. Should not error. | TBD | TBD | TBD | TBD | 

---

## 3. CSS Class Styling Tests

This section lists the CSS classes available for custom styling. Testers should attempt to apply a custom style to each class to verify it works as expected.

| CSS Class Name | Description | Test Case | Status |
| --- | --- | --- | --- |
| `.pivot-table` | The main container for the entire pivot table. | Apply a border to the whole table. | TBD |
| `.pivot-header` | All header cells (both row and column dimensions). | Change background color and font weight of all headers. | TBD |
| `.pivot-row-header` | Header cells for row dimensions. | Apply a specific text color to row headers. | TBD |
| `.pivot-col-header` | Header cells for column dimensions. | Apply a specific background color to column headers. | TBD |
| `.pivot-metric-header` | Header cells for metric names. | Style metric headers with a different font style. | TBD |
| `.pivot-cell` | All data cells containing metric values. | Change text alignment and color of data cells. | TBD |
| `.pivot-subtotal` | All cells, rows, and columns related to subtotals. | Make subtotals bold with a different background color. | TBD |
| `.pivot-grand-total` | All cells, rows, and columns related to grand totals. | Give grand totals a distinct, prominent style (e.g., top border). | TBD |
| `.pivot-dim-level-{n}` | Header cells at a specific nesting level (e.g., `.pivot-dim-level-1`). | Indent or style nested dimension headers differently based on level. | TBD |
| `.pivot-cond-format-{name}` | **Future Feature**: Cells matching a conditional format rule. | Apply a background color to cells matching a defined rule. | TBD |
