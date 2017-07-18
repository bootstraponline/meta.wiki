## Code quality

- `go fmt` formats the code
- [golint](https://github.com/golang/lint) identifies lint issues
- [errcheck](https://github.com/kisielk/errcheck) identifies unchecked errors
- `honnef.co/go/tools/cmd/unused` identifies unused code
- `honnef.co/go/tools/cmd/gosimple` identifies code that can be simplified

## Mocks & Testing

- [testify](https://github.com/stretchr/testify)
- [mockery](https://github.com/vektra/mockery)
- [simple example](https://github.com/bootstraponline/mock_test)

## Code coverage

Print coverage

- `go test -cover`

HTML coverage report

- `go test -coverprofile=coverage.out`
- `go tool cover -html=coverage.out`