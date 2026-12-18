## Context
Crear una base de conocimiento mantenida mediante archivos de texto en Git.

## Goals / Non-Goals
Lectura legible, navegación por tipo/etiqueta y URL estable. No CMS, comentarios, servicio de publicación ni buscador global.

## Decisions
- Content Collection Markdown con slug único, title, description, type (guide/article/note), tags, publishedAt, updatedAt opcional y draft. Validar build, excluir borradores de la salida.
- Orden por fecha descendente y slug de desempate. Listado enlazable y filtro como mejora progresiva.
- /writing/[slug]/ genera HTML durante build, ArticleLayout con títulos semánticos, metadatos, tabla de contenidos para publicaciones con varias secciones y bloques de código legibles con scroll local.
- Markdown de confianza editorial; no incorporar HTML/MDX dinámico, scripts o contenido externo sin revisión. No insertar HTML no fiable.

## Risks / Trade-offs
La clasificación propuesta podría cambiar tras recibir publicaciones reales. Índice y bloques largos deben funcionar en móvil; confirmar licencias y no publicar material privado.
