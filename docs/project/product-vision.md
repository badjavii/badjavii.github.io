# Visión del producto

Estado: propuesta para revisión de Javier.

Badjavii es un espacio personal de ingeniería de software, donde el autor muestra su identidad, proyectos, aprendizajes y canales de contacto. Debe ser legible para colegas técnicos y personas no especializadas. El visitante no necesita iniciar sesión.

## Arquitectura de información

| Ruta | Propósito |
| --- | --- |
| / | Inicio y sobre mí: identidad, breve bio, intereses, destacados y accesos a las demás secciones |
| /projects/ | Catálogo de proyectos con estado, tecnologías y resumen |
| /projects/<slug>/ | Caso de estudio: problema, arquitectura, contribución, resultados comprobados y enlaces autorizados |
| /writing/ | Guías, artículos y apuntes; categorías y filtros |
| /writing/<slug>/ | Lectura: título, fecha, contenido, índice cuando procede, navegación |
| /contact/ | Enlaces y medios de contacto que Javier apruebe |
| /404.html | Página de recurso no encontrado con enlace de regreso |

Navegación persistente y enlaces reales; no una página única donde todo se acumule. En móvil, navegación compacta y flujo vertical natural. Una página larga sigue siendo apropiada para un artículo largo; no encerrar el documento en un panel de altura fija.

## Identidad visual
- Inspiración: boceto de Figma del autor, con logotipo pixelado BADJAVII, estética de terminal, fondo oscuro y verde/lila/azul; diseño propio.
- [Omarchy](https://omarchy.org/): densidad visual controlada, personalización, selector de tema y accesos directos.
- [Druxorey](https://druxorey.me/): separación de páginas y perfil técnico; evitar reproducir su composición exacta o acumular todo en inicio.
- [Abue Ammar](https://abue-ammar.github.io/): destacar proyectos y habilidades con jerarquía clara.
- Propuesta desktop: encabezado compacto con navegación, identidad principal en portada y bloques de acceso. Proyectos y escritura: menú de filtros + listado + páginas de detalle. En móvil las columnas se apilan; sin scroll horizontal global.
- Tipografía pixelada solo para marca/display, monoespaciada para UI técnica y tipografía de lectura cómoda para textos extensos. Colores como tokens CSS; contraste AA y foco visible. No depender del color como único indicador.
- Tema inicial oscuro; paletas adicionales y persistencia local se plantean en una entrega posterior. No imitar exactamente los temas ni los recursos de los sitios de referencia.

## Límites de producto
GitHub Pages, sin backend ni autenticación, sin escribir en una BD desde el navegador. No publicar datos personales, CV, afirmaciones académicas o enlaces a repositorios privados sin autorización. Contenido inicial en español como propuesta; inglés y traducciones se evaluarán posteriormente. No inventar historia profesional ni credenciales.
