# AGENTS.md — Nowa Fouma

Guide for AI agents (Claude Code, Cursor, Codex…) working in this repo. In Claude Code, the workspace and category
rules load from the `CLAUDE.md` files above this folder; this file covers only what's specific here.

## What this is

A static web hub (Polish UI): a 3D dashboard menu with login, a wiki, a forum, a link library, YouTube in a 3D TV and
a small 3D lobby game. Built on [cipeczka2132323/nowestruktury](https://github.com/cipeczka2132323/nowestruktury)
(git remote `upstream`). Hosted on GitHub Pages from `main` / root: https://nari-trash.github.io/nowa-fouma/

## Commands

| Command | What |
|---|---|
| `python -m http.server 8080` | Serve the site locally at http://localhost:8080 |

No build: push to `main` and Pages publishes it.

## Layout

The file table in `README.md` (from the base repo) lists every page and script.

## Rules

- **No build step.** Plain HTML, CSS and JS; keep links relative so the site works under `/nowa-fouma/` on Pages.
- **No `CNAME`.** The base repo's custom domain (nowestruktury.pl) belongs to it; this site stays on github.io.
- **Shared Supabase.** `common.js` points at the base repo's Supabase project, so accounts, wiki, forum and library
  are shared with it. Keep `EMAIL_DOMAIN` as it is: it's the fake e-mail suffix existing accounts log in with, not a URL.
