## Context

El código original es HTML estático con referencia a scripts/estilos inexistentes. El sitio de producción debe permanecer inalterado durante el desarrollo. Consultar docs/project/architecture.md y product-vision.md.

## Goals / Non-Goals

Establecer base técnica y layout navegable con JS mínimo. No decidir paletas finales, publicar biografía, inventar proyectos, construir buscador o instalar servicios remotos.

## Decisions

- Astro con salida static y site https://badjavii.github.io; sin base de subcarpeta, sin adaptador SSR. TypeScript strict, npm y lockfile, Node LTS compatible con las herramientas. Utilizar Astro/Vite integrados.
- BaseLayout.astro reúne metadatos y landmarks; componentes separados para marca, navegación y pie. Rutas /, /projects/, /writing/, /contact/ y 404.astro; enlaces estándar, placeholders explícitos de contenido pendiente.
- CSS tokens/base/typography separados y estilos de alcance local, con media queries, foco visible, reduced-motion y tamaños legibles. Navegación móvil siempre utilizable; sin JS cuando los enlaces caben con wrap.
- ESLint, Astro check, Prettier (plugin Astro), Vitest y Playwright, integrar solo versiones compatibles. CI ejecuta comprobaciones en PR; el workflow deploy crea y sube dist/ únicamente desde main, sujeto a aprobación release y configuración Pages.
- Mantener historial y licencia; comprobar URLs antiguas, activos y HTML existente antes de reemplazar. No realizar deploy ni tocar main en este cambio.

## Risks / Trade-offs

Astro añade toolchain; se justifica por rutas y contenido estático. La migración puede romper enlaces viejos: inventariar y añadir compatibilidad cuando haya evidencias. No fijar temas ni texto personal aún. Prevenir JS innecesario y dependencias redundantes.
