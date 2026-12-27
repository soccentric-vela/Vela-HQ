# Getting started

## Prerequisites

- Docker with Compose, Python 3 and Node.js (`make doctor` checks them)

## Build

```sh
make install
make build   # Docker images
```

## Run

```sh
make run
make seed EMAIL=you@example.com
make logs
make stop
make db-down
```

## Test

Start the databases first:

```sh
make db-up
make test
make lint
```

## Troubleshooting

- The older overview links `PLAN.md` and `ARCHITECTURE.md`, which are not in this repository.
