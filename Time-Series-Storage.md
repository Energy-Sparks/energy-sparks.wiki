There are two main ways to store time series data. There are lots of different opinions about the best organisation to use with relational databases and also whether relational databases are useful/optimal for storing this type of data.

One approach ("append") is to have a table which has one row per meter (or sensor) reading. The row will have a timestamp, the meter reading and any additional metadata.

While this is a natural approach to capturing the data and allows each reading to easily be annotated with extra data, the downside to this is that the tables can get very large, very quickly. Storage costs are higher and indexing can also be a problem.

The other approach (we'll call it "stacked") is to have one row for a day (or other time period) and then have columns that capture sensor values for readings taken intervals within that day. E.g. 48 columns, one for each 30 minute interval.

This reduces the overall size of the table and is arguably well suited for interval based readings. Particularly where you might want to quickly select and manipulate a single days worth of readings.

The downside is that if you want to capture metadata about each reading, then you need a lot more columns or additional annotation table(s). The setup can also be awkward to query, e.g. finding maximum reading regardless of interval across several days.

For Energy Sparks we are going to go with the "append" model:

* It's the simplest option and is easy to understand and implement
* Avoids premature optimisation
* Our dataset won't grow that quickly (even with 10 schools with 10 meters each, its only 2m rows per year. 
Which is not ridiculously huge)
* We can archive or summarise older data if/when necessary
* We want to capture some metadata about each reading, e.g. whether its in/out of school day, term time, etc.
* Makes it easier to do some aggregation & summarisation in SQL rather than code?

If this becomes a problem then we can re-evaluate whether a stacked approach, or a specialised time series database is better.