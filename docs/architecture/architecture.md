# Architecture

This document describes how rmu-mfe-wiki is built: its architectural style, components, technology and dependencies. It is intended for developers and architects working on or reviewing the project.

## Overview

rmu-mfe-wiki is the wiki of the RMU Engine web application. It publishes guides that explain how to play the mechanics of the game at the table, with worked examples. The guides are Markdown files of this repository, in Spanish and English, with their images.

It is a micro frontend: it has no page of its own. The host application, rmu-mfe-shell, loads this project at runtime and mounts it under the `/wiki` route. Unlike the other remotes, that route asks for no sign-in, and the wiki calls no API: everything it shows is inside its bundle.

## Architectural style

The project is a Module Federation remote. Webpack builds it as the container `wiki`, with the entry file `wiki-app.js`, which exposes one module, `./WikiApp`: the React application of `src/App.tsx`. The shell declares the remote and renders that module inside its own layout and router.

React, React DOM, React Router, MUI, Emotion, the OIDC client, i18next and React Query are shared singletons: the remote uses the copies the shell has loaded, so their versions must stay compatible with those of the shell. The OIDC client and React Query are declared as shared, but the code of this project does not use them.

The content is bundled at build time. Webpack reads every `.md` file under `content/` as text and every image under `content/images/` as a file with the hash of its content in its name. There is no hand-written list of pages: `src/content/catalog.ts` collects the files, and `src/content/build-catalog.ts` builds the index from their paths and headers. Adding a file adds the page. See [Content](../development/content.md).

The application has two pages, each loaded on demand as its own chunk: the index of the wiki and one guide. The whole content is one chunk, loaded with the first of them.

The Markdown renderer, the breadcrumbs, the panels and the root of the remote come from rmu-react-shared-lib. That library is not published to a registry: `package.json` takes it from the sibling checkout, and it is compiled into the bundle of this remote.

## Context

![C4 context](../diagrams/c4-context.svg)

Source: [c4-context.puml](../diagrams/c4-context.puml). The reader opens `/wiki` in the shell, which loads this remote. The remote calls nothing from the browser except its own chunks and images. The interface texts of the wiki, such as the names of the sections, are translations the shell loads from rmu-mfe-assets.

## Components

![C4 components](../diagrams/c4-component.svg)

Source: [c4-component.puml](../diagrams/c4-component.puml).

| Component | Responsibility |
| --- | --- |
| Remote entry | Exposes the application to the shell as `wiki/WikiApp`. |
| Application and routes | Maps `/wiki` to the index and `/wiki/<section>/<page>` to a guide, and loads each on demand. Any other path shows the not-found page. |
| Index page | Lists the sections and, in each, its guides as cards with their title and summary. |
| Guide page | Shows one guide in the language of the shell, or in the one of `?lang=`. Falls back to Spanish, warns of an outdated translation and shows a table of contents on wide screens. |
| Content catalog | Indexes the Markdown files by language, section and page, orders them and tells whether a translation follows its original. |
| Link and image resolvers | Turn relative links between guides into wiki routes and image paths into the bundled files, in the language of the page when there is one. |
| Content | The guides of `content/<language>/<section>/` and the images of `content/images/`. |
| Shared library | Markdown renderer, breadcrumbs, panels, not-found page and the root of the remote, bundled into it. |

## Technology stack

| Technology | Version | Purpose |
| --- | --- | --- |
| TypeScript | 6 | Language. |
| React | 19 | UI library. |
| MUI | 9 | Component library and theme. |
| React Router | 7 | Routes inside the remote. |
| i18next | 27 | Language of the interface and choice of the version of a guide. |
| react-markdown, remark-gfm | 10, 4 | Markdown rendering, through the shared library. |
| Webpack | 5 | Build, Module Federation and bundling of the content. |
| SWC | 1 | TypeScript and JSX compilation. |
| Vitest | 5 | Unit tests. |
| pnpm | 10 | Package manager. |
| Node.js | 24 | Build runtime. |
| nginx | 1.27 | Serves the built files in the container image. |

## External dependencies

| Dependency | Type | Purpose | Reference |
| --- | --- | --- | --- |
| rmu-mfe-shell | Host application | Provides the layout, the theme, the language and the runtime configuration, and mounts the remote. | [Deployment](../deployment/deployment.md) |
| rmu-react-shared-lib | Library | Markdown renderer and UI components. | [Testing](../development/testing.md) |
| rmu-mfe-assets | Static files | Translations of the interface texts of the wiki, loaded by the shell. | [Content](../development/content.md) |

The project depends on no API and on no identity provider. See [Integrations](integrations.md) and [Security](security.md).

## Related decisions

How the frontends of RMU Engine are split and served is described in `docs/architecture/frontends.adoc` of rmu-platform. The project has no architectural decision records of its own under `docs/adr/` yet.
