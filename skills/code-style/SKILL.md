---
name: code-style
description: Use when writing or editing code, especially PHP, JavaScript, HTML, and CSS, including WordPress themes and plugins. Keeps code minimal, modern, and consistent.
---

# Code style

## General

- Smallest correct solution. Prefer zero dependencies.
- Readable over clever. Plain names, short functions.
- Delete dead code, unused branches, and commented-out blocks.
- Tabs for indentation.
- Match the existing style of the file being edited.

## PHP

- Use the latest stable PHP and keep compatibility current.
- Follow WordPress coding standards in WordPress themes and plugins: naming, escaping, sanitizing, nonces, and hooks.
- Escape output, sanitize input.

## JavaScript

- Modern vanilla JavaScript. No framework unless the project already uses one.
- No build step unless it earns its place.

## HTML and CSS

- Semantic HTML.
- Plain CSS. No CSS framework unless already in use.

## Databases

- MariaDB for server databases. SQLite for local or on-device apps.
