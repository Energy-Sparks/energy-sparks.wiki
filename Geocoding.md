Geocoding is used to find the latitude and longitude of schools based on their postcodes, and to find the distances between points (e.g. schools and weather areas).

The Geocoder gem (https://github.com/alexreisner/geocoder) provides one implementation of these features.

There's a helpful rake task to geocode all the instances of a given class:

```
rake geocode:all CLASS=School SLEEP=0.25 BATCH=100 
```

Once a class has been geocoded, you can do search queries on that class like:

```
School.near([51.408892,-2.319103], 100) # find schools within 100 miles of a point
School.near('NG2 6DX')                  # find schools near that postcode
```

or search queries on a specific instance, like:

```
my_school.distance_from([40.714,-100.234]) # how far is this school from a point
my_school.nearbys(30)                      # find other geocoded objects within 30 miles
my_school.bearing_to('BA1 7EP')            # compass direction to another point
```

The underlying service for looking up postcodes can be configured. Each service returns a different set of data.

Here's the data for a postcode lookup using the default [Nominatim](https://wiki.openstreetmap.org/wiki/Nominatim) API:

```
irb(main):001:0> pp Geocoder.search('SA71 4DP')
[#<Geocoder::Result::Nominatim:0x00007f93f7381340
  @cache_hit=nil,
  @data=
   {"place_id"=>258690024,
    "licence"=>
     "Data © OpenStreetMap contributors, ODbL 1.0. https://osm.org/copyright",
    "boundingbox"=>
     ["51.512599300337",
      "51.832599300337",
      "-5.0704388736196",
      "-4.7504388736196"],
    "lat"=>"51.672599300337396",
    "lon"=>"-4.9104388736195705",
    "display_name"=>"Pembroke, Pembrokeshire, Wales, SA71 4DP, United Kingdom",
    "class"=>"place",
    "type"=>"postcode",
    "importance"=>0.325,
    "address"=>
     {"town"=>"Pembroke",
      "county"=>"Pembrokeshire",
      "state"=>"Wales",
      "postcode"=>"SA71 4DP",
      "country"=>"United Kingdom",
      "country_code"=>"gb"}}>]
```

and here's the same lookup using the [Postcodes IO](https://postcodes.io/) API:


```
irb(main):002:0> pp Geocoder.search('SA71 4DP')
[#<Geocoder::Result::PostcodesIo:0x00007fb494c1a480
  @cache_hit=nil,
  @data=
   {"postcode"=>"SA71 4DP",
    "quality"=>1,
    "eastings"=>198857,
    "northings"=>201071,
    "country"=>"Wales",
    "nhs_ha"=>"Hywel Dda University Health Board",
    "longitude"=>-4.910365,
    "latitude"=>51.672305,
    "european_electoral_region"=>"Wales",
    "primary_care_trust"=>"Hywel Dda University Health Board",
    "region"=>nil,
    "lsoa"=>"Pembrokeshire 014D",
    "msoa"=>"Pembrokeshire 014",
    "incode"=>"4DP",
    "outcode"=>"SA71",
    "parliamentary_constituency"=>"Carmarthen West and South Pembrokeshire",
    "admin_district"=>"Pembrokeshire",
    "parish"=>"Pembroke",
    "admin_county"=>nil,
    "admin_ward"=>"Pembroke: St. Michael",
    "ced"=>nil,
    "ccg"=>"Hywel Dda University Health Board",
    "nuts"=>"South West Wales",
    "codes"=>
     {"admin_district"=>"W06000009",
      "admin_county"=>"W99999999",
      "admin_ward"=>"W05000444",
      "parish"=>"W04000459",
      "parliamentary_constituency"=>"W07000066",
      "ccg"=>"W11000025",
      "ccg_id"=>"7A2",
      "ced"=>"W99999999",
      "nuts"=>"UKL14",
      "lsoa"=>"W01000609",
      "msoa"=>"W02000139",
      "lau2"=>"W05000444"}}>]
```

