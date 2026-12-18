## ADDED Requirements

### Requirement: Salida estática
El sitio SHALL producir HTML, CSS y activos servibles desde un alojamiento estático sin proceso de servidor, base de datos ni clave de API en el navegador.

#### Scenario: Build limpio
- **WHEN** se instalan dependencias a partir del lockfile y se ejecuta el comando de compilación
- **THEN** se genera una salida estática que contiene las rutas principales y activos necesarios.

### Requirement: Publicación controlada
El proceso SHALL verificar cambios antes de una versión pública y permitir publicación automática únicamente desde la rama main mediante el flujo autorizado.

#### Scenario: Pull request de desarrollo
- **WHEN** se abre o actualiza una PR hacia develop o main
- **THEN** se ejecutan comprobaciones de calidad y compilación sin publicar una versión.

#### Scenario: Release
- **WHEN** una versión ha sido aprobada e integrada en main con Pages configurado
- **THEN** solo el resultado estático validado se entrega a GitHub Pages.
