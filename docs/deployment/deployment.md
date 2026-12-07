# Deployment

This document describes how rmu-mfe-wiki is built, released and deployed. It is intended for developers and for whoever operates the project.

## Deployable unit

A container image, `labcabrera/rmu-mfe-wiki`. It is nginx serving the production bundle: `wiki-app.js`, its chunks, the images of the guides and `env-config.js`. It listens on port 80 and publishes no port of its own: the gateway of rmu-platform serves it under `/mfe/wiki/`.

The guides are part of the bundle, so the image carries the content of the commit it was built from. Publishing a new or changed guide means building and deploying a new image.

The shared library is also compiled into the bundle. The image build takes it from a sibling checkout, passed as the named build context `shared-lib`, so the version of the library an image carries is the one of that checkout when it was built.

`make docker-build` runs a plain `docker build`, so the image is built for the platform of the machine that builds it.

## Pipeline

| Stage | Trigger | Purpose |
| --- | --- | --- |
| Check | Push to `develop` or `master`, and pull requests | Builds the shared library from its `develop` branch, installs, lints, type-checks, runs the unit tests and the translation check, and builds the bundle. |
| Release | `make create-release`, run by hand from a clean `develop` | Merges into `master`, computes the version from the commits, tags it, updates `CHANGELOG.md`, moves `develop` to the next `-SNAPSHOT` and pushes. `RELEASE_BUMP=patch\|minor\|major` forces the kind of version. |
| Publish | `make docker-push IMAGE_TAG=<version>`, run by hand | Builds the image and pushes it to Docker Hub. |

## Environments

| Environment | Purpose | Promotion trigger |
| --- | --- | --- |
| Local | Development, with the stack of rmu-platform, which uses the tag `local` of this image by default. | `make docker-build` here, or `make build-local` in rmu-platform. |
| Production | The public deployment, with the Compose files of rmu-platform. | The version of the image is set by hand in the environment file of rmu-platform, as `RMU_MFE_WIKI_VERSION`. |

The project has no Compose file of its own.

## Configuration per environment

The image is the same in every environment. Inside the shell the runtime configuration of the shell applies, so this container needs no setting of its own to work. See [Configuration](../architecture/configuration.md).

## Release and rollback

Versions follow Semantic Versioning and are computed by semantic-release from Conventional Commits. Tags have no `v` prefix. A release is deployed by setting its version in rmu-platform and starting the container again.

The entry file `wiki-app.js` is always revalidated by the browser. The chunks and the images of the guides carry the hash of their content in their name and are cached for good, so a new version is picked up on the next load of the page. A file that does not exist is answered with a `404`. To roll back, set the previous version in rmu-platform and start the container again.

The remote must stay compatible with the shell that loads it: the libraries they share as singletons and the route it is mounted under. The links between guides are built for `/wiki`, so a change of that route is released together with the shell.
