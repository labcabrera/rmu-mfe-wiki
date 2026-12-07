# rmu-mfe-wiki

[![License](https://img.shields.io/badge/license-GPL3.0-green.svg)](https://www.gnu.org/licenses/gpl-3.0.html)
[![Rolemaster](https://img.shields.io/badge/rolemaster-rmu-green.svg)](http://ironcrown.co.uk/unified-rolemaster/)

Micro frontend of RMU Engine for the public wiki: guides to play the mechanics at the table.

> [!WARNING]
> **This application is an independent fan project for Rolemaster Unified. It is not affiliated with, endorsed by, or licensed by Iron Crown Enterprises (ICE), the owners of the Rolemaster intellectual property.**
> **All Rolemaster trademarks, game systems, and materials are the property of Iron Crown Enterprises. This software is provided for personal, non-commercial use only. If you enjoy Rolemaster, please support the official publications and content from ICE.**

## Overview

rmu-mfe-wiki is the wiki of RMU Engine: guides that explain how to play the mechanics smoothly at the table, with worked examples. The guides are Markdown files of this repository, in Spanish and English, under `content/`.

It is a Webpack Module Federation remote with no page of its own. [rmu-mfe-shell](https://github.com/labcabrera/rmu-mfe-shell) loads it at runtime and mounts it under `/wiki`, open without signing in. It calls no API: the guides and their images are bundled when the project is built.

![System context](docs/diagrams/c4-context.svg)

Source of the diagram: [docs/diagrams/c4-context.puml](docs/diagrams/c4-context.puml). The project is part of [RMU Engine](https://github.com/labcabrera/rmu-platform).

## Getting started

Prerequisites:

- Node.js 24 (`nvm use`) and pnpm 10 through corepack (`corepack enable`).
- A checkout of [rmu-react-shared-lib](https://github.com/labcabrera/rmu-react-shared-lib) next to this one. The library is not published to a registry: `package.json` takes it from `../rmu-react-shared-lib`.
- Docker, to run the rest of RMU Engine from [rmu-platform](https://github.com/labcabrera/rmu-platform).

```bash
make link-shared-lib   # builds the library and installs the dependencies
make build             # production bundle in dist/
```

After a change in the library, build it again (`pnpm run build` in its checkout): this project picks it up through the link.

## Local development

`make help` lists every target. The Makefile only wraps pnpm, Docker and the script of `scripts/`.

The remote is always seen inside the shell, through the gateway of rmu-platform at http://localhost/wiki. Start the stack there (`make up`), then choose how this remote is served:

| How | Commands |
| --- | --- |
| Dev server with live reload | `cp .env.example .env`, `make start` here and `make mfe-dev s=wiki` in rmu-platform, which stops the container so that the gateway routes `/mfe/wiki/` to port 8085. `make mfe-container s=wiki` goes back to the container. |
| Container built from this checkout | `make docker-build`, which builds `labcabrera/rmu-mfe-wiki:local`, the tag the stack of rmu-platform uses by default, and `make mfe-container s=wiki` in rmu-platform to start it. |

The project builds no HTML page, so the dev server on port 8085 only serves the files of the remote: open the wiki through the shell.

The dev server also watches `content/`, so a saved guide reloads the page. How a guide is added, edited or translated is described in [docs/development/content.md](docs/development/content.md). In short: one Markdown file per guide and language in `content/<language>/<section>/`, Spanish first, with its images in `content/images/<section>/`.

The wiki follows the language of the shell. `?lang=es` in the address shows a given version of a guide.

Visible text of the interface goes through `t()`: the linter rejects literal strings. The translations are in [rmu-mfe-assets](https://github.com/labcabrera/rmu-mfe-assets), in `locales/common_{en,es}.json`.

## Configuration

No address is compiled into the bundle: the application reads its settings at runtime from `env-config.js`. Inside the shell, the configuration of the shell applies. The wiki needs almost none, because it calls no API. The variables are described in [docs/architecture/configuration.md](docs/architecture/configuration.md), and `.env.example` has the local values.

## Testing

```bash
pnpm test                 # unit tests (Vitest)
make check-translations   # every translation follows its Spanish page
pnpm run lint             # ESLint over src
pnpm exec tsc --noEmit    # type check
make build                # the bundle builds
```

See [docs/development/testing.md](docs/development/testing.md).

## Documentation

Architecture, configuration, security, content, testing and deployment: [docs/](docs/index.md). Releases and images are described in [docs/deployment/deployment.md](docs/deployment/deployment.md).
