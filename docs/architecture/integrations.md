# Integrations

This document describes the external APIs rmu-mfe-wiki consumes. It is intended for developers of the project and of the systems around it.

## Overview

The remote calls no API. Its guides and images are part of the bundle, so the only requests it causes are for its own files: `wiki-app.js`, the chunks and the images, served by its container through the gateway.

Two things reach the wiki from outside, both through the shell:

- The language. The wiki shows each guide in the language of the i18next instance it shares with the shell.
- The interface texts, such as the title of the wiki and the names of the sections. They are translation keys of `locales/common_{en,es}.json` in rmu-mfe-assets, which the shell loads.

## Consumed APIs

Not applicable. The project sends no request to an API, so there is no contract under `docs/apis/consumed/`.
