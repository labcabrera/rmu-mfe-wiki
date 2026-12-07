# Configuration

This document describes how rmu-mfe-wiki is configured and lists every configuration variable it reads. It is intended for developers and for whoever deploys the project.

## Configuration sources

No address is compiled into the bundle. The code reads its settings from `window.__RMU_CONFIG__`, an object a small script, `env-config.js`, sets before the application runs. Webpack rewrites every `process.env.<KEY>` of this project and of the shared library into a read of that object, for the keys listed in `public/env-config.template.js`.

Which `env-config.js` applies depends on where the remote runs:

1. Inside the shell, which is how readers reach it, the `env-config.js` of the shell applies. The values of this project are not read.
2. In the container image, nginx renders `env-config.js` from `public/env-config.template.js` with the `RMU_` environment variables of the container, when it starts.
3. In the dev server, `/env-config.js` is generated from `.env.<mode>` and then `.env`.

A key that is not set is an empty string.

The wiki needs almost no configuration: its guides and images are in the bundle, and the chunks and images load from wherever `wiki-app.js` was loaded (`publicPath: 'auto'`). The code of `src/` reads no configuration key.

## Profiles and environments

The project has no profiles. The same image runs in every environment. Locally, `.env` is copied from `.env.example`.

## Secrets

The project has no secrets. Everything in `env-config.js` is sent to the browser, so only public values belong there.

## Configuration variables

Runtime variables, read in the browser:

| Name | Description | Type | Required | Default | Secret |
| --- | --- | --- | --- | --- | --- |
| `RMU_MFE_ASSETS_URI` | Base URL of the static images and translations. Listed because the shared library reads it; the code of this project does not. | URI | No | - | No |

This is the only key of `public/env-config.template.js`. The shared library reads more keys (`RMU_MFE_MEDIA_URI` and the `RMU_API_*_URI` addresses), which are not listed there, so webpack does not rewrite them in this bundle. The wiki uses none of the library code that needs them: it calls no API and resolves the images of the guides itself.

Build and development variables:

| Name | Description | Type | Required | Default | Secret |
| --- | --- | --- | --- | --- | --- |
| `PORT` | Port of the dev server. | Integer | No | `8085` | No |

The shell finds this remote through its own variable `RMU_MFE_WIKI_PUBLIC_PATH` (`/mfe/wiki/` in the stack of rmu-platform), which belongs to the configuration of the shell, not of this project.
