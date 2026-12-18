# Roadmap de implementación

Todos los cambios están propuestos, no ejecutados ni aprobados. Cada cambio se hace en una rama desde develop, con PR y verificación; no trabajar todos a la vez.

| Orden | Cambio OpenSpec | Resultado | Dependencia |
| --- | --- | --- | --- |
| 1 | bootstrap-portfolio-platform | Astro/TS estático, shell responsive, rutas iniciales, CI y preparación de Pages | aprobación de arquitectura |
| 2 | publish-profile-contact | Inicio con identidad y contacto real autorizado | 1; contenido aprobado |
| 3 | publish-project-catalog | Listado y casos de estudio Markdown | 1; contenido público aprobado |
| 4 | publish-knowledge-base | Guías, artículos, apuntes y lectura | 1; contenido aprobado |
| 5 | futura propuesta customize-appearance | Selector de paletas accesible, persistencia | 1; paletas aprobadas |
| 6 | futura propuesta add-site-discovery | Búsqueda estática (evaluar Pagefind), RSS, sitemap | 3 y 4 |
| 7 | futura propuesta release-portfolio | Revisión integral, Lighthouse orientativo, SEO, deep links, accesibilidad, publicación estable v0.1.0 | 1–4; calidad y contenido revisados |

Ideas para evaluar más adelante: índice de artículos, navegación teclado o command palette sin sustituir enlaces, proyectos destacados, RSS, copia de comandos de guías, bloques de código con resaltado, diagramas, traducción EN, historial de cambios, enlaces a CV y GitHub. No implementar hasta justificar utilidad y validar diseño. Evitar estadísticas GitHub en tiempo real, sonido automático o formularios con backend en el MVP.

## Definition of done
- Requisitos y escenarios cubiertos, revisión de accesibilidad y responsive según alcance.
- Comandos realmente ejecutados y resultados registrados; no inventar resultados.
- Diff revisado, tipos y build correctos; sin secretos o borradores en dist/.
- Cambio OpenSpec validado, tareas verificadas y archivo/sincronización con autorización.
- PR aprobado y release desde develop a main; sin publicar antes de autorización.
