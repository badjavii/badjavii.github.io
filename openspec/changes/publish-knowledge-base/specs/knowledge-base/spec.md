## ADDED Requirements

### Requirement: Descubrimiento de publicaciones
El sitio SHALL ofrecer una lista de guías, artículos y apuntes publicados con título, resumen, tipo, fecha y enlace, con filtros por tipo o etiqueta.

#### Scenario: Clasificación
- **WHEN** un visitante selecciona guías como tipo de contenido
- **THEN** puede ver las guías coincidentes y regresar al listado completo.

#### Scenario: Sin publicaciones
- **WHEN** no hay contenido publicado que cumpla la selección
- **THEN** se comunica el estado vacío sin inventar artículos.

### Requirement: Lectura mediante ruta estable
Cada publicación aprobada SHALL estar disponible mediante URL propia y ofrecer contenido semántico con navegación de retorno, bloques de código legibles e índice para publicaciones con múltiples secciones.

#### Scenario: Lectura en móvil
- **WHEN** se abre directamente una publicación con ejemplos de código en una pantalla estrecha
- **THEN** el texto es legible y los bloques largos se desplazan localmente sin provocar desbordamiento de la página.

### Requirement: Validación editorial
El sistema SHALL impedir la publicación de borradores y rechazar metadatos obligatorios inválidos o slugs duplicados.

#### Scenario: Publicación en borrador
- **WHEN** una entrada se marca como borrador
- **THEN** no se genera su página pública y se omite del listado.

#### Scenario: Entrada inválida
- **WHEN** la colección contiene una entrada con slug duplicado o metadatos obligatorios inválidos
- **THEN** la generación falla con error identificable.
