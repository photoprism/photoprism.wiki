We've recently started working on [PhotoPrism Places: Reverse Geocoding API](https://github.com/photoprism/photoprism-places) to replace / wrap OpenStreetMap for better performance, more privacy and added value by enriching it with additional information like a list of public events that have taken place at a location. This can be used to automatically create albums of popular music festivals or large sports events like Olympia.

## Example Request ## 

https://places.photoprism.org/v1/location/149ce78563

```json
{
  "id":"149ce78563",
  "name":"Pink Beach",
  "category":"nature",
  "suburb":"",
  "timezone":"Europe/Athens",
  "lat":35.26963621850717,
  "lng":23.53695076231683,
  "place": {
    "id":"149ce78563",
    "label":"Chrisoskalitissa, Crete, Greece",
    "city":"Chrisoskalitissa",
    "state":"Crete",
    "country":"gr"
  }
}
```

## Pricing ##

Here's an [example](https://opencagedata.com/pricing) for the pricing of commercial reverse lookup APIs:

![opencagedata.com](https://dl.photoprism.org/assets/screenshots/opencagedata-pricing.png)

## Open Source Libraries ##
- https://github.com/Leaflet/Leaflet - JavaScript library for mobile-friendly interactive maps
- https://github.com/tidwall/tile38 - a geospatial database and realtime geofencing server
- https://github.com/melihmucuk/geocache - an in-memory cache that is suitable for geolocation based applications
- https://github.com/aaronland/go-slippy-tiles - a proxy for map tiles
- https://github.com/paulmach/osm - a general purpose library for reading, writing and working with OpenStreetMap data
- https://github.com/maguro/pbf - a Go-based OpenStreetMap PBF encoder/ decoder
- https://github.com/golang/geo - S2 geometry library in Go
- https://gist.github.com/antoniomo/3371e44cbe2f0cc75a525aac0d188cfb - example for S2 geometry library
- https://github.com/tidwall/redcon - Redis compatible server framework (Go)
- https://github.com/siddontang/ledisdb - a high performance NoSQL DB powered by Go ([homepage](http://ledisdb.com/))
- https://github.com/blevesearch/bleve/tree/master/geo - geo support in bleve

## OpenStreetMap ##
At the moment, we use the [reverse lookup API](https://wiki.openstreetmap.org/wiki/Nominatim#Reverse_Geocoding) of OpenStreetMap as well as the their tiles for our Leaflet-based Places page.

Code: https://github.com/photoprism/photoprism/blob/develop/internal/photoprism/openstreetmap.go

## Commercial Maps ##
- https://developers.google.com/maps/documentation/
- https://www.mapbox.com/maps/

## Tutorials ##
- https://developers.google.com/maps/solutions/store-locator/clothing-store-locator#findnearsql

**[[Back to Metadata|Metadata]]** - see also: [[Color Extraction]], [[Face Recognition]], [[Image Classification]]