# Repository Guidelines

## Project Overview

GoToCapital is an early-development, independent fork of [GoToSocial](https://codeberg.org/superseriousbusiness/gotosocial). It is a lightweight, self-hosted Go social network server for individuals and small communities. See [README.md](README.md) for the project principles, feature status, and roadmap.

The inherited server federates via ActivityPub and provides a partially Mastodon-compatible client API, public web pages, and user and instance settings. It supports SQLite and PostgreSQL, and includes inherited Docker deployment support.

## Product Direction

- Keep deployment simple on low-cost hardware. Preserve SQLite support, low resource use, and compatibility with the Fediverse and existing Mastodon clients. Do not require cloud services.
- The integrated Phanpy-based web client, extended administration dashboard, AI features, personalized feeds, and advanced customization are planned. Do not describe them as available.
- Keep AI opt-in. The server must work without an AI provider, and the chronological timeline must remain available.
- Independent releases and installation instructions are in preparation. Use upstream documentation for inherited features. Do not migrate a production GoToSocial instance without a verified backup and documented migration path.

**Upstream contribution rule:** The GoToSocial template at `.gitea/pull_request_template.md` requires authors to confirm that they did not use AI to create changes, including documentation. Do not submit AI-generated changes to GoToSocial or make that declaration.

## Architecture & Data Flow

`cmd/gotosocial/main.go` builds the Cobra CLI. For `server start`, `cmd/gotosocial/action/server/server.go` creates shared state, injects services into processors, starts workers, and registers HTTP routes.

Trace a follow request before adding a similar endpoint:

1. `internal/api/client/accounts/follow.go` checks authorization, parses the target ID, binds input, and calls `m.processor.Account().FollowCreate`.
2. `internal/processing/account/follow.go` applies account rules, saves the follow request, and queues work. The handler returns the relationship without waiting for federation.
3. `internal/processing/workers/fromclientapi.go` dispatches the queued message. Use the existing worker queues for asynchronous side effects rather than starting a goroutine in the handler.

## Key Directories

- `internal/db/` defines database interfaces. `internal/db/bundb/` implements them for SQLite and PostgreSQL. Schema changes belong in `internal/db/bundb/migrations/`.
- `internal/gtsmodel/` holds persistent models. Keep API payloads in `internal/api/model/` and conversions in `internal/typeutils/`.
- `web/template/` holds server-rendered templates. Edit styles and scripts in `web/source/`, not generated bundles in `web/assets/dist/`.
- `testrig/` provides Go fixtures and test services. `test/` contains shell checks.

## Development Commands

Run from the repository root:

```sh
./scripts/build.sh                         # Build ./gotosocial
DEBUG=1 ./scripts/build.sh                 # Include the test server
DEBUG=1 ./gotosocial testrig start         # Seed an in-memory SQLite database
go test ./internal/admin -run TestActionsTestSuite
go fmt ./...
golangci-lint run
```

Build web assets separately. From `web/source/`, run `yarn install --frozen-lockfile` and `yarn ts-patch install`. Then run `yarn lint` and `yarn build`. Use `yarn dev` to rebuild on changes.

## Code Conventions & Common Patterns

- Follow local `New` constructors, domain `Processor` methods, and `...Handler` names. Pass dependencies explicitly. Fields in `state.State` can be unset during startup. Check initialization order in the server entry point.
- Pass the request context through processing and database calls. Return early on errors. Use `gtserror.WithCode` for status and client-safe text, then call `apiutil.ErrorHandler` in the handler.
- In `web/source/settings/`, use `gtsApi` for RTK Query requests. `redux/store.ts` persists only the login slice.

## Important Files

- For new settings, update `internal/config/config.go`, `internal/config/defaults.go`, and `example/config.yaml`. Regenerate accessors with `go run ./internal/config/gen/ -out ./internal/config/helpers.gen.go`.
- After API annotation changes, follow **Updating Swagger docs** in `CONTRIBUTING.md`. Commit `docs/api/swagger.yaml` only. The copy at `web/assets/swagger.yaml` is an ignored build artifact.
- `.woodpecker/pr.yaml` defines CI checks. `.golangci.yml` defines Go lint rules.

## Runtime/Tooling Preferences

Use Go 1.26.10 as specified in `go.mod` and the checked-in `vendor/` dependencies. The build script disables CGO and reads the version from Git tags. Set `VERSION=dev` if tags are unavailable. Use Node.js and Yarn Classic with `web/source/yarn.lock` for the frontend.

## Testing & QA

- Add regression tests beside the changed code in `*_test.go`. Follow nearby `testify/suite` tests. Pair `testrig.SetupTestStructs` with `testrig.TearDownTestStructs` per test. Use `testrig.WaitFor` for asynchronous results instead of fixed sleeps.
- Start with the affected package. `go test ./...` uses SQLite by default. `./scripts/test.sh` runs both SQLite and PostgreSQL. Use a disposable PostgreSQL database and keep `-p 1` for serial package execution. Test database changes on both engines.
- Run `./test/envparsing.sh` for CLI or configuration changes and `./test/swagger.sh` for API changes. For web changes, run both lint and build.
