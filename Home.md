## Some notes about how other people have done dot-density maps

### https://www.nytimes.com/interactive/2015/07/08/us/census-race-map.html

(This isn't very recent. I should look at a newer NY Times map)

See `function getDots` [here](https://static01.nyt.com/newsgraphics/2015/07/08/census-map/0e13706b21b2d3c74408a9adc4b6e011e8bd540a/map2.js). It looks like the dots are created in the browser, with a canvas used to detect whether a candidate point is in a polygon.

### https://edition.cnn.com/interactive/2021/us/census-race-ethnicity-map/

Dots are in `.vector.pbf` tiles, and the colours seem to be baked into the tiles. See the snippet below, which was created by converting to GeoJSON using ogr2ogr.

```{
"type": "FeatureCollection",
"name": "us_dotmap_2020_150v2",
"features": [
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 1135.0, 3905.0 ], [ 1229.0, 3916.0 ], [ 1285.0, 3962.0 ], [ 1407.0, 4077.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 1.0, 2229.0 ], [ 1.0, 2431.0 ], [ 5.0, 2290.0 ], [ 32.0, 2147.0 ], [ 38.0, 2401.0 ], [ 42.0, 2197.0 ], [ 45.0, 2251.0 ], [ 53.0, 2338.0 ], [ 76.0, 2294.0 ], [ 81.0, 2174.0 ], [ 82.0, 2229.0 ], [ 84.0, 2429.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 14.0, 1968.0 ], [ 36.0, 1995.0 ], [ 52.0, 2054.0 ], [ 85.0, 1980.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 27.0, 2101.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 18.0, 2036.0 ], [ 89.0, 2031.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 13.0, 1900.0 ], [ 20.0, 1799.0 ], [ 35.0, 1851.0 ], [ 52.0, 1918.0 ], [ 84.0, 1835.0 ], [ 89.0, 1889.0 ], [ 89.0, 1935.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 0.0, 825.0 ], [ 6.0, 744.0 ], [ 15.0, 929.0 ], [ 18.0, 1058.0 ], [ 95.0, 961.0 ], [ 128.0, 844.0 ], [ 131.0, 1048.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 74.0, 1032.0 ], [ 144.0, 777.0 ], [ 144.0, 917.0 ], [ 144.0, 988.0 ] ] } },
{ "type": "Feature", "properties": { "fill": "#86d1f7", "r": 1 }, "geometry": { "type": "MultiPoint", "coordinates": [ [ 55.0, 424.0 ] ] } },
```

The dot placement is very nice.  This [blog post](https://www.mapbox.com/blog/cnn-maps-the-most-diverse-usa-ever) describes how they did it, and is very helpful for lots of things like removing rivers.

### https://observablehq.com/@bmschmidt/one-vote-one-dot-nyc-2021

This looks amazing!