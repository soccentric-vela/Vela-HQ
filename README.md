# Vela-HQ

## Overview

Vela-HQ is the cloud fleet-management application for Vela devices: a Python API, a gRPC agent gateway and a Vue web app. It runs on a server with Postgres, MinIO, Redis and Keycloak under Docker Compose.

## How it fits

![How Vela-HQ fits in](docs/diagrams/system.drawio.svg)

No direct code connection to the other repositories was confirmed: the gateway defines its own protocol in `proto/velahq/agent.proto`, and the repository includes a scripted test client in place of a device agent.

## Getting started

See [Getting started](docs/getting-started.md).
The earlier README is kept in [docs/overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
