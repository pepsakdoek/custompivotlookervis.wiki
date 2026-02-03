## 2. Dimensionality & Metric Count Tests

This section tests how the pivot table handles various numbers of dimensions and metrics. These tests should be run for all layout types.

| Row Dims | Col Dims | Metrics | Expected Behavior | Status |
| --- | --- | --- | --- | --- |
| 0 | 0 | 1-10 | Renders a single cell/row/column with the grand total for each metric. | TBD |
| 1 | 0 | 1-10 | Renders a simple table with one level of row headers. | TBD |
| 0 | 1 | 1-10 | Renders a table with one level of column headers. | TBD |
| 1 | 1 | 1-10 | Renders a standard pivot table with one row and one column dimension. | TBD |
| 2-5 | 0 | 1-10 | Renders nested row headers. Check for correct indentation and subtotaling. | TBD |
| 0 | 2-5 | 1-10 | Renders nested column headers. Check for correct grouping and subtotaling. | TBD |
| 2-5 | 1 | 1-10 | Renders nested row headers and a single column dimension. | TBD |
| 1 | 2-5 | 1-10 | Renders a single row dimension and nested column headers. | TBD |
| 2-5 | 2-5 | 1-10 | Renders a complex table with multiple nesting levels on both axes. | TBD |
| 5 | 5 | 10 | **Stress Test**: Maximum complexity. Check rendering, performance, and correctness. | TBD |
| 0-5 | 0-5 | 0 | Renders only dimension headers with no metric values. Should not error. | TBD |