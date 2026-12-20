---
name: issue-manager
description: >-
  Crea, divide, prioriza y actualiza issues del backlog en docs/issues/ siguiendo la nomenclatura
  secuencial I001, I002... (y sub-issues .1, .2...), manteniendo sincronizado docs/issues/000-roadmap.md
  y garantizando cortes verticales verificables. Úsala cuando el usuario pida crear una issue,
  ver cuál toca hacer ahora, dividir una tarea grande, actualizar el estado o cerrar e integrar una issue.
---

# Issue manager

Gestiona el backlog local en `docs/issues/` para que tanto el equipo técnico como el responsable de producto trabajen en entregas pequeñas, ordenadas por dependencias y verificables en entorno local (`dev`).

## 1. Nomenclatura y archivos

- **Índice maestro:** `docs/issues/000-roadmap.md` (siempre refleja el estado real y el orden de ejecución).
- **Issues principales:** `I` + 3 cifras secuenciales + slug corto en inglés *kebab-case*:
  - `I001-scaffold-and-guardrails.md`
  - `I002-auth-and-base-layout.md`
  - Si entra una issue nueva más adelante, toma siempre el **siguiente número libre**. Nunca renumeres issues existentes.
- **Sub-issues al dividir una tarea grande:** añade `.1`, `.2`, `.3` al ID padre:
  - Ejemplo: `I004.1-entities-crud.md`, `I004.2-entities-filters-and-export.md`.
  - La issue padre (`I004`) pasa a estado `DIVIDIDA` y enlaza a sus sub-issues; cuando todas sus sub-issues quedan en `HECHA`, la issue padre pasa también a `HECHA` conservando esos enlaces.
- **Estados admitidos:** `PENDIENTE` | `EN CURSO` | `HECHA` | `DIVIDIDA`.

## 2. Plantilla obligatoria de cada issue

Toda issue nueva en `docs/issues/` debe incluir exactamente estas secciones:

```markdown
# IXXX — Título claro en castellano

- **Estado:** `PENDIENTE`
- **Bloque:** `A — Base técnica` | `B — Funcionalidades núcleo` | `C — Integraciones y pulido` | `D — Producción`
- **Depende de:** `I001` *(o `Ninguna`)*
- **Rama sugerida:** `feature/IXXX-slug-corto` *(creada desde `development`)*

## Objetivo
1-2 frases explicando qué problema resuelve esta entrega.

## Alcance
- Lista concreta de entregables acotados a 1 sola Pull Request.

## Fuera de alcance
- Qué NO debe tocarse en esta issue (evita que el agente se disperse).

## Criterios de aceptación
- [ ] Criterios funcionales y tests (TDD / seguridad) verificables.
- [ ] El comando de verificación del proyecto (`check`) pasa con 0 errores.

## Verificación en entorno local
- Qué debe ver o probar el responsable de producto al terminar esta issue (en navegador, CLI o API).

## Referencias
- Enlaces exactos a las secciones relevantes de `docs/`.
```

## 3. Reglas de creación, división y mantenimiento

1. **Corte vertical verificable:** siempre que sea posible, cada issue debe terminar en algo observable y comprobable en el entorno local (`dev` o comando equivalente definido en `AGENTS.md`).
2. **Atomización con criterio (1 issue = 1 PR):** antes de escribir una issue nueva, evalúa si conviene dividirla en sub-issues (`.1`, `.2`…). Si cumple algún criterio de división, **propón el desglose al usuario por chat** (indicando qué valor observable entrega cada parte) antes de crear los archivos:
   - **Cuándo SÍ dividir:**
     - *Valor independiente:* la primera parte ya puede verse y probarse sola antes de construir la segunda (ej. *login* antes de *perfil/ajustes*; *listado* aparte de *exportación*).
     - *Aislamiento de riesgo técnico:* separar CRUDs habituales de piezas sensibles o complejas (funciones con privilegios elevados, integraciones con terceros, pagos, motores de documentos o migraciones delicadas).
     - *Fases distintas de un ciclo de vida:* separar creación/edición inicial de flujos de aprobación, publicación o versionado.
   - **Cuándo NO dividir:**
     - Cuando dos piezas van directamente de la mano y separarlas dejaría una entrega a medias sin utilidad observable.
     - No separar artificialmente «solo BD/backend» de «solo UI» si juntas caben en una PR pequeña verificable de extremo a extremo.
3. **Dependencias y control de trabajo en curso antes de empezar:** cuando el usuario pregunte qué issue toca o pida arrancar una nueva issue:
   - Comprueba en `docs/issues/000-roadmap.md` que todas las issues listadas en `Depende de:` estén en estado `HECHA`.
   - Comprueba también si ya existe otra issue en estado `EN CURSO` o una rama `feature/IXXX-...` con cambios sin integrar en `development`. Si es así, **detente y advierte al usuario** antes de abrir la nueva tarea: explícale que dejar una issue a medias puede provocar conflictos al juntar el código y pregúntale si prefiere (a) terminar y cerrar la actual, (b) guardar lo actual como resultado operativo en `development` (commit + push + merge si es estable), o (c) aparcar la rama actual pusheada en remoto asumiendo la conciliación posterior.
4. **Cierre obligatorio de una issue (`HECHA`):** nunca marques una issue como `HECHA` ni la integres en `development` hasta que se cumplan en orden estos 4 pasos:
   1. Criterios de aceptación cumplidos y comando `check` en verde (sin tocar archivos de guardrails).
   2. Visto bueno explícito del usuario tras comprobar la **Verificación en entorno local** (o Preview).
   3. Issue marcada como `HECHA` en su fichero `docs/issues/IXXX-...` y en `docs/issues/000-roadmap.md` (si era una sub-issue y todas las de su issue padre quedan cerradas, pasa también la issue padre de `DIVIDIDA` a `HECHA`), junto con cualquier guía de `docs/` afectada, en la misma operación.
   4. **Push e integración lineal en `development` (sin commits de merge):** sube la rama `feature/IXXX-...` al remoto (`git push -u origin ...`) e intégrala en `development` manteniendo historial lineal (`1 issue = 1 commit`) e incluyendo el ID de la issue en el asunto del commit (ej. `feat(I001): ...`), con CI en verde:
      - Si la rama tiene **1 único commit**, actualiza sobre `development` (`git rebase development`) e integra con **`git merge --ff-only`**.
      - Si la rama tiene **más de 1 commit**, integra con **`git merge --squash`** en un único commit redactado siguiendo la skill `commit-message`.
      - **Conservación de rama:** al integrar con `git merge --squash` (o cerrar la issue), **NO borres la rama `feature/IXXX-...`** (ni en local ni en remoto) salvo que el usuario indique explícitamente que sí quiere borrarla.
5. **Recordatorio al iniciar una issue:** al arrancar una issue, recuerda actualizar `development`, crear `feature/IXXX-slug-corto` desde `development`, aplicar el ciclo TDD (`docs/020-testing-and-tdd.md`), ejecutar el comando `check`, **pushear siempre la rama al remoto** y no tocar `master`/`main` directamente.

## 4. Verificación

- Comprueba que no existen IDs duplicados, que `docs/issues/000-roadmap.md` enlaza a todos los ficheros de `docs/issues/` y que ningún enlace local apunta a archivos inexistentes.
