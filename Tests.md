Tests can be executed with `make` or directly using `go test ./internal/...`.

```sh
make test
```

These make targets are currently defined for tests:
- `test`: Executes all tests found in `internal/` with a timeout of 20 min and verbose output
- `test-fast`: Executes only fast tests found in `internal/` with a timeout of 5 min and verbose output
- `test-race`: Same as `test` but with race condition detector (much slower) and higher timeout of 60 min
- `test-codecov`: Same as `test` but creates a coverage log in **coverage.txt** and sends it to [Codecov](https://codecov.io/gh/photoprism/photoprism) (don't use it locally)
- `test-coverage`: Same as `test` but creates a **coverage.txt** file as well as a human-readable report in **coverage.html**; timeout is elevated to 30 min

## Test Frameworks ##

Go has a really cool testing framework, it allows you to write test code using the same language, without needing to learn any library or test engine. [Go advanced testing tips & tricks](https://medium.com/@povilasve/go-advanced-tips-tricks-a872503ac859) contains a lot of useful information. We only import [testify/assert](https://github.com/stretchr/testify/tree/master/assert) to save a few lines for common assertions.

## Slow Tests ##
Slowly running tests are annoying and a good excuse not to run tests after each change. A really nice solution to this problem is to move them to `*_slow_test.go` and add a build tag at the beginning of each file. For example:

```Go
// +build slow

package photoprism
```

This way `go test` won’t include tests which have build tags by default.
In order to run those tests, you have to specify their build tag(s) as a parameter:

```Bash
go test -tags=slow
```

While unit tests should always be fast in general, our code needs to be tested with real image data. That makes it slow, especially when testing the same function with different file formats like JPEG and RAW.

## Acceptance Tests ##

User interface tests should be implemented using JavaScript (or whatever it is built with), so that frontend developers are able to run and write them without learning Go, see [#59](https://github.com/photoprism/photoprism/issues/59). Potential test libraries: https://codecept.io/ and https://funcunit.com/.

## Test Coverage ##

A coverage log file created by the Go test runner is automatically sent to [Codecov](https://codecov.io/gh/photoprism/photoprism) every time our `develop` branch was successfully built and tested on [Travis CI](https://travis-ci.org/photoprism/photoprism). Codecov provides a beautiful UI for displaying coverage reports and renders a badge showing the current test coverage:

[![Test Coverage](https://codecov.io/gh/photoprism/photoprism/branch/develop/graph/badge.svg)][coverage]

Custom settings for the report are located in [codecov.yml](https://github.com/photoprism/photoprism/blob/develop/codecov.yml). For example, `range: 50..90` means the badge will be green if our coverage is >= 90% and red if it is <= 50%.

While we are not there yet, our goal is complete coverage. Code that cannot be tested is flawed.

## Reading List ##
- [Golang version of Pact](https://github.com/pact-foundation/pact-go) - contract testing framework for HTTP APIs and non-HTTP asynchronous messaging systems
- [Integration Tests in Go](https://www.philosophicalhacker.com/post/integration-tests-in-go/) - blog post 
- [Parallelize your table-driven tests](https://rakyll.org/parallelize-test-tables/) - blog post

[coverage]: https://codecov.io/gh/photoprism/photoprism

Next: **[[Repositories, Issues and Pull Requests|GitHub]]**
 
[[Back to Development Environment|Development Environment]]