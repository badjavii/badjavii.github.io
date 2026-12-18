# AGENTS.md — Badjavii
## Antes de modificar
1. Leer README, docs/project/product-vision.md, architecture.md, roadmap.md, docs/development/git-workflow.md, code-conventions.md y openspec-workflow.md.
2. Revisar la rama y el diff local; identificar el cambio activo en openspec/changes/. Los cambios iniciales son propuestas pendientes de aprobación humana.
3. No ejecutar tareas de otro cambio ni introducir dependencias/servicios sin justificación. Consultar ante cambios de alcance, decisiones visuales definitivas o contenido personal no confirmado.
4. Trabajar en la rama javier(<tipo>/<módulo>)-<descripción> nacida de develop. Nunca escribir directamente en main/develop ni realizar merge o despliegue sin aprobación. No crear commits ni push automáticamente sin autorización de Javier.
## Diseño y calidad
- Preferir HTML semántico, componentes Astro estáticos y TS estricto. La interacción se mantiene aislada; no introducir SPA, SSR ni backend para el MVP.
- Código en inglés; documentos y comentarios en español. Seguir SRP, KISS, DRY y YAGNI. Un archivo cohesivo por responsabilidad; no fragmentar por tamaño ciego.
- Documentar contratos con Doxygen/JSDoc, sin inventar autores, resultados o garantías. Usar datos reales aprobados, no inventar CV, métricas, artículos ni enlaces de contacto.
- Pruebas primero cuando haya lógica: RED/GREEN/refactor/regresión. Reportar comandos y resultados observados; no marcar tareas no verificadas.
- No incluir secretos, tokens, datos privados o repositorios privados en contenido compilado. Probar rutas directas y navegación sin JS, teclado, contraste y responsive.
## Entrega
Actualizar tasks.md únicamente con trabajo verificado; presentar archivos, diff, pruebas, riesgos y pendientes. Validar OpenSpec y pedir revisión humana antes de archivar el cambio o integrar la PR.
