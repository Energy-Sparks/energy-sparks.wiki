This page has instructions for quickly building a map of Meteostat weather stations alongside EnergySparks schools.

Here's [a version that was created in January 2021](http://geojson.io/#id=gist:ldodds/c4ba362b257da7dbe8586cc3ae2610dd&map=6/53.943/-4.373).

## Tools

The instructions are for the Linux command-line, so you may need to adjust. We'll be using a few tools:

* `wget` -- to download data. But you could use your browser
* `gunzip` -- to unpack data. Or an equivalent gzip tool
* [`jq`](https://stedolan.github.io/jq/) -- a command-line tool for manipulating JSON files
* [geojson.io](http://geojson.io/) -- as a quick and easy way to view geojson data and share those maps with others

Download and install the tools. If you have a Github account then you can login to geojson.io using that. This will allow you to save your maps as a gist. This means you can share them with others.

## Instructions

Download and unzip [the list of Meteostat weather stations](https://dev.meteostat.net/bulk/stations.html). We use the "lite" dump as that contains just the stations for which they have data:

```
wget https://bulk.meteostat.net/stations/lite.json.gz
gunzip lite.json.gz
```

The following command converts their JSON format into geojson. The syntax will be slightly different on Windows, you'll need to [check the manual](https://stedolan.github.io/jq/manual/#Invokingjq). The command pipes the contents of the `lite.json` file to the jq command (here called `jq-linux64`, runs some jq filters over it and then sends the results to a file called `meteostat.geojson`

```
cat lite.json | ./jq-linux64 '[ .[] | select(.country == "GB") | { type: "Feature", properties: { "marker-color": "#ffbf00", id: .id, name: .name.en, identifiers: .identifiers, inventory: .inventory}, geometry: { type:
 "Point", coordinates: [ .location.longitude, .location.latitude ] } } ] | { type: "FeatureCollection", features: . }' > meteostat.geojson
```

At this point you can paste the contents of `meteostat.geojson` into Geojson.io. If that's all you need, then you're done.

I've saved this command-line into a script for convenience.

### How does that command work?

The jq commands in the above do the following:

* `.[] | select(.country == "GB")` iterate over all the entries in `lite.json` selecting those with just the country code `GB`
* `{ type: "Feature", properties: ... }` this is the template that creates one Geojson feature for each weather station. You can change the `marker-color` to a different hex value. Properties of the weather station, like its name are referenced like this: `.name.en`
* `[ the above filter | the above template ]` applies the template to every station, producing a new array. This allows us to create a new valid JSON array from our newly templates objects
* the final pipe takes the array produced by the previous stage and uses it to build a GeoJson FeatureCollection.

### Merging in the EnergySparks schools

To add in the EnergySparks schools, complete these final steps:

Download the geosjon for the schools, saving it as `energysparks.geojson`:

```
wget -O energysparks.geojson https://energysparks.uk/map
```

Then run:

```
./jq-linux64 -s 'map(.features[]) | { type: "FeatureCollection", features: . }' energysparks.geojson meteostat.geojson >combined.geojson
```

This applies a simple jq filter to all of the entries in both `energysparks.geojson` and `meteostat.geojson`. The filter just grabs all the features in the two files and builds a new FeatureCollection. jq will automatically read both files and the `-s` options asks it to merge it into a single large array.

The output is saved in `combined.geojson`. This combined file can be pasted into geojson.io. 

If you save the file as a gist then you can share it with others.


You can then past combined.geojson into geojson.io

