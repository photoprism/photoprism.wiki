Because we want to create the best possible product for our users, we have a set of guidelines which ensure that all source code contributions are acceptable. They are not intended as a filter or barrier to participation. If you are unfamiliar with open source development on GitHub, [we will help you](https://groups.google.com/a/photoprism.org/forum/#!forum/developers).

To submit new code or documentation, follow these steps:

#### [Fork](https://help.github.com/articles/working-with-forks/) a repository ####
  * [photoprism](https://github.com/photoprism/photoprism) - main repository
  * [photoprism.github.io](https://github.com/photoprism/photoprism.github.io) - public [[homepage]] (hosted by GitHub Pages on [photoprism.org](https://photoprism.org))
  * [photoprism-docs](https://github.com/photoprism/photoprism-docs) - user guide [[documentation]] (hosted by readthedocs.org on [docs.photoprism.org](https://docs.photoprism.org))

#### Make your changes ####
  * Clone the forked repository on your local computer and create a new branch from `develop` (main repository) or `master` (documentation and homepage). It should have a short and descriptive name, e.g. **NOT** "patch-1" to avoid naming conflicts.
  * We recommend running [[tests]] after each change to make sure you didn't break anything (only for code).
  * If all tests are green and you see no other errors, commit your changes. To reference related [GitHub issues](https://github.com/photoprism/photoprism/issues), please end your commit message with the issue ID like `#1234`.

#### When you’re ready... ####
  * Sign the [Contributor License Agreement (CLA)](https://cla-assistant.io/photoprism/photoprism).
  * **Have tests for any new code.** If you have questions about how to do this, please ask in your pull request or on our [mailing list](https://groups.google.com/a/photoprism.org/forum/#!forum/developers).
  * Install [goimports](https://godoc.org/golang.org/x/tools/cmd/goimports) and run `make fmt` (only for code).
  * Add [documentation](https://github.com/photoprism/photoprism-docs) if you are adding new features or changing functionality. It is hosted on [docs.photoprism.org](https://docs.photoprism.org/en/latest/) and automatically updates whenever changes are pushed to the repository.
  * Push your changes to your forked repository on GitHub.
  * **[Create a pull request](https://help.github.com/articles/creating-a-pull-request/)** with a helpful description of what it does.
  * Wait for our code review and fix remaining issues, if any.

*Note: You can also create a pull request if your changes are not complete / working yet. Simply mark it as "in progress", so that it doesn't get merged. We can help you with a code review or other feedback, if needed.*

Next: **[[Code Quality]]**

[[Back to Getting Started|Getting Started]]