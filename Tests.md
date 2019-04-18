> In any process, obsessing about the wait times will yield greater improvements than practically anything else, for longer than you might think. Automation, simplification, etc. are implementation details of that obsession.<br>— <cite>Dan North</cite>

To run all unit tests, type `make test` or `go test ./internal/...` in a terminal.

These `make` targets are currently defined for tests:
- `test`: Executes all tests found in */internal* with a timeout of 20 min and verbose output
- `test-short`: Executes only fast tests found in */internal* with a timeout of 5 min and verbose output
- `test-race`: Same as `test` but with race condition detector (much slower) and higher timeout of 60 min
- `test-codecov`: Same as `test` but creates a coverage log in *coverage.txt* and sends it to [Codecov](https://codecov.io/gh/photoprism/photoprism) (don't use it locally)
- `test-coverage`: Same as `test` but creates a *coverage.txt* file as well as a human-readable report in *coverage.html*; timeout is elevated to 30 min

You can run single tests via `go test -run` in a package directory, e.g. */internal/photoprism*:

```
$ go test -run NameOfTest
```

See [docs](https://golang.org/pkg/testing/#hdr-Subtests_and_Sub_benchmarks) for more info.

## Test Frameworks ##

Go comes with a cool testing framework, it allows you to write test code using the same language, without needing to learn any library or test engine. [Go advanced testing tips & tricks](https://medium.com/@povilasve/go-advanced-tips-tricks-a872503ac859) contains a lot of useful information. We only import [testify/assert](https://github.com/stretchr/testify/tree/master/assert) to save a few lines for common assertions.

Todo: Use a SQL mock driver to test database interactions, for example https://github.com/DATA-DOG/go-sqlmock.

## Slow Tests ##
Slowly running tests are annoying and a good excuse not to run tests after each change. A nice solution to this problem is to move them to `*_slow_test.go` and add a build tag at the beginning of each file. For example:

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

Slow tests and benchmarks can also be skipped using the `-short` flag:

```go
func TestTimeConsuming(t *testing.T) {
    if testing.Short() {
        t.Skip("skipping test in short mode.")
    }
    ...
}
```

To execute:

```
go test -short
```

## Acceptance Tests ##

User interface tests should be implemented using JavaScript (or whatever it is built with), so that frontend developers are able to run and write them without learning Go, see [#59](https://github.com/photoprism/photoprism/issues/59). Potential test libraries: 
- https://devexpress.github.io/testcafe/
- https://codecept.io/
- https://funcunit.com/
- https://www.browserstack.com/
- http://nightwatchjs.org/ (used by [Mozilla's Coral Project](https://github.com/coralproject/talk))

*Todo: We need to compare those options before starting to work on a test suite.*

Next: **[[Issues]]**

[[Back to Getting Started|Getting Started]]