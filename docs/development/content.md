# Content

This document describes how the guides of the wiki are stored and how one is added, edited or translated. It is intended for whoever writes guides and for developers working on the project.

The guides are in `content/`, not in `docs/`: `docs/` holds the documentation of the project, which the wiki does not publish.

## Layout

| Path | What it holds |
| --- | --- |
| `content/<language>/<section>/<page>.md` | One guide in one language. The language is a two-letter code (`es`, `en`). Section and file names use letters, digits, dashes and underscores. |
| `content/images/<section>/<file>` | Images of the guides of a section: SVG, PNG, JPEG, GIF or WebP. |
| `content/images/<language>/<section>/<file>` | Optional version of an image for one language, for images that contain text. It is used first when the guide is shown in that language. |

Spanish (`es`) is the reference language: every guide exists in it, and the translations come from it. A file without a Spanish version at the same path is left out of the wiki.

The index is built from the files when the bundle is built. Adding a file adds the guide: no list of pages is kept by hand. A guide is published at `/wiki/<section>/<page>`, with the name of the file without `.md`.

The wiki has two sections today, `getting-started` and `combat`.

## Header of a guide

Every guide starts with a header between `---` lines, with one `key: value` per line:

```markdown
---
title: Closing, charging and melee
summary: One line for the card in the index.
order: 10
source: es@05cf15da554c2b
---
```

| Key | Meaning | Default |
| --- | --- | --- |
| `title` | Title of the card in the index and of the breadcrumb. | Empty |
| `summary` | Text of the card in the index. | Empty |
| `order` | Position of the guide in its section, lower first. Guides with the same order are sorted by title. The order of the Spanish version is the one that counts. | `1000` |
| `source` | Translations only: the Spanish page it was translated from, as `es@<hash>`. | - |

The header only takes plain strings and numbers. Quotes around a value are removed.

## Writing rules

- Explain the rules in your own words, with invented characters. Cite the section of the book ("Core Law §8.2"), never its text or its tables: this repository is public.
- GitHub Flavored Markdown is supported: tables, strikethrough and task lists. Raw HTML is not rendered.
- A link to another guide is a relative path to its `.md` file, such as `../combat/closing-and-melee.md` or `other-page.md#part`. It becomes a wiki route.
- An image is referenced as `images/<section>/<file>`, whatever the language of the guide. Images are stretched to the width of the text.
- A heading that is linked to carries an id that is the same in every language: `## Parar al que viene {#parry-incoming}`. Without it, the id is the text of the heading in lowercase, without accents and with dashes, so it changes with the language.
- The `##` headings of a guide form its table of contents, shown beside the text on wide screens when there is more than one.

## Adding a guide

1. Write the Spanish version in `content/es/<section>/<page>.md`, with its header.
2. Put its images in `content/images/<section>/`.
3. Check it in the browser. The dev server watches `content/`, so a saved change reloads the page. See the `README.md` for how to start it.
4. Translate it in `content/en/<section>/<page>.md`, with the same file name, and set its `source`. `make check-translations` prints the current hash of every Spanish page, ready to copy.
5. Run `make check-translations` and `pnpm test`.

A guide reaches the readers with a new image of the project: the content is part of the bundle. See [Deployment](../deployment/deployment.md).

## Adding a section

A section is a folder. A new one also needs:

- Its name and description as the translation keys `wiki-section-<section>` and `wiki-section-<section>-description`, in `locales/common_en.json` and `locales/common_es.json` of rmu-mfe-assets.
- Its place in `SECTION_ORDER`, in `src/content/build-catalog.ts`, if it must not go last. Sections that are not listed there go after the listed ones, in alphabetical order.

## Editing and translating

The hash of a Spanish page is computed from the whole file, header included. When the page changes, the hash changes, and the translations that name the old one are outdated.

| Situation | What the reader sees | What the check does |
| --- | --- | --- |
| The guide has no version in the language of the reader | The Spanish version, with a notice. | Nothing: a missing translation is allowed. |
| The translation names an old hash, or has no `source` | The translation, with a warning and a link to the Spanish original (`?lang=es`). | `make check-translations` fails. |
| A translation has no Spanish page | Nothing: the guide is left out. | `make check-translations` fails. |

After changing a Spanish page, bring its translations up to date and copy the new hash into their `source`. `?lang=<language>` in the address shows a given version of a guide.

`make check-translations` also runs in CI, so a commit that changes a Spanish page without its translations fails the build.
