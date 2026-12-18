## Why

El repositorio actual solo muestra mantenimiento y tiene una estructura HTML mínima. Necesitamos una base estática, modular y verificable para evolucionar el portafolio sin perder historial ni depender de un servidor.

## What Changes

- Introducir entorno reproducible Astro/TypeScript, scripts de calidad y CI.
- Crear layout compartido, navegación accesible, portada mínima y rutas independientes, incluidas páginas temporales honestas mientras se prepara contenido.
- Preparar generación estática, tratamiento 404 y despliegue en GitHub Pages solo mediante release desde main.
- Inventariar recursos y rutas previas; retirar el viejo router y HTML únicamente tras confirmar sustitución.
- No publicar nueva versión, contenidos personales, catálogo o artículos todavía; quedan para cambios posteriores.

## Capabilities

### New Capabilities
- `site-navigation`: shell, navegación multipágina y comportamiento responsive.
- `static-publication`: build reproducible, rutas estáticas y control de publicación.

### Modified Capabilities
- Ninguna.

## Impact

Afecta estructura src/, public/, dependencias npm, tests, configuraciones y GitHub Actions. Requiere aprobación de Astro y definición visual básica. Mantiene GPL-3.0 e historial. Pages deberá configurarse como fuente Actions antes de la publicación autorizada.
