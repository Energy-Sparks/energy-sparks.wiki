The application will need to store calendar information about each school:

* School Calendar -- indicating start and end dates of term times for each year, these are typically set for the local area, but may vary by school
* School Opening Times -- daily times when the school is open and closed. These may vary daily due to, e.g. weekend or evening clubs and meetings. Opening times might also vary inside and outside term times

Collectively this allows the application to identify whether usage is within school hours.

The calendar data may be harvested from the council. The opening times may need to be defaulted to a standard schedule, but allowing for individual school schedules.

Some of this data will need to be managed and setup within the application itself.

To reduce overheads of pre-processing data, we will probably want to minimise the impact of changing calendars and schedules. One option is to assume that any change applies from that point on, rather than retrospectively updating data.