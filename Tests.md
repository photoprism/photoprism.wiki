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

Slow tests and benchmarks can be skipped using the `-short` flag:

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
We compared the following Test-Frameworks: TestCafe, Cypress and Nightwatch.js

|Feature | TestCafe | Cypress | Nightwatch.js|
|------- | -------- | ------- |------------- |
|Supported Browsers Local | Chrome,<br> Firefox,<br> Opera,<br> Safari,<br> Internet Explorer,<br> Microsoft Edge,<br> Google Chrome Canary,<br> Chromium  |Chrome,<br> Chromium,<br> Chrome Canary,<br> Electron | Geckodriver,<br> Chromedriver,<br> Microsoft Webdriver,<br> Safaridriver|
|Supported Browsers Headless | Chrome,<br> Firefox | Electron | Problems running headless |
|Continuous Integration Support | yes | yes | yes|
|Setup | easy via npm | easy via npm | easy via npm |
|Usability | +++ |+++ | ++ |
|Speed (3 tests) |2 min (headless chrome and firefox)<br> 1 min (only chrome headless)<br> 1 min (chrome headed)|5 min (headless electron)<br> 2,5 min (chrome headed)|7 min (chrome headed)<br> headless not working |
|Stability | nice | unstable --> waiting times needed | unstable --> waiting times needed|
|Documentation | +++ | ++ | ++|
|Parallel Execution | | | |
|Notes |easy to find elements |easy to find elements |additional library needed to find selectors by text|


User interface tests should be implemented using JavaScript (or whatever it is built with), so that frontend developers are able to run and write them without learning Go, see [#59](https://github.com/photoprism/photoprism/issues/59). Potential test libraries: 
- https://devexpress.github.io/testcafe/
- https://codecept.io/
- https://funcunit.com/
- https://www.browserstack.com/
- http://nightwatchjs.org/ (used by [Mozilla's Coral Project](https://github.com/coralproject/talk))
- https://developers.google.com/web/updates/2017/04/headless-chrome

*Todo: We need to compare those options before starting to work on a test suite.*

Next: **[[Issues]]**

[[Back to Getting Started|Getting Started]]