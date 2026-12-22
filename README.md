# Document Fix Planner · ARA 3881

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="Document Fix Planner logo">

**Planner of accessible documents adaptations with steps, estimated costs and priorities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Planner of accessible documents adaptations with steps, estimated costs and priorities. The demo is offline and deterministic: same input, same output, every time.

- Sequence adaptations so each step unlocks the next for the people affected.
- Costs here are your estimates: get real quotes before committing a budget.
- Priority steps are the ones that remove complete blockers, not the easiest ones.
- Revisit the plan with the people who use the adaptation, not only about them.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:38810> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Adaptation steps planned** = `32.0`
- **Weeks available** = `5.0`
- **Estimated cost per step** = `200.0`
- **Priority steps first** = `7.0`

Outputs:

- **Total estimated cost**: `6400.0`
- **Steps per week**: `6.4`
- **Priority share (%)**: `21.88`
- **Days in the plan**: `35.0`

```console
$ ./bin/ara3881 demo
Document Fix Planner
{"agent": "ara3881", "name": "Document Fix Planner", "inputs": [32.0, 5.0, 200.0, 7.0], "result": [6400.0, 6.4, 21.88, 35.0]}
$ ./bin/ara3881 calculate 32.0 5.0 200.0 7.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3881","port":38810}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning and practice aid, not a professional accessibility audit and not health advice: every number is one you type, the demo is deterministic offline, and no assistive technology, screen reader, captioning or sign-language service runs inside this agent. Real accessibility is verified with disabled people using their own technology; legal duties (for example WCAG conformance claims or local accessibility law) need qualified professionals and official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (38xx · Accessibility, Inclusion & Independent Living).
