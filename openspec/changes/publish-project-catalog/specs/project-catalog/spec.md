## ADDED Requirements

### Requirement: Catálogo público de proyectos
El sitio SHALL listar proyectos aprobados y publicados con título, resumen, estado y tecnologías, con enlaces al detalle y posibilidad de filtrar por etiqueta y estado.

#### Scenario: Filtrar proyectos
- **WHEN** el visitante elige una etiqueta o estado
- **THEN** el listado muestra únicamente proyectos coincidentes y ofrece restaurar el listado completo.

#### Scenario: Sin coincidencias
- **WHEN** ningún proyecto cumple los filtros elegidos
- **THEN** aparece un mensaje claro y un medio para restablecer filtros.

### Requirement: Detalle por enlace estable
El sitio SHALL permitir acceso directo a la información aprobada de cada proyecto, incluida la contribución del autor y enlaces públicos cuando existan.

#### Scenario: Enlace directo al proyecto
- **WHEN** un visitante abre /projects/<slug>/ de un proyecto publicado
- **THEN** obtiene su detalle sin depender de navegación previa.

### Requirement: Contenido no publicado
El proceso SHALL excluir los proyectos en borrador y rechazar metadatos inválidos o slugs duplicados.

#### Scenario: Borrador
- **WHEN** un proyecto permanece en borrador
- **THEN** no aparece en listado ni se genera su detalle público.

#### Scenario: Metadatos inválidos
- **WHEN** un proyecto tiene campos obligatorios inválidos o un slug duplicado
- **THEN** la compilación falla con un error identificable.
