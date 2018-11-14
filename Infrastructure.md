## A note on storage costs and photo hosting ##
A major challenge with offering a hosted photo management service is the cost of storage. Thumbnails consume a lot of extra space you can not charge to end users and most hosters use very expensive SSDs.

Instead of keeping your complete photo collection on a cloud server, it is much more economic and privacy-friendly to only upload photos you want to share, ideally with an expiry date.

Hosters charge between $10 and 90 for 1 TB of storage every month. Running your own server is much cheaper as you only have to pay once. It also enables you to permanently keep photos and thumbnails in the best quality without tradeoffs.

## Existing sites & services ##
- Homepage: https://photoprism.org/ ([source](https://github.com/photoprism/photoprism.github.io))
- User Guide: https://docs.photoprism.org/en/latest/team/ ([source](https://github.com/photoprism/photoprism-docs))
- Travis CI: https://travis-ci.org/photoprism/photoprism

## Ideas for later ##
- `chat`: Install Mattermost, an open source Slack-alternative written in Golang and React
- `demo`: PhotoPrism demo (it should not be possible to change/edit data or the container needs a reset every once in a while)
- `download`: Download server for large files, like example RAW images
- `api`: API endpoint for the Web site and other clients
- `blog`: A blog containing posts about photography, golang and machine learning
- `album`: Can be used for hosting albums of users (with auto expiration)

## Links ##
- https://hub.docker.com/r/jrcs/letsencrypt-nginx-proxy-companion/ - LetsEncrypt container for free https certs to use with nginx as proxy 
- https://mattermost.com/ - Open source Slack-alternative in Golang and React
- https://readthedocs.org/ - Free documentation hosting/rendering
- https://www.netlify.com/ - CMS as a service; generates static pages (can be used for hosting a blog etc)
- https://forestry.io/docs/welcome/ - CMS as a service; generates static pages
- https://gohugo.io/ - Hugo CMS (netlify and forestry use it)
- https://github.com/git-chglog/git-chglog - CHANGELOG generator implemented in Go 
- https://github.com/filebrowser/filebrowser - Web filebrowser developed in Go
- https://portainer.io/ - Docker Web UI
