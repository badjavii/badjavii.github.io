# Git workflow

Adaptado de Mamba y RutasVenezuela para un proyecto individual: mismo modelo y convenciones, sin procesos redundantes de equipo.

| Rama | Propósito |
| --- | --- |
| main | Solo versiones estables/publicación de GitHub Pages |
| develop | Integración y revisión |
| javier(<tipo>/<módulo>)-<descripción> | Un cambio OpenSpec o tarea cohesionada |

Ejemplo: javier(feat/platform)-bootstrap-astro. Tipos: feat, fix, docs, test, refactor, ci, chore. Módulos: platform, profile, projects, writing, contact, theme, project. Descripción inglesa en kebab-case. No usar dos puntos en referencias Git. Entrecomillar nombres en Bash.

```bash
git fetch origin
git switch develop
git pull --ff-only origin develop
git switch -c 'javier(feat/platform)-bootstrap-astro'
git push -u origin 'javier(feat/platform)-bootstrap-astro'
```

Commits y títulos de PR: <type>(<scope>): <imperative-summary>, en inglés y sin punto final. Ej.: feat(platform): add semantic site layout. Commits pequeños, verificables; no un commit por cada línea ni un commit gigante de cambios inconexos. Conservar historial y ramas hasta decidir su archivo; sin force push por defecto.

1. Proponer cambio y revisar su spec antes de implementar.
2. Crear rama desde develop. Ejecutar tareas y pruebas en orden, revisando diffs.
3. Abrir PR hacia develop con descripción en español, referencia OpenSpec, alcance, pruebas reales y limitaciones. Autor humano confirma. No fingir aprobación de otro integrante.
4. Integrar preservando commits, sin eliminación automática de rama. Desplegar solo desde main.
5. Para release abrir PR develop -> main; validar CI y revisar cambios. Tag anotado vMAJOR.MINOR.PATCH sobre commit estable (no anticiparlo).
6. Proteger main/develop de pushes directos y exigir CI cuando esté disponible. La regla es una política, no afirmación de que la configuración está activada.
