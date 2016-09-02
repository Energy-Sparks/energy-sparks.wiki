Energy usage data will be obtained by taking data feeds from smart meters installed in schools. Meters can be attached to both gas and electricity supplies.

The meters generally transmit meter readings every 12 to 24 hours via GSM to a central database owned by a properties energy supplier. 

In 2016 this is changing so the data will be transmitted via the Data Communications Company avoiding the need in future to replace Smart Meter’s every time an energy supplier is changed. It's unclear as yet whether the Data Communications Company will be making any of this data available to third-parties.

Initially, Energy Sparks will be sourcing data from a downstream provider called Systems Link. Currently 80 schools in Bath with about 240 meters supply data to this system.

While B&NES have access to smart meter data for many of the local schools, the schools will need to give permission for their data to be shared. Agreeing to publication of their energy data as open data will be a pre-requisite for using the platform.

The data collection process will be:

* Smart Meter data is regularly collected by energy supplier
* Systems Link platform regularly fetches latest data for individual schools to build a local database
* Data is regularly exported from Systems Link to the Bath: Hacked datastore, making it available as open data and accessible via an API
* Data will be ingested by Energy Sparks where it may be normalised, cleaned and processed

In general the lag between usage being recorded and it being available as open data will be between 24-48 hours.

The data will be published under the Open Government Licence and will appear in the following two datasets, alongside existing data for council buildings:

* [Gas Usage](https://data.bathhacked.org/Environment/BANES-Energy-Usage-Gas/rd4k-3gss)
* [Electricity Usage](https://data.bathhacked.org/Government-and-Society/BANES-Energy-Data-Electricity/fqa5-b8ri)

[Historical sample data for several anonymised schools](https://data.bathhacked.org/Environment/Sample-School-Energy-Data-Stacked-/x3zb-b9py) is available for development and testing.

Schools may have several meters installed, e.g. within separate buildings. The platform will need to fetch and store readings from individual meters and then aggregate usage across the whole site.

This means there will be some setup and maintenance required to configure and manage meters at each site.

## Future Extensions

The web platform could be extended in future to source data elsewhere from for example the Data Communications Company. Systems Link is also in use by other local authorities (its one of the 2 main platforms) so integration with that provides a way to roll out the software to other locations in future.
