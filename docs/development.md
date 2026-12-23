# Development

This package holds the buzzer's rules (`BuzzerCore`), the phone page (`BuzzerWebPage`) and the
self-hosted server. How to run a server for real games is in [self-hosting.md](self-hosting.md).

## Build and test

```sh
swift test                                # all package tests (macOS or Linux)
MACPARDY_HOST_TOKEN=dev-token-0123456789 swift run macpardy-buzzer-server --log-level debug
node scripts/smoke-test.mjs http://127.0.0.1:8472 dev-token-0123456789
```

`scripts/smoke-test.mjs` plays a short game against a running server: a test host opens a
room, a phone joins and buzzes, the host drops and resumes, and the room is closed. Point
it at `https://…` to check a deployment end to end (Node 22+).

| Target | |
|---|---|
| `BuzzerCore` | One room's rules, no I/O. Used by the app and the server |
| `BuzzerWebPage` | `buzzer.html` |
| `BuzzerHostProtocol` | Mac ↔ server messages |
| `BuzzerHub` | Many rooms, host sessions, grace period, config. No I/O |
| `BuzzerServerNIO` | HTTP and WebSocket transport on SwiftNIO |
| `macpardy-buzzer-server` | The executable (`healthcheck` subcommand for Docker) |

## Using it from the app

The Macpardy app depends on this package (`BuzzerCore`, `BuzzerHostProtocol`, `BuzzerWebPage`)
through a pinned version, set in the app's `Project.swift`. Changing the phone protocol or the
host protocol here means releasing a new version and bumping the pin in the app, and updating
the protocol doc in the app repo.

Protocol details: [buzzer-protocol.md](https://github.com/liljimmyk99/Macpardy/blob/master/docs/buzzer-protocol.md#self-hosted-server).

## Releasing

Bump `VERSION` in its own PR, merge it, then run the **Release** workflow on `master`. It
tests, pushes the image to GHCR as `ghcr.io/liljimmyk99/macpardy-buzzer-server:<version>` and
`:latest`, and tags the commit `<version>` (the tag the app pins).
