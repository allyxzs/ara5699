# Safety Atlas · ARA 5699

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5699/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Safety Atlas logo">

**Hub ara5699 Safety Atlas: catálogo trilíngue dos 99 agents da família 56xx com busca e filtros por tema e papel.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Hub ara5699 Safety Atlas: catálogo trilíngue dos 99 agents da família 56xx com busca e filtros por tema e papel. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Busque por número, nome, tema ou papel em qualquer dos três idiomas; os filtros combinam com a busca de texto.
- 99 agents ara5600-ara5698 mais este hub: ara5600-ara5601 publicados pela Lume, ara5650-ara5698 lote de resgate, ara5602-ara5649 pendências explícitas até publicarem.
- Progresso é informação, não pressão: uma semana de segurança mais lenta é dado para o plano, e ensaiar com calma vem antes da pressa para o prazo. Em emergência, ligue primeiro para o número local de emergência.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre sua casa, rotinas, saúde ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:56990> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Agents no catálogo** = `99.0`
- **Agents catalogados com nomes reais** = `51.0`
- **Agents revisados por passada** = `20.0`
- **Passadas de revisão planejadas** = `5.0`

Saídas:

- **Agents ainda aguardando publicação**: `48.0`
- **Necessário por passada**: `9.6`
- **Projeção de catalogados**: `99.0`
- **Percentual catalogado (%)**: `51.515151515151516`

```console
$ ./bin/ara5699 demo
Safety Atlas
{"agent": "ara5699", "name": "Safety Atlas", "inputs": [99.0, 51.0, 20.0, 5.0], "result": [48.0, 9.6, 99.0, 51.515151515151516]}
$ ./bin/ara5699 calculate 99.0 51.0 20.0 5.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5699","port":56990}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Sua casa, rotinas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Ensina só prevenção e preparo e não substitui serviços de emergência nem profissionais qualificados. Em emergência, ligue primeiro para o número local de emergência. 99 agents ara5600-ara5698 mais este hub: ara5600-ara5601 publicados pela Lume, ara5650-ara5698 lote de resgate, ara5602-ara5649 pendências explícitas até publicarem.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (56xx · Segurança & Primeiros Socorros, educativo).
