## ADDED Requirements

### Requirement: Navegación independiente
El sitio SHALL proporcionar rutas HTML independientes para inicio, proyectos, escritura y contacto, enlazadas mediante navegación consistente y sin requerir JavaScript para acceder al contenido principal.

#### Scenario: Acceso directo
- **WHEN** un visitante abre /projects/, /writing/ o /contact/ directamente o recarga la URL
- **THEN** obtiene la página correspondiente y puede regresar a inicio mediante un enlace estándar.

#### Scenario: JavaScript desactivado
- **WHEN** un visitante desactiva JavaScript y usa los enlaces principales
- **THEN** puede navegar y leer el contenido esencial de todas las secciones.

### Requirement: Diseño adaptable
El sitio SHALL conservar texto legible, controles utilizables y navegación operable con teclado en pantallas estrechas y amplias, sin desplazamiento horizontal de la página para contenido normal.

#### Scenario: Pantalla móvil
- **WHEN** se visita una ruta con un viewport de 320 px de ancho
- **THEN** el contenido se adapta, los enlaces permanecen accesibles y la página no desborda horizontalmente.

#### Scenario: Navegación por teclado
- **WHEN** el visitante recorre los controles con Tab
- **THEN** encuentra foco visible y puede llegar a la navegación y al contenido principal sin quedar atrapado.

### Requirement: Recurso inexistente
El sitio SHALL presentar una página de error accesible con salida hacia inicio, sin redirigir silenciosamente a una ruta no solicitada.

#### Scenario: URL inexistente
- **WHEN** se solicita una ruta no generada
- **THEN** aparece la página de recurso no encontrado con enlace a inicio.
