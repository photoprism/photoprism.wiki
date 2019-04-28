## Little by little, we build our nest 🐣 ##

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
- We've spent a significant amount of time presenting PhotoPrism to potential contributors and sponsors. While we love coding, we felt this is important too. [Feedback](mailto:hello@photoprism.org) on the [slides we created](https://dl.photoprism.org/slides/PhotoPrism.pdf) is welcome!
- We've set up a public demo at [demo.photoprism.org](https://demo.photoprism.org), see [#69](https://github.com/photoprism/photoprism/issues/69).
- Samples, slides and fixtures can be downloaded from [dl.photoprism.org](https://dl.photoprism.org/). You are welcome to send RAW and JPEG samples from your favorite camera.
- Our [[2nd Meetup in Berlin|Meetups]] took place on 12/12/2018.
- Published slides by Andrea Ceroni on [Personal Photo Management and Preservation](https://dl.photoprism.org/slides/Personal%20Photo%20Management%20and%20Preservation.pdf).
- [Replaced MySQL with TiDB](https://github.com/photoprism/photoprism/issues/60) as default database. Our [updated demo](https://github.com/photoprism/photoprism/issues/80) already uses it: https://demo.photoprism.org/
- Some of [our issues](https://github.com/photoprism/photoprism/labels/IssueHunt) are now listed at [IssueHunt](https://issuehunt.io/repos/119160553). Get paid for doing open-source work! We received the first ~~$80~~ $200 as donation, so don't be shy and give it a try.
- Wrote a blog post for Gopher Academy: https://blog.gopheracademy.com/advent-2018/personal-photo-management/ - also published with a different screenshot on [blog.liquidbytes.net](https://blog.liquidbytes.net/2018/12/personal-photo-management/)
- We've been comparing various tools for RAW to JPEG conversion with Adobe Photoshop. Sips is our clear winner in terms of similarity and file size. On the downside, location data had rounding errors. See [[Converting RAW to JPEG]].
- Reimplemented color indexing using a 3x3 thumbnail. It enables us to search specific parts of an image. Our previous algorithm was not deterministic, so search would have returned different results every time.<br>Demo: https://demo.photoprism.org/photos?q=green

## Current Activities ##
- We're replacing urfave/cli with [Cobra and Viper](https://github.com/photoprism/photoprism/issues/87)
- Complete test coverage and fast tests are critical before we can add new features. Sometimes life is black and white. Quality matters.
- While we are doing this, there is time to get a better understanding of [XMP](https://github.com/photoprism/photoprism/issues/68). Help is welcome!
- Everyone is invited to contribute sample image files for testing, see https://dl.photoprism.org/samples/
- How can we encourage more source code contributions? Ideally also for "boring" tasks like adding tests or larger issues that take more time to complete? How do other projects handle this? Please share your ideas & experience on our [developers mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers).
- Any help with reaching out to companies and related projects is highly appreciated. You are welcome to use our slides for this: https://dl.photoprism.org/slides/PhotoPrism.pdf 

## Next Steps ##
- Our user interface obviously needs a lot of attention. Most of the functionality is simple to implement, like adding photos to an album. We will focus on this when the foundations are laid and everything risky is done (bottom-up development).
- Matthias Loibl suggested specific refactoring tasks. Let's keep an eye on this! Great input. As explained in comments to related issues, we should have more test coverage first. Refactoring will be easy then. While a solid package structure is very important, we also don't need beautiful code that doesn't work: https://github.com/photoprism/photoprism/wiki/Code-Quality
- A read-only mode must be implemented for demo purposes and those who want to manage their files manually / using other photo management tools, see [#56](https://github.com/photoprism/photoprism/issues/56).

---

See also [MVP Milestone](https://github.com/photoprism/photoprism/milestone/1), [Recently Updated Issues](https://github.com/photoprism/photoprism/issues?utf8=%E2%9C%93&q=is%3Aissue+sort%3Aupdated-desc+), [[Community]], [[Meetups]] and [[Open Source]]