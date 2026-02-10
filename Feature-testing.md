# Pivot Table Visualization Test Grid

This document outlines the test plan for the custom pivot table visualization. The goal is to ensure all features are working correctly across different configurations.

## Looker where the tests are completed
https://lookerstudio.google.com/u/2/reporting/16b300a6-cb75-444b-9161-aac2864806ff/page/7AcFF

## Table of Contents
1.  [Tests Summary](#1-tests-summary)
2.  [Basic Display Tests](#2-basic-display-tests)
3.  [Subtotal and Grand Total Testing](#3-subtotal-and-grand-total-testing)

---

## 1. Tests Summary 

This matrix tests core features against the four main layout types. "TBD" (To Be Done) should be replaced with "Pass" or "Fail" during testing.

| Feature | Metric as Columns | Metrics as Rows | Metrics placed 1st as Columns | Metrics placed 1st as Rows | Notes |
| --- | --- | --- | --- | --- | --- |
| **Data Display** | | | | | |
| Basic Display Tests | Pass | Pass | Pass | Pass | Are individual data points rendered correctly? |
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

## 2. Basic display tests

This section tests how the pivot table handles various numbers of dimensions and metrics. These tests should be run for all layout types.

| Rule # | Row Dims | Col Dims | Metrics | Expected Behavior | Metric as Columns | Metrics as Rows | Metrics placed 1st as Columns | Metrics placed 1st as Rows |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 0 | 0 | 1-10 | Renders a single cell/row/column with the grand total for each metric. | Pass | Pass | Pass | Pass |
| 2 | 1 | 0 | 1-10 | Renders a simple table with one level of row headers. | Pass | Pass | Pass* | Pass |
| 3 | 0 | 1 | 1-10 | Renders a table with one level of column headers. | Pass | Pass | Pass* | Pass |
| 4 | 1 | 1 | 1-10 | Renders a standard pivot table with one row and one column dimension. | Pass | Pass | Pass* | Pass |
| 5 | 2-5 | 0 | 1-10 | Renders nested row headers. Check for correct indentation. | Pass | Pass | Pass* | Pass |
| 6 | 0 | 2-5 | 1-10 | Renders nested column headers. Check for correct grouping. | Pass | Pass | Pass* | Pass |
| 7 | 2-5 | 1 | 1-10 | Renders nested row headers and a single column dimension. | Pass | Pass | Pass* | Pass |
| 8 | 1 | 2-5 | 1-10 | Renders a single row dimension and nested column headers. | Pass | Pass | Pass* | Pass |
| 9 | 2-5 | 2-5 | 1-10 | Renders a complex table with multiple nesting levels on both axes. | Pass | Pass | Pass* | Pass |
| 10 | 5 | 5 | 10 | **Stress Test**: Maximum complexity. Check rendering, performance, and correctness. | Pass | Pass | Pass* | Pass |

*: The bug of the metric sequences are back. 


Test for: 1+ rows, 1+ cols, 0 metrics: Could not test for 0 metrics.  Doesn't seem possible in looker to select dims without selecting a metric (it defaults to row count)

## 3. Subtotal and Grand total testing

This section explains the tests

| Test ID | Row Dims | Col Dims | Metrics | Row Subtotals | Col Subtotals | Row Grand Total | Col Grand Total | Expected Behavior & Notes |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---|
| **S1** | 1 | 1 | 1 | On | On | On | On | **Baseline:** All totals should be on and correct for a simple pivot. |
| **S2** | 3 | 0 | 2 | On (L1, L2) | N/A | On | On | Test nested row subtotals. Subtotal for L1 should include its L2 children. |
| **S3** | 0 | 3 | 2 | N/A | On (L1, L2) | On | On | Test nested column subtotals. |
| **S4** | 2 | 2 | 1 | On (L1) | On (L1) | On | On | Test subtotals on both axes with nesting. |
| **S5** | 1 | 1 | 1 | Off | Off | On | On | Grand totals should work independently of subtotals. |
| **S6** | 2 | 0 | 1 | On (L1) | N/A | Off | On | Row subtotals should appear even if row grand total is off. |
| **S7** | 0 | 2 | 1 | N/A | On (L1) | On | Off | Column subtotals should appear even if column grand total is off. |
| **S8** | 1 | 1 | 5 | On | On | On | On | Totals should be correct for all 5 metrics. |
| **S9** | 5 | 5 | 1 | On (L1-L4) | On (L1-L4) | On | On | **Stress Test:** Check correctness and performance with max nesting. |
| **S10** | 1 | 0 | 1 | On | N/A | On | On | Subtotals should not appear if there's only one level of dimension. |
| **S11** | 2 | 1 | 1 | On (L2) | On | On | On | Test subtotaling only on the inner-most row dimension. |
| **S12** | 1 | 2 | 1 | On | On (L2) | On | On | Test subtotaling only on the inner-most column dimension. |


**Note:**
*   `L1`, `L2`, etc., refer to the dimension level at which subtotals are enabled.
*   These tests should be repeated for all four `metricLayout` types.

### Subtotal Test Results

Use this table to track the pass/fail status of each subtotal test case against the four metric layouts.

| Test ID | Metric as Columns | Metrics as Rows | Metrics placed 1st as Columns | Metrics placed 1st as Rows |
|:---:|:---:|:---:|:---:|:---:|
| **S1** | Fail<sup><a href="#note-1">1</a></sup>| | | |
| **S2** | Pass | | | |
| **S3** | Fail<sup><a href="#note-2">2</a></sup> | | | |
| **S4** | Pass<sup><a href="#note-3">3</a></sup> | | | |
| **S5** | Pass | | | |
| **S6** | Pass<sup><a href="#note-4">4</a></sup> | | | |
| **S7** | Fail<sup><a href="#note-5">5</a></sup> | | | |
| **S8** | Fail<sup><a href="#note-6">6</a></sup> | | | |
| **S9** | Pass<sup><a href="#note-7">7</a></sup>  | | | |
| **S10** | Fail<sup><a href="#note-1">1</a></sup> | | | |
| **S11** | Fail<sup><a href="#note-8">8</a></sup> | | | |
| **S12** | Fail<sup><a href="#note-1">1</a></sup> | | | |


<a id="note-1"></a>
**1**: Headers are correct, it reduces all the values to 0 (grand totals included), doesn't show any subtotals (this is correct because we have grand totals enabled), unticking subtotals for rowDim1 seems to fix **everything** in the data.

<a id="note-2"></a>
**2**: After the test gave some issues of a ghost rowdim (will need to be examined how that happened). It's mostly working, but once we have to add the GRAND TOTAL cell, because there is no 'Top left cell' the grand total label cell inserts itself into the row, so offsets all the values. Further more, because there is no row DIM, the row's subtotals aren't showing. Values looks right

<a id="note-3"></a>
**3**: Ideally subtotal metric headers should have their own CSS element (if they have it's not applied), same for the grand total metric headers

<a id="note-4"></a>
**4**: Works, but when level 2 subtotals is on all the data goes to 0. I guess similar to S1.

<a id="note-5"></a>
**5**: Displays header, but subtotals per column is -. Grand Totals are blank

<a id="note-6"></a>
**6**: Displays header, but everything is blank. Switching off subtotal rowDim1 fixes everything. Similar to S1.

<a id="note-7"></a>
**7**: Some CSS issues with the 'floating headers' (known issue)

<a id="note-8"></a>
**8**: Very similar behaviour as S1, but now on rowdim2. Not quite sure what this test is supposed to test, but it's failing.




---

## 4. CSS Class Styling Tests
*(This section is to be developed)*

