# Safety Atlas · ARA 5699

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Safety Atlas logo">

**Hub ara5699 Safety Atlas: trilingual catalog of the 99 agents of the 56xx family with search and filters by theme and role.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Hub ara5699 Safety Atlas: trilingual catalog of the 99 agents of the 56xx family with search and filters by theme and role. The demo is offline and deterministic: same input, same output, every time.

- Search by number, name, theme or role in any of the three languages; filters combine with the text search.
- 99 agents ara5600-ara5698 plus this hub: ara5600-ara5601 published by Lume, ara5650-ara5698 rescue batch, ara5602-ara5649 explicit pending entries until published.
- Progress is information, not pressure: a slower safety week is data for the plan, and rehearsing calmly comes before speed to the deadline. In an emergency, call your local emergency number first.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, routines, health or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:56990> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Agents in the catalog** = `99.0`
- **Agents catalogued with real names** = `51.0`
- **Agents reviewed per pass** = `20.0`
- **Review passes planned** = `5.0`

Outputs:

- **Agents still awaiting publication**: `48.0`
- **Needed per pass**: `9.6`
- **Projected catalogued**: `99.0`
- **Catalogued share (%)**: `51.515151515151516`

```console
$ ./bin/ara5699 demo
Safety Atlas
{"agent": "ara5699", "name": "Safety Atlas", "inputs": [99.0, 51.0, 20.0, 5.0], "result": [48.0, 9.6, 99.0, 51.515151515151516]}
$ ./bin/ara5699 calculate 99.0 51.0 20.0 5.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5699","port":56990}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your home, routines and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It teaches prevention and preparedness only and does not replace emergency services or qualified professionals. In an emergency, call your local emergency number first. 99 agents ara5600-ara5698 plus this hub: ara5600-ara5601 published by Lume, ara5650-ara5698 rescue batch, ara5602-ara5649 explicit pending entries until published.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (56xx · Safety & First Aid, educational).
