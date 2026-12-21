# Contributing to ARA 2861 — Archaeologist · Manuscripts

Thank you for helping improve this local-first, trilingual history and heritage agent.

## Ground rules
- **Local-first:** the page must keep working from `index.html` without a server, account or network call. No trackers, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update all three in the same commit, keeping terms for context, stratigraphy, finds and custody consistent.
- **Context is evidence:** examples must show context recording before lifting, uncertainty marked in transcriptions, and dating as a range. Never present unprovenanced fragments as collectable.
- **Small commits:** one concern per commit with a clear message.

## Before you commit
1. Open `index.html` locally and switch through EN, PT and ES.
2. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   CI runs the same command on push and pull request.
3. Check `docs/guide.md` and `examples/scenarios.md` still agree across languages.

## Reporting problems
Open an issue with browser, language, workflow step, expected versus actual behaviour. Never paste precise locations of unprotected sites or restricted finds data.

## Português
Mantenha o caráter local-first, a paridade EN/PT/ES e o registro de contexto antes de qualquer levantamento. Antes do commit, abra `index.html`, alterne os idiomas e execute `node tests/run.mjs`.

## Español
Mantenga el carácter local-first, la paridad EN/PT/ES y el registro de contexto antes de cualquier levantamiento. Antes del commit, abra `index.html`, cambie de idioma y ejecute `node tests/run.mjs`.
