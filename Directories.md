Our directory layout is loosely based on https://github.com/golang-standards/project-layout:
- `/` contains a [Makefile](https://sohlich.github.io/post/go_makefile/), a readme, the license and various config files for dependency management, building and continuous integration
- `/assets` contains files such as photos, built JS/HTML/CSS and server-side HTML templates; these directories might later be located in /srv/photoprism on a production server
- `/cmd` contains the [application](https://github.com/photoprism/photoprism/blob/develop/cmd/photoprism/photoprism.go) source code (main package)
- `/configs` contains example [[configuration]] files
- `/docker` contains various [[Dockerfiles|Docker]] and related assets, e.g. for TensorFlow and production
- `/frontend` contains our [[frontend]] JS/HTML/CSS source code
- `/internal` contains the source code of our packages (there are no public packages yet)
- `/scripts` contains shell scripts used for building, deployment and continuous integration

Next: **[[Configuration]]**

Back to: **[[Development-Environment]]**