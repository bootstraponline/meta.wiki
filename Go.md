## Code format, lint, and errcheck

- `go fmt`
- [golint](https://github.com/golang/lint)
- [errcheck](https://github.com/kisielk/errcheck)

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