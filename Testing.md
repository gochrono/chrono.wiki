To ensure nothing gets broken between releases, Chrono uses the best tools and standards for testing.


## Unit Testing ##

Chrono uses the built in `go test` for running unit tests. We also use the amazing [stretchr/testify](https://github.com/stretchr/testify) package for assertions in the unit tests.

## Integration Testing ##

For testing the actual command line interface, Chrono uses Cucumber & Aruba