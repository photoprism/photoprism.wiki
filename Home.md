This Wiki contains information targeted to developers. Our user guide can be found on [docs.photoprism.org](https://docs.photoprism.org/en/latest/). 

If you have a question or an idea, you are welcome to [contact us via email](mailto:hello@photoprism.org), ask in our [help forum](https://groups.google.com/a/photoprism.org/forum/#!forum/help) or join the [developers mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers). You can also leave your email to get a [release notification](https://goo.gl/forms/KBPVGl9PCsOKrAv33).

Issues labeled [help wanted](https://github.com/photoprism/photoprism/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) / [easy](https://github.com/photoprism/photoprism/issues?q=is%3Aissue+is%3Aopen+label%3Aeasy) can be good (first) contributions.

## Developer Guide ☕️ ##
+ [[Project Status]] - recent progress and next steps
+ [[Getting Started]] - information necessary to get you started as contributor
  + [[Setup]] - how to set up your development environment
  + [[Directories]] - directory overview
  + [[Configuration]] - configuration parameters and methods
  + [[Tests]] - unit and acceptance testing
  + [[Issues]] - bugs, ideas, epics and todos
  + [[Pull Requests]] - how to submit code or documentation
  + [[Code Quality]] - what quality means to us and how we measure it
  + [[Documentation]] - godoc and docs.photoprism.org
+ [[Distribution]] - pre-built binaries for production / end users
+ [[Frontend]] - high-level overview, libraries and frameworks
  + [[Screenshots]] - development of our user interface in time lapse ⏱
  + [[UI Components]] - reusable building blocks
  + [[REST API]] - for client / server communication 
+ [[Mobile Apps]] - ios/android app development
+ [[Commands]] - command-line interface
+ [[Photo Library]] - supported file types and directory structure
  + [[Importing]] - importing new images
  + [[Storage]] - database and file system storage explained
  + [[Converting RAW to JPEG]] - how to create jpegs from uncompressed images
  + [[High Efficiency Image File Format]] - HEIF is a new file format for images
  + [[Thumbnails]] - low resolution versions of originals for viewing and sharing
+ [[Metadata]] - embedded, in sidecar files or computed via machine learning
  + [[Color Extraction]] - what colors are dominant and relevant
  + [[Image Classification]] - automated tagging using tensorflow 
  + [[Face Detection]] - not implemented yet, collecting ideas
  + [[XMP]] - sidecar files
  + [[EXIF]] - exchangeable image file format (embedded)
+ [[Technologies]]
  + [[Golang]] - helpful hints and resources for developers
  + [[TensorFlow]] - information concerning the use of TensorFlow
  + [[Docker]] - our docker environment
  + [[Broadway]] - HTML5 display server for using desktop apps in a browser
  + [[External APIs]] - API docs for Facebook, Twitter, Instagram, etc
+ [[Infrastructure]] - infrastructure overview and domains
  + [[Hosting]] - pricing, comparison, recommendations
  + [[Homepage]] - things related to our public homepage
+ [[Ideas]] - collection of links, ideas and feedback
  + [[Inbox]] - clipboard for unsorted correspondence
  + [[Related]] - related / similar apps and services
  + [[Love]] - what users love about this project
  + [[Concerns]] - list of user concerns
  + [[Research]] - list of research papers and projects
  + [[Privacy]] - data protection, privacy and the cloud
+ [[Open Source]] - why this has to be free software and related links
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

## Developer Chat on Slack ##
You are welcome to join our `#photoprism` channel on [gophers.slack.com](https://gophers.slack.com). If you don't have an account yet, you can create one on [invite.slack.golangbridge.org](https://invite.slack.golangbridge.org/).

## Feedback ##
Part of this project is to find better ways of organizing product development, in particular by embracing simplicity and consistently leveraging community feedback. Please [share your experience](https://goo.gl/forms/mwDqrqhN9TY50c2Z2) with us, especially if you haven't actively contributed yet. Name and email are optional.