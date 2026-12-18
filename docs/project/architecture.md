# Arquitectura técnica propuesta

## Decisión inicial (pendiente de aprobación)
Astro estático + TypeScript strict + npm + CSS nativo con custom properties + Markdown (MDX solo si un caso real requiere componentes). Astro permite HTML prerenderizado y JS selectivo. Vite está integrado; no crear otro bundler independiente. Frente a Vite vanilla, Astro resuelve layouts y rutas de contenido; frente a Next.js/React SPA evita infraestructura y JS innecesarios para este sitio. No instalar React/Tailwind por defecto. No usar SSR, bases de datos ni APIs con secretos.

Referencias: [Astro Pages](https://docs.astro.build/en/basics/astro-pages/), [Content collections](https://docs.astro.build/en/guides/content-collections/), [Islands](https://docs.astro.build/en/concepts/islands/), [GitHub Pages](https://docs.astro.build/en/guides/deploy/github/).

## Estructura objetivo (no existente todavía)
```
src/
  pages/                   # Rutas del framework, composición y SEO
    index.astro
    projects/
      index.astro
      [slug].astro
    writing/
      index.astro
      [slug].astro
    contact/index.astro
    404.astro
  layouts/
    BaseLayout.astro
    ArticleLayout.astro
  components/
    navigation/
    branding/
    ui/
  features/
    profile/
      components/
      data/
    projects/
      components/
      model/
      services/
    writing/
      components/
      model/
      services/
    contact/
      components/
      data/
    theme/                # Solo cuando se implemente cambio del tema
  content/
    projects/
    writing/
  content.config.ts        # Configuración de colecciones; delegar esquemas cuando crezcan
  styles/
    tokens.css
    base.css
    typography.css
  assets/                  # Recursos procesados por Astro
public/                    # Archivos públicos sin transformación
tests/
  unit/
  e2e/
docs/
openspec/
.github/workflows/
```

No crear directorios vacíos ni archivos decorativos al inicializar. Mantener las responsabilidades agrupadas por feature; extraer componentes/helpers cuando exista una razón. Las páginas coordinan, no contienen lógica de filtrado ni validación duplicada. Las features pueden consumir módulos compartidos; los compartidos no dependen de features. La lógica pura no depende de DOM, Astro o almacenamiento.

## Flujo
```mermaid
flowchart LR
  MD[Markdown y metadatos] --> C[Validación de contenido]
  C --> F[Servicios y lógica TS]
  F --> P[Páginas y componentes Astro]
  P --> B[Build HTML/CSS/JS]
  B --> S[GitHub Pages]
```

## Contenido
Una entrada = un fichero de contenido con slug estable, título, resumen, fechas, etiquetas y estado de borrador. La colección de proyectos incluirá estado, rol, stack y enlaces públicos opcionales. La de escritura incluye tipo (guía/artículo/apunte). Detalles en las specs de cada cambio. Validar metadatos antes de compilar; no emitir borradores en las rutas, búsquedas ni feeds publicados. Usar enlaces permitidos (http/https y, para contacto, mailto si aprobado).

## Integración y publicación
- Fijar versión Node LTS compatible con Astro y OpenSpec (al menos 22.20.0 para OpenSpec actual) y lockfile; versiones exactas al arrancar el proyecto.
- Scripts check (Astro/TS), lint (ESLint), format:check, test (Vitest), test:e2e (Playwright), build y preview; seleccionar versiones compatibles. No prometer que están disponibles antes de implementarlos.
- Workflow CI para PR a develop/main y pushes de integración; build y pruebas. Deploy mediante GitHub Actions exclusivamente desde main, previa revisión de release y configuración manual de Pages como fuente Actions.
- Generación estática con site https://badjavii.github.io y base raíz /. Verificar deep links sin redirección SPA; conservar URLs previas que estén efectivamente publicadas mediante rutas/redirects estáticos cuando proceda. Eliminar el router 404 viejo solo después de inventariar rutas y probar su reemplazo.
- Publicar únicamente dist/, nunca el repositorio completo, sin claves ni archivos de borrador. Ante fallo de CI, no promover a main.
