Because we want to create the best possible product for our users, we have a set of guidelines which ensure that all source code contributions are acceptable. They are not intended as a filter or barrier to participation. If you are unfamiliar with open source development on GitHub, we will help you.

To make the contribution process as seamless as possible, we ask for the following:

#### [Fork the repository](https://help.github.com/articles/working-with-forks/) and make your changes ####
  * If your commit references one or more [GitHub issues](https://github.com/photoprism/photoprism/issues), always end your commit message with the issue ID like `#1234`.
  * Use a short and descriptive branch name, e.g. **NOT** "patch-1". It's very common but creates a naming conflict each time when a submission is pulled for a review.

#### When you’re ready to [create a pull request](https://help.github.com/articles/creating-a-pull-request/) ####
  * Sign the [Contributor License Agreement (CLA)](https://cla-assistant.io/photoprism/photoprism).
  * **Have tests for any new code.** If you have questions about how to do this, please ask in your pull request or on our [mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers).
  * Install [goimports](https://godoc.org/golang.org/x/tools/cmd/goimports) and run `make fmt`.
  * Add [documentation](https://github.com/photoprism/photoprism-docs) if you are adding new features or changing functionality. It is hosted on [docs.photoprism.org](https://docs.photoprism.org/en/latest/) and automatically updates whenever changes are pushed to the repository.

Next: **[[Code Quality]]**

[[Back to Development Environment|Development Environment]]