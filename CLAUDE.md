# Project Context for Claude Code

## Project
Nerdes — landing page estática de la comunidad de builders en Santiago, Chile

## Owner
Renato Antonio — https://github.com/RenatoAntonioCL/how-i-work

## Stack
HTML · CSS (inlined en index.html) · Google Fonts · Vercel

## Structure
Un solo archivo `index.html` con CSS inlined. Sin frameworks, sin JS de aplicación.
El ícono `nerdes.png` vive en la raíz junto a `index.html`.

## Non-negotiables
- Branch protection on main — no direct pushes
- CI debe estar verde antes de merge
- No secrets en código — variables de entorno siempre
- Cada decisión significativa tiene su ADR
- Semantic versioning

## Conventions
- Commit format: type(scope): description (Conventional Commits)
- Branch format: feat/description, fix/description, docs/description
- PR template: .github/pull_request_template.md
- Commits NUNCA incluyen líneas `Co-Authored-By` — nunca
- Todo el contenido en español neutro

## Current focus
Conectar el link real del formulario Tally y hacer el primer deploy en Vercel con dominio nerdes.net

## What to avoid
- Agregar JavaScript de aplicación — ver ADR-0001
- Frameworks CSS o JS — ver ADR-0001
- Fragmentar en múltiples archivos HTML
- Placeholders en código embarcado (TODO, changeme, fix later)
