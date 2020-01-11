We've recently launched [PhotoPrism Places](https://github.com/photoprism/photoprism-places), a Geocoding API that replaces OpenStreetMap development infrastructure. Our users now enjoy much better performance, higher availability and more privacy. In addition, we're going to add information about public events that have taken place at a location. This can be used to automatically create albums of popular music festivals or sports events.

We are happy to assist other OSS projects that don't have the time or expertise to run their own infrastructure.

## Example Request ## 

https://places.photoprism.org/v1/location/149ce78563

```json
{
  "id":"149ce78563",
  "name":"Pink Beach",
  "category":"nature",
  "timezone":"Europe/Athens",
  "lat":35.26963621850717,
  "lng":23.53695076231683,
  "place": {
    "id":"149ce78563",
    "label":"Chrisoskalitissa, Crete, Greece",
    "city":"Chrisoskalitissa",
    "state":"Crete",
    "country":"gr"
  },
  "events":[],
  "licence":"Data © OpenStreetMap contributors"
}
```

## Privacy ##

Geocoding requests are NOT logged, but we can of course see cached items in MariaDB without personal information. That's the point of a cache. Will most likely be randomly distributed with some hot spots around tourist attractions. We don't have time to visit more than 1000 locations daily, just to see if one of our users is currently there. While doing research for this, we've learned that other providers may log IPs and use the data however they like though.

Because of HTTPS, your internet provider can't see the exact request, just that you contacted our server.

Our API approximates coordinates, encodes them with S2 and doesn't care about street or house number:

![](https://pbs.twimg.com/media/EN9AoYdWkAIqVDD?format=jpg&name=medium)

[Benchmarks](https://github.com/tsliwowicz/go-wrk) show that we can handle up to 2500 req/s. Compare this with the pricing of commercial providers and you'll see the value.

If you still don't trust us or enjoy building this on your own: We use a 6-core Intel Xeon processor, 320 GB of SSD and 16 GB of memory. Due to the properties of S2 cell IDs, scaling and sharding should be easy if needed. Source code is public, in addition you'll have to download at ~100 GB of data.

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