You can 'text' select a custom aggregation.

At the moment only these are supported:
* SUM (Default)
* AVG
* MIN
* MAX
* COUNT (but generally don't use it because it counts the 'entries' and not the raw data

I've added "Metrics for custom aggregation calculations" (metricsForCalcs system variable name).

The idea is that you could add SUM(<metric>) / SUM(<other metric>) to do custom aggregations. THIS IS NOT IMPLEMENTED, but it is the intention.

You could also in theory, create a custom aggregated field of some of your metrics to send through the ability to do a proper count or count distinct.

So lets say your custom field is a STR_AGG(data) then the vis could in theory unnest the STR_AGG and do a count or a count distinct on it. 