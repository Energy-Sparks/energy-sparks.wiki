An overview of the range of data sources used by the application.

As shown there, there is a wide range of different types of data used in the application. Some of this is provided by the schools or members of the Energy Sparks team, while other data is collected from national, local or site-specific sources.

# School Data

To setup a school on the site and to provide useful analysis of their energy data, we need a range of information, including:

|Data Type|Description|
|---------|-----------|
|Basic data|Name, identifiers, type of school (e.g. primary, secondary), key stages taught. We use URN in England and SEED in Scotland. This supports basic features of the site, like recommending activities and helps with reporting|
|Location|Address and geographic coordinates. This is used to help map schools and associate them with relevant weather data|
|Infrastructure|Number of pupils, floor area, whether it has solar panels, whether it has night storage heaters, has swimming pool or serves school dinners. This is used to drive reporting and analysis of energy usage data|
|Calendar|Dates for term times, inset days, etc. We use national, regional and per-school calendars to make this manageable. This helps with the alerting, so the application can track how and when the school is being used|
|Contacts|Names, emails, phone numbers for teachers and administrators signed up for notifications via email and/or SMS
|Group|Schools are associated with their local authority, but may also be part of a Multi-Academy Trust. This helps with managing configuration like shared calendars, meter tariffs, etc
|Meters|Identifiers of gas and electricity meters installed at the school. This allows us to process data for the school
|Tariffs|Tariffs associated with energy usage and generation, allowing us to calculate costs and energy savings. These can be tied to individual meters, so set as defaults

# Weather Data

|Data Type|Description|
|---------|-----------|
|Historical Temperature|Via DarkSky. To support analysis of historical energy usage|
|Forecast Temperature|Forecast temperature, allowing us to notify schools about turning boilers on/off based on forecast|
|Solar irradiance|Historical data, via Sheffield University (previously Weather Underground). To support analysis of solar data

In future we may also use wind speed/direction or other weather information.

We use interpolated weather data, rather than site-specific observations. The interpolated data should give us better idea of the actual conditions in the area of the schools.

We need historical data to do weather normalisation of energy readings. Your expected energy usage data will vary if its a hot or a cold day.

# Energy Usage

|Data Type|Description|
|---------|-----------|
|Gas|Gas usage data from AMR meters
|Electricity|Electricity usage data from AMR meters

Energy usage data will be obtained by taking data feeds from smart meters installed in schools. Meters can be attached to both gas and electricity supplies.

The meters generally transmit meter readings every 12 to 24 hours via GSM to a central database owned by a properties energy supplier.

Energy Sparks currently obtains data from a number of sources

* Via manual uploads - this is mostly done to help setup a school or add missing data
* Via email - this is handled by the application, extracting an attached CSV, then importing the relevant data
* Via SFTP - this is how the B&NES data is handled. The data file is collected daily.
* Via API - the Low Carbon Hub solar data is retrieved this way. The low level API code is in the Analytics Code base.

In the future this is changing so the data will be transmitted via the Data Communications Company (DCC) avoiding the need in future to replace Smart Meter’s every time an energy supplier is changed. It's unclear as yet whether the Data Communications Company will be making any of this data available to third-parties. It was also due to be delivered in 2016, so is already very late!

# Energy Generation

|Data Type|Description|
|---------|-----------|
|Solar PV|Solar energy generated from panels installed on the school.
|National Grid|National grid ½ hourly electricity CO2 intensities, live energy sources

Some schools also generate energy as well as consume it. Schools may have solar installations that offsets their electricity usage. To get a complete view of a schools energy consumption we may also need to understand how much energy they are generating. When a school is configured with Solar PV, these adjustments can be made when generating charts and data.

There is also the option to access data from the Low Carbon Trust's 'hub' - this provides accurate information about Solar PV generation, import and export values.