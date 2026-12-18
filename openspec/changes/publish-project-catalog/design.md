## Context
Astro ofrece Content Collections y rutas estáticas. No acceder a repos privados ni generar casos de estudio automáticamente sin revisión.

## Goals / Non-Goals
Catálogo útil, filtrable y accesible; sin API live, backend o logins.

## Decisions
- Markdown con metadatos validados: slug único, título, resumen, fechas, status (planned/in-progress/completed/archived), tags, stack, role, draft, enlaces opcionales; no publicar draft.
- Proyectos y lectura tendrán colecciones separadas. Filtrado lógico puro TS por estado/etiqueta y orden determinista (fecha de actualización y slug como desempate); controles con estado vacío y reinicio.
- /projects/ lista HTML por defecto; mejora progresiva con filtros JS. /projects/[slug]/ genera contenido con getStaticPaths; enlaces válidos y no secretos.
- Estructurar componentes ProjectCard, ProjectFilters, ProjectDetail y servicios separados solo si hay lógica real.

## Risks / Trade-offs
La actualización depende de un build; esto permite revisión editorial y evita tokens. Capturas y métricas requieren autoría/revisión, y no publicar detalles de terceros sin autorización.
