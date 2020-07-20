[![Test Coverage](https://codecov.io/gh/photoprism/photoprism/branch/develop/graph/badge.svg)](https://codecov.io/gh/photoprism/photoprism)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fphotoprism%2Fphotoprism.svg?type=shield)](https://app.fossa.com/projects/git%2Bgithub.com%2Fphotoprism%2Fphotoprism)
[![Community Chat](https://img.shields.io/badge/community%20chat-on%20gitter-4aa087.svg)](https://gitter.im/browseyourlife/community)

This Wiki contains information targeted to developers. Our user guide can be found on [docs.photoprism.org](https://docs.photoprism.org/en/latest/). 

If you have a question or an idea, you are welcome to [contact us via email](mailto:hello@photoprism.org), ask in our [help forum](https://groups.google.com/a/photoprism.org/forum/#!forum/help) or join the [developers mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers). You can also leave your email to get a [release notification](https://goo.gl/forms/KBPVGl9PCsOKrAv33).

Issues labeled [help wanted](https://github.com/photoprism/photoprism/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) / [easy](https://github.com/photoprism/photoprism/issues?q=is%3Aissue+is%3Aopen+label%3Aeasy) can be good (first) contributions.

## Developer Guide ☕️ ##
+ **[[Project Status]]** - recent progress and next steps
+ [Getting Started](https://docs.photoprism.org/developer-guide/) - information necessary to get you started as contributor
  + [[Setup]] - how to set up your development environment
  + [[Directories]] - directory overview
  + [[Configuration]] - configuration parameters and methods
  + [[Tests]] - unit and acceptance testing
  + [[Issues]] - bugs, ideas, epics and todos
  + [[Pull Requests]] - how to submit code or documentation
  + [[Code Quality]] - what quality means to us and how we measure it
  + [[Documentation]] - godoc and docs.photoprism.org
+ [[Community]] - the people behind the code
  + [[Love]] - what users love about this project
  + [[Open Source]] - why this has to be free software and related links
  + [[Meetups]] - you're welcome to join our regular meetings in Berlin
+ [[Distribution]] - pre-built binaries for production / end users
  + [[Docker Compose]] - for running our container image on servers
  + [[Kubernetes]] - for running in a Kubernetes cluster 
  + [[Security]] - finding and avoiding vulnerabilities
  + [[Privacy]] - data protection, privacy and the cloud
+ [[Frontend]] - high-level overview, libraries and frameworks
  + [[Screenshots]] - development of our user interface in time lapse ⏱
  + [[UI Components]] - reusable building blocks
  + [[Design]] - design guidelines and related links
  + [[REST API]] - for client / server communication 
  + [[Localization]] - adaptation for different languages and cultures 
  + [[Browsers]] - list of supported browsers
  + [[Add translations]] - how to add translations
+ [[Mobile Apps]] - ios/android app development
+ [[Commands]] - command-line interface
+ [[Photo Library]] - supported file types and directory structure
  + [[Importing]] - importing new images
  + [[Storage]] - database and file system storage explained
  + [[Converting RAW to JPEG]] - how to create jpegs from uncompressed images
  + [[High Efficiency Image File Format]] - HEIF is a new file format for images
  + [[Thumbnails]] - low resolution versions of originals for viewing and sharing
  + [[Samples]] - we  still need samples for the most common cameras
+ [[Metadata]] - embedded, in sidecar files or computed via machine learning
  + [[Geocoding]] - OpenStreetMap and Google Maps
  + [[Color Extraction]] - what colors are dominant and relevant
  + [[Image Classification]] - automated tagging using tensorflow 
  + [[Face Recognition]] - how to detect and recognise human faces 
  + [[XMP]] is the only [[Sidecar File|Sidecar Files]] format we currently support
  + [[EXIF]] - exchangeable image file format (embedded)
  + [Edit EXIF](https://github.com/photoprism/photoprism/wiki/Edit-EXIF-metadata-for-testing) - edit EXIF metadata for testing 
+ [[Technologies]]
  + [[Golang]] - helpful hints and resources for developers
  + [[TensorFlow]] - information concerning the use of TensorFlow
  + [[Docker]] - our docker environment
  + [[Broadway]] - HTML5 display server for using desktop apps in a browser
  + [[External APIs]] - API docs for Facebook, Twitter, Instagram, etc
+ [[Infrastructure]] - infrastructure overview and domains
  + [[Hosting]] - pricing, comparison, recommendations
  + [[Homepage]] - things related to our public homepage
  + [[Hardware]] - for deep learning and development
+ [[Ideas]] - collection of links, ideas and feedback
  + [[Inbox]] - clipboard for unsorted correspondence
  + [[Related]] - related / similar apps and services
  + [[Concerns]] - list of user concerns
  + [[Research]] - list of research papers and projects
+ [[Glossary]] - definition of terms and acronyms
+ [[FAQ]] - frequently asked questions

### Mailing List ###

Please join our [developers mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers) to receive regular project updates, get in contact with other contributors and discuss your ideas. Don't be afraid to ask stupid questions.

### Developer Chat ###

You are welcome to join our `#photoprism` channel on [gophers.slack.com](https://gophers.slack.com). If you don't have an account yet, you can create one on [invite.slack.golangbridge.org](https://invite.slack.golangbridge.org/). 

There is also a [Gitter Chat](https://gitter.im/browseyourlife/community) available. 

Please add important information from chat sessions to our Wiki or related GitHub issues.

### Feedback ###

Part of this project is to find better ways of organizing product development, in particular by embracing simplicity and consistently leveraging community feedback. Please [share your experience](https://goo.gl/forms/mwDqrqhN9TY50c2Z2) with us, especially if you haven't actively contributed yet.

### Disclaimer ###

We'd like to remind everyone that we are no full-time marketing specialists but developers that work a lot and enjoy a bit of sarcasm from time to time. Please let us know when there is an issue with our "nuance and tone" and we'll find a solution.

***

#### Little by little, we build our nest 🐣 ####