This wiki contains information targeted to developers. Our user guide can be found on [docs.photoprism.org](https://docs.photoprism.org/en/latest/).

## Developer Guide ☕️ ##
+ Getting started...
  + [[Installation]] - how to set up your development environment
  + [[Directories]] - directory overview
  + [[Configuration]] - configuration parameters and methods
  + [[Tests]] - unit and acceptance testing
  + [[GitHub]] - how we use GitHub
+ [[Frontend]] - how to build and start the Web UI
  + [[Screenshots]] - development of our user interface in time lapse ⏱
  + [[UI Components]] - frontend building blocks based on vuejs and vuetify
  + [[REST API]] - for client / server communication 
+ [[Mobile]] - ios/android app development
+ [[Commands]] - command-line interface
+ [[Photo Library]]
  + [[Importing]] - importing new images
  + [[Storage]] - database and file system storage explained
  + [[Converting RAW to JPEG]] - how to create jpegs from uncompressed images
  + [[High Efficiency Image File Format]] - HEIF is a new file format for images
  + [[Thumbnails]] - low resolution versions of originals for viewing and sharing
+ [[Indexing]] - indexing new and existing images
  + [[Color Extraction]]
  + [[Image Classification]]
  + [[Face Detection]]
  + [[Sidecar Files]]
  + [[Metadata]]
+ [[Technologies]]
  + [[Golang]] - helpful hints and resources for newbies
  + [[TensorFlow]] - information concerning the use of TensorFlow
  + [[Docker]] - our docker environment
  + [[Vuetify]] - component framework based on VueJS
  + [[External APIs]] - API docs for Facebook, Twitter, Instagram, etc
+ [[Infrastructure]] - server infrastructure and domains
  + [[Homepage]] - things related to our public homepage
  + [[Documentation]] - docs.photoprism.org
+ [[Ideas]] - collection of links, ideas and feedback
  + [[Inbox]] - emails
  + [[Related]] - related / similar apps and services
  + [[Love]] - what users love about this project
  + [[Concerns]] - list of user concerns
  + [[Research]] - list of research papers and projects
+ [[Bookmarks]] - URLs of related projects, photography resources and technical tutorials
+ [[Glossary]] - definition of terms and acronyms
+ [[Contributors]] - list of contributors 
+ [[FAQ]] - frequently asked questions

## Package Documentation (GoDoc) ##
+ [cmd/photoprism](https://godoc.org/github.com/photoprism/photoprism/cmd/photoprism) - main application
+ [internal/photoprism](https://godoc.org/github.com/photoprism/photoprism/internal/photoprism) - main library package
+ [internal/server](https://godoc.org/github.com/photoprism/photoprism/internal/server) - server initialization and routing
+ [internal/api](https://godoc.org/github.com/photoprism/photoprism/internal/api) - server api 
+ [internal/commands](https://godoc.org/github.com/photoprism/photoprism/internal/commands) - command line interface
+ [internal/forms](https://godoc.org/github.com/photoprism/photoprism/internal/forms) - input validation (based on [gin](https://github.com/gin-gonic/gin#model-binding-and-validation))
+ [internal/models](https://godoc.org/github.com/photoprism/photoprism/internal/models) - models (based on [GORM](http://gorm.io/))