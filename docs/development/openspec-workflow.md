# OpenSpec y Antigravity

OpenSpec ([Fission-AI/OpenSpec](https://github.com/Fission-AI/OpenSpec)) es una herramienta SDD para agentes, no un framework web. La estructura se preparó manualmente siguiendo el esquema spec-driven; la CLI y la integración de Antigravity aún deben inicializarse y verificarse localmente.

## En qué difiere de StockFlow
StockFlow mantiene constitución, requisitos y archivos spec.md, plan.md y tasks.md por módulo en specs/. El equipo revisa secuencialmente dichos artefactos y registra evidencia TDD. OpenSpec conserva las especificaciones vigentes por capacidad en openspec/specs/ y propone **deltas por cambio** en openspec/changes/<id>/. Cada change tiene proposal.md (por qué y alcance), specs/<capacidad>/spec.md (requisitos observables y escenarios), design.md (cómo) y tasks.md (trabajo comprobable). Al verificar y archivar se aplican deltas a la fuente de verdad y se preserva la propuesta histórica en archive/. No se marca un cambio como ejecutado por tener documentos.

Se conserva de StockFlow: decisión humana antes de código, tareas pequeñas, TDD donde haya lógica y evidencia real. No duplicar el proceso con otro árbol specs/ paralelo. El roadmap describe intención futura, no comportamiento vigente.

## Preparación en Omarchy
Desde una copia local del repo y en la rama correcta:
```bash
node --version
npm install -g @fission-ai/openspec@latest
openspec --version
openspec init --tools antigravity
openspec list
openspec validate bootstrap-portfolio-platform --strict
```
Verificar que Node cumple los requisitos actuales de la CLI (22.20.0+); revisar los archivos que genera init, conservar este config y versionar únicamente archivos pertinentes. No reemplazar los artefactos redactados. Reiniciar Antigravity si hace falta. Instalar OpenSpec en el entorno local; no se ejecutó aquí. Para reproducibilidad, fijar la versión de CLI aprobada cuando se incorpore a CI.

Según la versión/perfil instalado, pueden aparecer comandos o skills (p. ej. openspec-propose, openspec-apply, openspec-archive); invocar por nombre en el chat o pedir en lenguaje natural el mismo flujo. No depender de un alias no verificado.

## Ciclo
1. Explorar idea y crear/actualizar propuesta. Revisar deltas, diseño, tareas.
2. Validar estructura (openspec validate <id> --strict); la validación no comprueba comportamiento.
3. Tras aprobación de Javier, ejecutar una tarea por vez en rama propia. Hacer pruebas, registrar evidencia real y marcar solo tareas verificadas.
4. Revisar diff, criterios, pruebas y CI. Verificar manualmente implementación contra escenarios.
5. Con aprobación, archivar con la CLI (openspec archive <id>); comprobar que la fuente de verdad y el histórico sean correctos. Integrar archivo/delta en la PR.
6. Si una capacidad cambia más adelante, crear un delta ADDED/MODIFIED/REMOVED según necesidad; no modificar silenciosamente una spec vigente.

## Agentes
Antigravity implementa y reporta; Javier decide y autoriza. ChatGPT puede revisar propuestas, PR, arquitectura y evidencia. No hacer commit/push/merge por iniciativa del agente. No ejecutar varios cambios dependientes en paralelo.
