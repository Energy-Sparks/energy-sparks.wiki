See also [[AMR CSV Parsing]].

The raw CSV data requires some processing before it can be used by the Energy Sparks application. This processing happens once a day and is triggered by a cron job and rake task. This processing includes

### Data format handling

Any dates in the raw data is converted in to a Date object using the feed's configured date format.

### Row per day/Row per half hour

Most of the files have a CSV row per day, these can be processed immediately, however, some feeds have a row per half hour. These need translating in to the correct row per day format.

### Simple validation

For example - does each day have 48 readings?

### Reporting issues

If there are issues with the data, then a record is created in the database which can then be sent to the administrators of the system, indicating there was a problem.

### Analytics validation

Once the data has passed through this initial processing, it is passed through to the analytics code which provides a more comprehensive validation, this includes filling in any missing data, or marking when there is a long gap without any data. The data which is returned from the analytics is then stored in the ```amr_validated_readings``` table, ready for use by the application.