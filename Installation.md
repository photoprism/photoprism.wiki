Before you start, make sure you have [Git](https://git-scm.com/downloads) and [Docker](https://store.docker.com/search?q=docker&type=edition&offering=community) installed on your system.
Instead of using Docker, you can create your own development environment
based on our [Dockerfile](https://github.com/photoprism/photoprism/blob/develop/docker/development/Dockerfile). You'll need [Go](https://golang.org/dl/) >= 1.11, [TensorFlow for C](https://www.tensorflow.org/install/lang_c), [Make](http://www.gnu.org/software/make//make.html), [NPM](https://nodejs.org/en/download/), [Yarn](https://yarnpkg.com/en/docs/install) and [MySQL](https://dev.mysql.com/downloads/mysql/). Without Docker, test results might be less reliable and you also won't be able to use our other Dockerfiles (e.g. for TensorFlow).

**Step 1:** Run [Git](https://getcomposer.org/) to clone this project:

```
git clone git@github.com:photoprism/photoprism.git
```

**Step 2:** Start [Docker](https://www.docker.com/) containers:

```
cd photoprism
docker-compose up
```

*Note: This docker-compose configuration is for testing and development purposes only.*

**Step 3:** Open a terminal to run tests and commands:

```
docker-compose exec photoprism bash
make all
make test
./photoprism start
```

You can see a list of all `make` targets in our [Makefile](https://github.com/photoprism/photoprism/blob/develop/Makefile). For example, `make install` will build a `photoprism` binary without debug information in `/usr/local/bin` and copy required assets to `/srv/photoprism`.

Questions?

* Radomir Sohlich wrote a [pragmatic introduction to Makefiles](https://sohlich.github.io/post/go_makefile/) for Go developers. A Makefile contains the configuration for `make`.
* We are using [Go Modules](https://github.com/golang/go/wiki/Modules) for managing our dependencies (new in 1.11). Follow the link for more information.
* If you never used Go before and would like to learn it, you are welcome to [reach out](mailto:hello@photoprism.org). We might start organizing regular learning sessions for beginners in Berlin.

Next: **[[Directories]]**

[[Back to Getting Started|Getting Started]]