# Convenciones de código y documentación

## Atomicidad
Un archivo por responsabilidad cohesionada, no un archivo por cada línea. Evitar god files, carpetas artificiales, wrappers sin valor y duplicación. Como señal de revisión, dividir archivos de lógica que superen aproximadamente 150–200 líneas si mezclan responsabilidades; no es un límite automático. Componentes: un componente principal por archivo; estilos localizados; lógica pura y tipos relacionados en módulos específicos, no index.ts gigantes. Preferir nombres descriptivos en inglés, kebab-case para archivos utilitarios y PascalCase para componentes. Barrel exports solo cuando crean una frontera pública clara.

## TypeScript y HTML
- TS strict, no any, no @ts-ignore ni aserciones para callar errores. Tipar contratos exportados, validar entradas externas en runtime/build. const por defecto y let si cambia.
- Declaraciones function nombradas para lógica y handlers no triviales; guard clauses, if claro y async/await si aplica. No prohibir sintaxis idiomática de Astro cuando mejora legibilidad. Sin clases o patrones por moda.
- Usar header, nav, main (uno visible), article, section con encabezado, aside y footer según su significado. Botón para acciones y enlace para navegación; aria-current, skip link, foco visible, etiquetas accesibles. No reemplazar semántica nativa con ARIA innecesaria.
- CSS variables y media queries; respetar reduced-motion. Evitar hardcode de paletas repetidas y scroll horizontal global.
- Preferir pruebas de comportamiento (unitarias puras para filtro/orden/slug y E2E para navegación, responsive, interacción y rutas directas); registrar RED/GREEN/refactor/regresión cuando hay lógica.

## Doxygen/JSDoc
Adaptado de RutasVenezuela y Mamba. Comentarios en español, nombres de código en inglés. Encabezado para archivos propios no triviales; documentar propósito, responsable real y contrato. Usar @file, @brief, @author (solo si confirmado), @details, @param, @returns, @throws, @pre, @post, @see, @note, @warning según sean pertinentes. @spec es etiqueta de trazabilidad interna, no se afirma soporte de JSDoc. No duplicar tipos TS ni comentar sintaxis obvia; documentar intención y casos límite.

```ts
/**
 * @file filter-projects.ts
 * @brief Selección de proyectos según una etiqueta.
 * @spec project-catalog
 */

/**
 * @brief Devuelve los proyectos con la etiqueta solicitada.
 * @param projects Colección de proyectos publicados.
 * @param tag Etiqueta que debe coincidir.
 * @returns Nueva colección que conserva el orden de entrada.
 */
export function filterProjects(projects: readonly Project[], tag: string): Project[] {
  return projects.filter(function matchesTag(project): boolean {
    return project.tags.includes(tag);
  });
}
```

El ejemplo es ilustrativo, Project se importaría de su módulo de modelo. Para .astro colocar comentarios de TS en frontmatter o script y comentarios HTML únicamente donde sean apropiados. No añadir comentarios a archivos generados, JSON/YAML si el formato no lo admite, o recursos ajenos. Los comentarios publicados no deben contener datos privados.

## Calidad
ESLint + Astro/TypeScript check + Prettier con soporte Astro + Vitest + Playwright, en orden de adopción. Dependencias y versiones concretas justificadas y fijadas con lockfile al implementar; CI ejecuta los mismos comandos documentados.
