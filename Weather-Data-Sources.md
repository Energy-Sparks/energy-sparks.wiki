Weather data is useful in order to have access to outdoor temperature readings. The temperature observations can be used to help normalise energy usage data.

The temperature is converted into "degree days" ([read more](http://www.energylens.com/articles/degree-days)) which can help identify whether the energy used at a property is inline with what you would expect for the outside temperature and the building fabric.

# Degree Days

The [Degree Days](http://www.degreedays.net/) website provides access to degree days data for specific locations. The data can be downloaded for free from the site and they provide a commercial API.

One option is to use this pre-normalised data. Alternatively we can collect our own temperature readings and then generate the degree days data ourselves.

# Met Office Hourly Site Specific Forecasts

Met Office Datapoint provides [an API that exposes hourly readings for stations around the UK](http://www.metoffice.gov.uk/datapoint/product/uk-hourly-site-specific-observations). This is available as open data.

Ideally we would like half-hourly readings, but these provide a good basis to work from.

The data doesn't have any quality control provided, so is largely raw readings from the individual stations.

Access is limited based on a fair usage policy which places a limit of 5000 request per day (max 100 per hour). As we are expecting to only fetch data on an hourly basis, our usage should fall within this limit.

However there are only around 140 stations providing data. The closest to Bath ([as shown by this map](https://ldodds.carto.com/viz/e7c1bb5e-6f99-11e6-8049-0e233c30368f/map)) is in Filton (id: 3628). This means that the data is less useful than something more local.

# Local Weather Stations

In many areas there are local weather stations which may provide more useful data. However there's a trade off as the quality may be lower, e.g. the sensors are poorly calibrated. 

There are several ways to get local weather station data for Bath. These all come from Paul Wilman's local weather station. The data can be obtained from:

* [The Met Office Weather Observations](http://wow.metoffice.gov.uk/observations/details/20160831ttedgw5x1ee6pfyyyyguicqp5r), as an exported CSV 
* [Weather Underground](https://www.wunderground.com/personal-weather-station/dashboard?ID=ISOMERSE15).

[Code has previously been written](https://github.com/warmfusion/bathhacked-weather-data) to extract this from wunderground and load to the Bath: Hacked store. There is [data from 2010-2014 in one dataset](https://data.bathhacked.org/Environment/weather/3jiu-nb4x).

There's a years worth of data [in another dataset](https://data.bathhacked.org/Environment/Historic-Weather-August-2014-Present/xdby-kbhf).

It looks like [Wunderground also has a number of other local stations](https://www.wunderground.com/cgi-bin/findweather/hdfForecast?query=51.383%2C-2.374&sp=IBATH27). So we could aggregate all of these to get an average figure, or use data from closest station to a school, etc.

This would give us a source of much more local data and allow us to collect at half-hourly boundaries to match the energy usage data.