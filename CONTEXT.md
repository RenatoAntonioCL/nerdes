# Context

HOW_I_WORK_VERSION: 0.3.0

## Current state

Landing page estática lista y funcional. Muestra el ícono, nombre, tagline, sección about y botón CTA. El botón apunta a `https://tally.so` como placeholder — falta el link real del formulario.

## In progress

- Configuración inicial del repositorio (CI, documentación, metodología)
- Despliegue en Vercel con dominio nerdes.net

## Known issues

- El link del CTA apunta a `https://tally.so` en vez del formulario real de postulación
- El dominio nerdes.net aún no está registrado en NIC Chile

## Working conventions

- Todo el contenido en español neutro
- HTML + CSS estático, sin frameworks ni JS innecesario
- Un solo archivo `index.html` — no se fragmenta en componentes
- El ícono `nerdes.png` debe vivir en la raíz junto a `index.html`
- Deploy exclusivamente desde main verde en Vercel

## Next steps

1. Crear formulario de postulación en Tally.so
2. Reemplazar el link del CTA con el formulario real
3. Registrar nerdes.net en NIC Chile
4. Configurar proyecto en Vercel y conectar dominio
