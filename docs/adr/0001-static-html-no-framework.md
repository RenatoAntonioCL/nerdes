# ADR-0001: HTML + CSS estático sin frameworks

**Date:** 2026-06-16
**Status:** Accepted

## Context

Nerdes necesita una landing page para presentar la comunidad y capturar postulaciones. El sitio es puramente informativo — una página, sin interacción dinámica, sin autenticación, sin datos propios. El único flujo de usuario es leer y hacer click en el CTA hacia un formulario externo (Tally.so).

## Decision

Usar HTML + CSS estático en un solo archivo `index.html`, sin frameworks de JavaScript ni preprocesadores CSS. Deploy en Vercel como sitio estático.

## Consequences

### Positive
- Cero dependencias — nada que mantener, actualizar ni romper
- Carga instantánea desde CDN de Vercel
- Sin superficie de ataque de dependencias
- Cualquier editor puede modificarlo sin setup

### Negative
- Si el sitio crece (múltiples páginas, interactividad real), habrá que migrar

### Neutral
- Google Fonts se carga via CDN externo — decisión de estilo, no de arquitectura
- Si el formulario Tally requiere integración más profunda en el futuro, se evalúa en ese momento
