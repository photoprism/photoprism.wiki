## Recent Progress ##
<img src="https://scontent-frx5-1.cdninstagram.com/vp/9f85f05b9e1636f05072f896bf2527b6/5C71CDAF/t51.2885-15/sh0.08/e35/s750x750/44485536_296341627756387_6548483329787109648_n.jpg" width="350" align="right" />

- Released working proof-of-concept for core [[technologies]] and [[user interface|Screenshots]].
- Published Developer Guide containing all information necessary to [[get you started|Getting Started]] as contributor.
- Merged [pull requests](https://github.com/photoprism/photoprism/pulls?q=is%3Apr+is%3Aclosed).
- Added godoc source code [documentation](https://godoc.org/github.com/photoprism/photoprism/internal/api).
- [Refactored](https://github.com/photoprism/photoprism/issues/39) our [[Docker]] images to use multi stage building, size for production is now ~180 MB instead of ~1 GB.
- Improved [continuous integration](https://travis-ci.org/photoprism/photoprism) infrastructure and build [scripts](https://github.com/photoprism/photoprism/tree/develop/scripts). Builds are 50% faster now.
- Added source code [quality](https://app.codacy.com/project/lastzero/photoprism/dashboard) monitoring and [coverage report](https://codecov.io/gh/photoprism/photoprism).
- Added easy to understand labels for [issues](https://github.com/photoprism/photoprism/issues). Green is an idea, blue a todo/epic and red a bug. You can instantly see the status as well: in-progress, waiting, please-test or done.
- Andrea Ceroni joined our team as [Scientific Adviser](https://docs.photoprism.org/en/latest/team/), see [[Research]].
- The [license](https://github.com/photoprism/photoprism/blob/develop/LICENSE) of our main repository has changed from Apache 2.0 to GPL v3 after an interesting [discussion on our developers list](https://groups.google.com/a/photoprism.org/forum/#!topic/developers/ntddgu3uiNM).
- Our new Patreon page is now online at https://www.patreon.com/photoprism and we've also added a [SPONSORS.md](https://github.com/photoprism/photoprism/blob/develop/SPONSORS.md) file. This is a first attempt to cover our expenses and hopefully find a way to work full-time on this.
- We've spent a significant amount of time presenting PhotoPrism to potential contributors and sponsors. While we love coding, we felt this is important too. [Feedback](mailto:hello@photoprism.org) on the [slides we created](https://photoprism.org/downloads/PhotoPrism.pdf) is welcome!
- We've set up a public demo at [demo.photoprism.org](https://demo.photoprism.org), see [#69](https://github.com/photoprism/photoprism/issues/69).
- Samples, slides and fixtures can be downloaded from [dl.photoprism.org](https://dl.photoprism.org/). You are welcome to send RAW and JPEG samples from your favorite camera.

## Current Activities ##
- Our [2nd Meetup in Berlin](https://groups.google.com/a/photoprism.org/forum/#!topic/developers/ExgZkK8AMwU) will take place on 12/12/2018.
- Complete test coverage and fast tests are critical before we can add new features. Sometimes life is black and white. Quality matters.
- While we are doing this, there is time to get a better understanding of [XMP](https://github.com/photoprism/photoprism/issues/68) and [RAW to JPEG converters](https://github.com/photoprism/photoprism/issues/65). Help is welcome!

## Next Steps ##
- A read-only mode must be implemented for demo purposes and those who want to manage their files manually / using other photo management tools, see [#56](https://github.com/photoprism/photoprism/issues/56).
- Publish a public demo, see [#69](https://github.com/photoprism/photoprism/issues/69).
- We want to replace MySQL with an embedded database like sqlite in order to [[distribute|Distribution]] our app as a single binary, see [#60](https://github.com/photoprism/photoprism/issues/60).

## Links ##
- [Current list of issues for our MVP milestone](https://github.com/photoprism/photoprism/milestone/1) (first release)
- [Recently updated issues](https://github.com/photoprism/photoprism/issues?utf8=%E2%9C%93&q=is%3Aissue+sort%3Aupdated-desc+) (open and closed)