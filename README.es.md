# Safety Atlas · ARA 5699

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Safety Atlas logo">

**Hub ara5699 Safety Atlas: catálogo trilingüe de los 99 agentes de la familia 56xx con búsqueda y filtros por tema y rol.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Hub ara5699 Safety Atlas: catálogo trilingüe de los 99 agentes de la familia 56xx con búsqueda y filtros por tema y rol. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Busca por número, nombre, tema o rol en cualquiera de los tres idiomas; los filtros se combinan con la búsqueda de texto.
- 99 agentes ara5600-ara5698 más este hub: ara5600-ara5601 publicados por Lume, ara5650-ara5698 lote de rescate, ara5602-ara5649 pendientes explícitos hasta publicarse.
- El progreso es información, no presión: una semana de seguridad más lenta es un dato para el plan, y ensayar con calma va antes que la prisa por el plazo. En una emergencia, llama primero al número local de emergencia.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, rutinas, salud o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:56990> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Agentes en el catálogo** = `99.0`
- **Agentes catalogados con nombres reales** = `51.0`
- **Agentes revisados por pasada** = `20.0`
- **Pasadas de revisión planificadas** = `5.0`

Salidas:

- **Agentes aún esperando publicación**: `48.0`
- **Necesario por pasada**: `9.6`
- **Proyección de catalogados**: `99.0`
- **Porcentaje catalogado (%)**: `51.515151515151516`

```console
$ ./bin/ara5699 demo
Safety Atlas
{"agent": "ara5699", "name": "Safety Atlas", "inputs": [99.0, 51.0, 20.0, 5.0], "result": [48.0, 9.6, 99.0, 51.515151515151516]}
$ ./bin/ara5699 calculate 99.0 51.0 20.0 5.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5699","port":56990}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu casa, rutinas y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Enseña solo prevención y preparación y no reemplaza a los servicios de emergencia ni a profesionales calificados. En una emergencia, llama primero al número local de emergencia. 99 agentes ara5600-ara5698 más este hub: ara5600-ara5601 publicados por Lume, ara5650-ara5698 lote de rescate, ara5602-ara5649 pendientes explícitos hasta publicarse.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (56xx · Seguridad y Primeros Auxilios, educativo).
