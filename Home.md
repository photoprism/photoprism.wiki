This wiki contains information targeted to developers. Our user guide can be found on [docs.photoprism.org](https://docs.photoprism.org/en/latest/).

## Developer Guide ☕️ ##
+ Getting started...
  + [[Installation]] - how to set up your development environment
  + [[Directories]] - directory overview
  + [[Config]] - configuration parameters and methods
+ [[Frontend]] - how to build and start the Web UI
+ [[Commands]] - command-line interface
  + [[Importing]] - adding photos
  + [[Indexing]] - updating the existing index
+ [[Screenshots]] - development of our user interface in time lapse ⏱
+ [[Technologies]]
  + [[Docker]] - our docker environment
  + [[TensorFlow]] - information concerning the use of TensorFlow
  + [[Golang]] - helpful hints and resources for newbies
+ [[Infrastructure]] - server infrastructure and domains
  + [[Homepage]] - things related to our public homepage
  + [[Documentation]] - docs.photoprism.org
+ [[Inspiration]] - collection of links and feedback on social media
+ [[Bookmarks]] - URLs of related projects, photography resources and technical tutorials
+ [[Glossary]] - definition of terms and acronyms
+ [[FAQ]] - frequently asked questions

## Package Documentation (GoDoc) ##
+ [cmd/photoprism](https://godoc.org/github.com/photoprism/photoprism/cmd/photoprism) - main application
+ [internal/photoprism](https://godoc.org/github.com/photoprism/photoprism/internal/photoprism) - main library package
+ [internal/server](https://godoc.org/github.com/photoprism/photoprism/internal/server) - server initialization and routing
+ [internal/api](https://godoc.org/github.com/photoprism/photoprism/internal/api) - server api 
+ [internal/commands](https://godoc.org/github.com/photoprism/photoprism/internal/commands) - command line interface
+ [internal/forms](https://godoc.org/github.com/photoprism/photoprism/internal/forms) - input validation (based on [gin](https://github.com/gin-gonic/gin#model-binding-and-validation))
+ [internal/models](https://godoc.org/github.com/photoprism/photoprism/internal/models) - models (based on [GORM](http://gorm.io/))