# Theatre Improvisation Guide · ARA 4758

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4758/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4758/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Theatre Improvisation Guide logo">

**Interactive theatre improvisation guide with educational guidance, myths and truths and FAQs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Interactive theatre improvisation guide with educational guidance, myths and truths and FAQs. The demo is offline and deterministic: same input, same output, every time.

- Teach the first playable step, not the whole play: beginners learn by doing one scene well, with the guide open beside the stage.
- Yes, and: accept the offer before adding yours, make your partner look good, and end the scene one beat before it explains itself.
- Progress is information, not pressure: a slower rehearsal week is data for the plan, and rest and warm-up come before speed to the premiere.
- Everything stays on this device: export a local JSON backup you control; nothing about your productions or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:47580> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Topics to learn (improv games)** = `34.0`
- **Topics already covered** = `8.5`
- **Topics per week** = `1.0`
- **Weeks of study** = `7.0`

Outputs:

- **Topics left**: `25.5`
- **Needed per week**: `3.64`
- **Projected covered**: `15.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4758 demo
Theatre Improvisation Guide
{"agent": "ara4758", "name": "Theatre Improvisation Guide", "inputs": [34.0, 8.5, 1.0, 7.0], "result": [25.5, 3.64, 15.5, 25.0]}
$ ./bin/ara4758 calculate 34.0 8.5 1.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4758","port":47580}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your stage data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. Protected plays and texts appear only as short excerpts with credit; check performance rights before staging any work that is not yours. Yes, and: accept the offer before adding yours, make your partner look good, and end the scene one beat before it explains itself.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (47xx · Theatre, Stage & Performance).
