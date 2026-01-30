For each metric you can change the way it calculates the subtotals (and grandtotals use the same). It is a textinput field meaning you have to type "SUM" or "AVG" etc. It will default to SUM if it can't calculated the 

At the moment only these are supported:
* SUM (Default)
* AVG
* MIN
* MAX
* COUNT (but generally don't use it because it counts the 'entries' and not the raw data)
* NONE (returns '')
* *custom* see below

I've added "Metrics for custom aggregation calculations" (metricsForCalcs system variable name).

You can now build custom calculations for aggregations to do weighted metrics for example. Use M1-10 and CM1-10 to reference the metrics as they are selected in the PIVOT. **IMPORTANT NOTE The calculation won't update if you move metrics around, you'll have to change the calculation again!**

Example: Sum(CM1)/SUM(M1) this will take the total of the calculation metric in the first slot, and divide it by the total of the (normal) metric in the first slot.  My example sum(full price sales qty) / sum(total sales quantity) to give you the full priced sales %.



