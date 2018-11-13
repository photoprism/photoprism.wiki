Before you start, make sure you have [Git](https://git-scm.com/downloads) and [Docker](https://store.docker.com/search?q=docker&type=edition&offering=community) installed on your system.
Instead of using Docker, you can also setup your own development environment
based on the existing Docker configuration. You'll need [Go](https://golang.org/dl/) >= 1.11, [TensorFlow for C](https://www.tensorflow.org/install/lang_c) (available for Linux and Mac), [NPM](https://nodejs.org/en/download/), [Yarn](https://yarnpkg.com/en/docs/install) and [MySQL](https://dev.mysql.com/downloads/mysql/). Without Docker, you won't be able to use any of our [Dockerfiles](https://github.com/photoprism/photoprism/tree/develop/docker) and unit / integration tests might be less reliable.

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
make install
photoprism start
```

See [Quick and easy guide for migrating to Go 1.11 modules](https://blog.liquidbytes.net/2018/09/quick-and-easy-guide-for-migrating-to-go-1-11-modules/) for an introduction to Go Modules and Makefiles.

Next: [[Directories]]