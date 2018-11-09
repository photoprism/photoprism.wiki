## Todo ##
- Use multi-stage build to make the image smaller 
- Don't copy full directories but single files if possible (improves docker performance)
- We should move the app to /srv/photoprism (go modules are used anyways)

## Issues ##
- [Docker size #39](https://github.com/photoprism/photoprism/issues/39)

## Continuous Integration ##
See https://medium.com/mobileforgood/patterns-for-continuous-integration-with-docker-on-travis-ci-71857fff14c5

## Links ##
- https://forge.sh/ - Define and deploy multi-container apps in Kubernetes, from source
- https://www.telepresence.io/ - a local development environment for a remote Kubernetes cluster
- https://hub.docker.com/r/multiarch/qemu-user-static/ - quemu for building multiarch images with Docker