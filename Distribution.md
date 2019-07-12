It is our goal to distribute the final application as a pre-compiled single binary for Linux (Intel & ARM 64), Mac OS X (Intel) and Windows (Intel). No microservices. A single distributed binary!

## External Dependencies ##

Key to this endeavour is that we stick with TensorFlow as our only external library dependency. While it is currently [not available](https://github.com/tensorflow/tensorflow/issues/15563) in a statically linkable version, we can build it ourselves or [wait until next year](https://github.com/bazelbuild/bazel/issues/1920).

⇨ [Link statically against TensorFlow C library #83](https://github.com/photoprism/photoprism/issues/83)

A built-in [TiDB](https://github.com/pingcap/tidb) server (MySQL compatible) is our default database. Advanced users can run a separate TiDB or MySQL server. 

⇨ [Use TiDB instead of MySQL as default database #60](https://github.com/photoprism/photoprism/issues/60)

We also need to compile static assets like JS and CSS files into our binary. This should be easy as there are existing libraries for that.

⇨ https://github.com/gin-gonic/gin#build-a-single-binary-with-templates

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

## PhotoPrism running on a $99 Pinebook ##

![](https://pbs.twimg.com/media/DsKBIYDWkAckRSc.jpg)

## PhotoPrism on Kubernetes ##

PhotoPrism is easy to run on a Kubernetes cluster. 
Check out [PhotoPrism on Kubernetes](https://github.com/photoprism/photoprism/wiki/PhotoPrism-on-Kubernetes) for details and sample YAML configuration.
