# Architecture

## Overview

Nerdes es una landing page estática de una sola página. Sin backend, sin base de datos, sin JavaScript de aplicación. El único propósito es presentar la comunidad y capturar postulaciones a través de un formulario externo (Tally.so).

## Structure

```
nerdes/
├── index.html          # Página única — markup + CSS inlined
├── nerdes.png          # Ícono hero (laptop con lentes, blanco sobre negro)
├── CONTEXT.md
├── ARCHITECTURE.md
├── CHANGELOG.md
├── .github/
│   ├── workflows/
│   │   └── ci.yml      # Lint HTML + detección de secretos
│   └── pull_request_template.md
└── docs/
    └── adr/
        └── 0001-static-html-no-framework.md
```

## Key decisions

| Decision | ADR |
|----------|-----|
| HTML + CSS estático sin frameworks | [ADR-0001](./docs/adr/0001-static-html-no-framework.md) |

## Contracts

- **CTA → Tally.so**: el botón abre el formulario externo en nueva pestaña. No hay integración técnica — es un `<a href>` simple.
- **Assets**: `nerdes.png` debe estar en la raíz junto a `index.html` para que la ruta relativa `src="nerdes.png"` funcione en Vercel.

## Data flow

```
Usuario → index.html (Vercel CDN) → click CTA → Tally.so (externo)
```

No hay flujo de datos interno. Toda la lógica de postulación vive en Tally.
