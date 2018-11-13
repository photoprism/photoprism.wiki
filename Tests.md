Tests can be executed in a terminal with make or directly using `go test ./internal/...`.

```sh
make test
```

Currently, there are four targets defined for tests:
- `test`: Executes all tests found in `internal/` with a timeout of 20 min and verbose output
- `test-race`: Same as `test` but with race condition detector (much slower) and higher timeout of 60 min
- `test-codecov`: Same as `test` but creates a coverage log in **coverage.txt** and sends it to [Codecov](https://codecov.io/gh/photoprism/photoprism) (don't use it locally)
- `test-coverage`: Same as `test` but creates a **coverage.txt** file as well as a human-readable report in **coverage.html**; timeout is elevated to 30 min

## Test Frameworks ##

Go has a really cool testing framework, it allows you to write test code using the same language, without needing to learn any library or test engine. [Go advanced testing tips & tricks](https://medium.com/@povilasve/go-advanced-tips-tricks-a872503ac859) contains a lot of useful information. We only import [testify/assert](https://github.com/stretchr/testify/tree/master/assert) to save a few lines for common assertions.

When we are doing UI acceptance tests (on the todo list), we should add some webdriver abstraction library for communicating with browsers. [Agouti](https://agouti.org/) seems to be a popular choice, although it is commonly bundled with Ginkgo and Gomega (a full featured BDD-style testing framework for Go).

## Integration / Slow Tests ##

When you have some slowly running tests, it gets annoying to wait for all the tests to complete, especially when you want to know right away whether the build runs. The solution to this problem is to move slowly running tests to `*_integration_test.go` files and add a build tag at the beginning of the file. For example:

```Go
// +build integration

package photoprism
```

This way `go test` won’t include tests which have build tags by default.
In order to run those tests, you have to specify their build tag(s) as a parameter:

```Bash
go test -tags=integration
```

## Test Coverage ##

A `coverage.txt` file created by the Go test runner is automatically sent to [Codecov](https://codecov.io/gh/photoprism/photoprism) every time our `develop` branch was successfully built and tested on [Travis CI](https://travis-ci.org/photoprism/photoprism), see `Makefile`:

```Makefile
test-codecov:
	$(GOTEST) -timeout 30m -coverprofile=coverage.txt -covermode=atomic -v ./internal/...
	scripts/codecov.sh
```

Codecov provides highly integrated tools to group, merge, archive, and compare coverage reports and render a badge showing the current test coverage:

[![Test Coverage](https://codecov.io/gh/photoprism/photoprism/branch/develop/graph/badge.svg)][coverage]

[codecov.yml](https://github.com/photoprism/photoprism/blob/develop/codecov.yml) in the photoprism repository root contains a number of configuration parameters. `range: 50..90` means the banner will be displayed green if the coverage is >= 90% and red if it is <= 50%.

## Links ##
- https://github.com/pact-foundation/pact-go - Golang version of Pact. Pact is a contract testing framework for HTTP APIs and non-HTTP asynchronous messaging systems.
- https://www.philosophicalhacker.com/post/integration-tests-in-go/ - Integration Tests in Go

[coverage]: https://codecov.io/gh/photoprism/photoprism

Next: [[GitHub]]