It is our goal to distribute the final application as a pre-compiled single binary for Linux (Intel & ARM 64), Mac OS X (Intel) and Windows (Intel). No microservices. A single distributed binary!
<img src="https://pbs.twimg.com/media/DsKGC43X4AAQbWr.jpg" width="330" align="right" />

## Build and test production images for Docker ##

```
scripts/docker-build.sh photoprism latest
docker run -p 2342:80 -d --name photoprism photoprism/photoprism:latest
docker cp [photos directory] photoprism:/srv/photoprism/photos/import
docker exec -ti photoprism photoprism import
```

Imported photos should become visible on http://localhost:2342/

To stop and remove it:
```
docker rm -f photoprism
```

## External Dependencies ##

Key to this endeavour is that we stick with TensorFlow as our only external library dependency. While it is currently [not available](https://github.com/tensorflow/tensorflow/issues/15563) in a statically linkable version, we can build it ourselves or [wait until next year](https://github.com/bazelbuild/bazel/issues/1920).

## PhotoPrism running on a $99 Pinebook ##

![](https://pbs.twimg.com/media/DsKBIYDWkAckRSc.jpg)