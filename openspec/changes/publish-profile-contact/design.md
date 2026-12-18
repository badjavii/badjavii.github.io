## Context
Portada y contacto se integran en el shell de Astro sin duplicar navegación.

## Goals / Non-Goals
Mostrar identidad y acceso a información autorizada; no inventar experiencia o métricas ni exponer datos privados.

## Decisions
- Modelo tipado de perfil en features/profile/data, con bio, nombre público, intereses y enlaces opcionales; contenido explícito revisado.
- Home compone componentes pequeños de identidad y accesos destacados; contacto utiliza datos autorizados y enlaces HTTPS/mailto aprobados.
- Ocultar campos sin contenido verificado; evitar enlaces vacíos. Recursos de marca y retrato deben ser proporcionados o aprobados por Javier.

## Risks / Trade-offs
Identidad pendiente de revisión de datos y visual. Un enlace de correo público recibe spam; hacerlo opcional y decidir con Javier.
