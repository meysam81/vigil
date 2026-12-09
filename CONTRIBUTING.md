# Contributing

Thanks for looking. vigil is a small project with one maintainer, so a little coordination saves
both of us time.

- **Bugs:** open an issue with what you did, what you expected and what happened. A fix is welcome
  as a pull request.
- **Features:** open an issue first. Not every idea fits, and it is better to find out before you
  write the code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Run it locally

You need Go and Docker.

```sh
docker compose up -d          # a Redis on localhost:6379
REDIS_HOST=localhost go run . # the collector on :8080
go run . sample --random | curl -i -X POST -H 'Content-Type: application/reports+json' --data-binary @- http://localhost:8080
```

## Pull requests

- Keep a pull request to one change, with tests for what it changes.
- Run `go test ./...` and `golangci-lint run` before you push. `just pre-commit-run` runs every
  hook CI runs.
- Write commit messages as [Conventional Commits](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`): releases and the changelog are generated from them.

## License

By contributing you agree that your contribution is licensed under the
[Apache License 2.0](LICENSE), the license of this project.
