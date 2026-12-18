## 1. Preparación
- [ ] 1.1 Inventariar HTML/rutas/recursos originales y registrar decisiones de migración; validar OpenSpec con CLI instalada.
- [ ] 1.2 Inicializar Astro en el repositorio preservando Git, docs, specs y licencia; fijar Node/npm y lockfile.
- [ ] 1.3 Configurar TS strict, lint, check, formato, Vitest, Playwright y scripts; verificar instalación limpia.

## 2. Shell y rutas
- [ ] 2.1 Escribir escenarios E2E iniciales de landmarks, navegación, rutas directas, responsive y 404.
- [ ] 2.2 Crear tokens/base/typography, layout y componentes atómicos; implementar portada y rutas temporales.
- [ ] 2.3 Verificar sin JS, teclado, contraste, 320/768/1440 px, enlaces y 404; corregir regresiones.

## 3. Publicación
- [ ] 3.1 Generar dist/ estático, verificar HTML y activos, compatibilidad de rutas antiguas justificadas y ausencia de borradores.
- [ ] 3.2 Configurar CI de PR y workflow de Pages restringido a main, no ejecutarlo en producción; documentar ajuste manual de Pages.
- [ ] 3.3 Ejecutar comprobaciones, pruebas y build desde checkout limpio; registrar resultados y limitaciones.
- [ ] 3.4 Presentar diff, confirmación humana y archivar tras revisión; PR hacia develop, sin release todavía.
