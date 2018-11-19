## Abstraction ##
Don't abstract when you don't have to. Only causes pain, results in bloated code and fewer developers understand what is going on. Write tests instead so that you can safely [refactor](https://martinfowler.com/bliki/DefinitionOfRefactoring.html) when really needed.

Remember: Duplication is far cheaper than the wrong abstraction.

## Refactoring ##
While we expect this to be difficult when working with a distributed team and pull requests, we encourage all contributors to refactor whenever they see a specific issue and they are working on related code anyways (so that you can validate if your changes are helpful). This way, there emerges no need for extra refactoring tickets or epics.  Let's experiment and see how far we get with this.

Remember: Ugly code is not a problem as long as there are tests, there are no security issues and you can easily refactor later. Nobody needs beautiful code that doesn't work.

## Going Fast ##
Feel free to think ahead, just don't code ahead. But also, don't feel the need to decide so many details ahead. Learn enough to get started and build only what you need. — [@jbrains](https://twitter.com/jbrains/status/1064212803542818816)

Remember: You have to go slow before you can go fast.

## Test Coverage ##
[Test coverage](https://martinfowler.com/bliki/TestCoverage.html) is a useful tool for finding untested parts of our codebase. Test coverage is of little use as a numeric statement of how good our tests are. While we are not there yet, our goal is complete coverage so that we can refactor existing code without fear of breaking something.

Remember: Code that cannot be tested is flawed.

### Codecov ###
A coverage log file created by the Go test runner is automatically sent to [Codecov](https://codecov.io/gh/photoprism/photoprism) every time our `develop` branch was successfully built and tested on [Travis CI](https://travis-ci.org/photoprism/photoprism). Codecov provides a beautiful UI for displaying coverage reports and renders a badge showing the current test coverage: [![Test Coverage](https://codecov.io/gh/photoprism/photoprism/branch/develop/graph/badge.svg)][coverage]. Custom settings for our report are located in [codecov.yml](https://github.com/photoprism/photoprism/blob/develop/codecov.yml). For example, `range: 50..90` means the badge will be green if coverage is >= 90% and red if it is <= 50%.

## Quality Reports ##
[Go Report Card](https://goreportcard.com/report/github.com/photoprism/photoprism) finds typical issues in Go code while [Codacy](https://www.codacy.com/project/lastzero/photoprism/dashboard) is a more general service that also reports issues found in Dockerfiles and other programming languages.

Remember: Not every issue reported by a tool really is important and needs to be fixed instantly. Use reports for inspiration when you need some.

Next: **[[Repositories, Issues and Pull Requests|GitHub]]**
 
[[Back to Development Environment|Development Environment]]

[coverage]: https://codecov.io/gh/photoprism/photoprism