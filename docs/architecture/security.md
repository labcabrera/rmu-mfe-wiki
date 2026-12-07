# Security

This document describes how rmu-mfe-wiki authenticates users, limits what they can do and treats sensitive data. It is intended for developers and security reviewers.

## Overview

The project is a browser application served as static files. It exposes no API, calls none and stores nothing on a server. Its content is public by design: the guides are in a public repository and in a bundle anyone can download.

## Inbound authentication

Not applicable. The container serves public static files and authenticates nobody, and the shell mounts `/wiki` outside its protected routes, so a reader needs no session. A signed-in user sees the same pages.

## Authorization

Not applicable. Every reader sees every guide. There is nothing to edit from the browser: a guide changes with a commit to this repository, so who may publish is decided by the write access to the repository.

## Outbound credentials

Not applicable. The project sends no request to an API and uses no token. The OIDC client is declared as a shared library of the remote, but the code does not use it.

## Secrets management

Not applicable. The project has no secrets: its runtime configuration is public and is sent to the browser.

## Sensitive data

The project handles no personal data. It writes nothing to the browser storage and sets no cookie.

Two points concern the content itself:

- The repository is public, so the guides explain the rules in their own words and cite the section of the book. The text and the tables of the Rolemaster books are never copied. See [Content](../development/content.md).
- Raw HTML in a guide is not rendered, so a guide cannot add scripts to the page. An external link opens as written. An image whose path is not a file of `content/images/` is left as written, so a guide that referenced an external image would make the browser of the reader load it. No guide does so today.

## API security profile

Not applicable. The project calls no API. The files it serves are public and allow any origin to load them (`Access-Control-Allow-Origin: *`), which lets the shell load the remote from another origin.
