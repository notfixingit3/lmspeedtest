# TODO

## Revisit later (Dec 12, 2026)

- **golangci-lint in CI** — deferred. `.golangci.yml` (`default: all`) currently reports ~97 existing issues with golangci-lint v2 (exhaustruct_v5, errchkjson, maintidx, etc.), so it is not in `ci.yml`. Fix or trim the config, then add `golangci/golangci-lint-action`.
