---
name: project-bootstrap
description: >-
  Inicializa un repositorio recién creado desde la plantilla universal: entrevista brevemente
  al usuario, adapta documentación, AGENTS.md, convenciones de capas, skills opcionales y backlog
  inicial (I001) al stack elegido, y se autodestruye al terminar el bootstrap. Úsala siempre que
  AGENTS.md contenga marcadores {{...}} o esta skill siga presente en el repositorio.
---

# Project Bootstrap (Autoinicio Universal)

Convierte esta plantilla agnóstica en un proyecto concreto listo para arrancar con `I001`, sin arrastrar decisiones ni basura de otros stacks.

## Regla de separación en 2 fases

Nunca mezcles la definición del proyecto con los archivos generados por un CLI de scaffolding en un mismo paso:

- **Fase A (esta skill — Bootstrap documental y de reglas):** aterriza producto, arquitectura, comandos, `AGENTS.md` y backlog (`I001`, `I002`…) y deja `main`/`development` listas.
- **Fase B (`I001-scaffold-and-guardrails` en su rama `feature/I001-...`):** ejecuta el scaffolder oficial del stack elegido, configura `.gitignore`, linter/formatter/tests/CI y entrega el primer corte vertical en verde.

---

## Procedimiento de Fase A (en orden)

### 1. Entrevista mínima (1 solo turno)
Revisa lo que el usuario ya te haya contado y pregunta **únicamente lo que falte** para no asumir nada:
- **Identidad y objetivo:** nombre del proyecto y qué problema resuelve en 1–2 frases.
- **Stack técnico:** lenguaje/runtime, framework(s), persistencia/BD, herramienta de build/paquetes y despliegue previsto.
- **Alcance MVP:** 3–5 entidades o flujos principales, y si hay usuarios/roles o autenticación.
- **Restricciones clave:** presupuesto/infraestructura, rendimiento, compatibilidad móvil, regulación o requisitos de hardware.

### 2. Adaptar la documentación semilla (usando `project-docs`)
Actualiza los siguientes archivos sustituyendo todos los marcadores `{{...}}` y eliminando las secciones que no apliquen:
- `README.md`
- `docs/005-product-overview.md`
- `docs/015-architecture-and-security.md` (define la distribución física de las 4 capas lógicas según las convenciones idiomáticas del stack)
- `docs/020-testing-and-tdd.md` (define herramientas de test, ubicaciones y comandos del stack)
- `docs/025-local-setup-guide.md` (prerrequisitos reales, mecanismo de configuración local del stack y comandos)
- `docs/000-table-of-contents.md`

Referencia rápida de mapeo de capas lógicas según stack:

| Stack ejemplo | Dominio / Aplicación / Infraestructura / Entrada |
| --- | --- |
| **TypeScript / Vue / React / Next.js** | `src/domain`, `src/application`, `src/infrastructure`, `src/ui` (o `app/`) |
| **ASP.NET Core (.NET)** | `src/<App>.Domain`, `src/<App>.Application`, `src/<App>.Infrastructure`, `src/<App>.Api` (o `.Web`) + `tests/*.Tests` |
| **Python (FastAPI / CLI)** | `src/<pkg>/domain`, `application`, `infrastructure`, `api` (o `cli`) + `tests/` |
| **Go / Rust** | `internal/domain`, `application`, `infrastructure`, `delivery` (Go) o crates/módulos en `src/` (Rust) |
| **Embebido / Firmware / Otros** | Módulos puros de lógica/control separados de drivers de hardware, comunicaciones y pruebas en host |

### 3. Especializar `AGENTS.md`
- Rellena todos los marcadores `{{...}}` (`{{PROJECT_NAME}}`, `{{PROJECT_ONE_LINER}}`, `{{BUILD_TOOL}}`, `{{DEV_COMMAND}}`, `{{CHECK_COMMAND}}`, `{{MAIN_BRANCH}}`, rutas físicas de capas).
- Añade solo las reglas de seguridad o arquitectura realmente aplicables al stack elegido (por ejemplo, sanitización XSS si hay interfaz web, RLS si usa PostgreSQL/Supabase, validación de esquemas/contratos en APIs, seguridad de memoria/hardware en embebido).
- Mantén `AGENTS.md` conciso (~80–120 líneas); el detalle técnico extenso va en `docs/`.

### 4. Skills opcionales del stack (preguntar antes de instalar)
Sugiere únicamente skills que aporten valor real al stack elegido y **pregunta al usuario antes de instalarlas**:
- **Si hay interfaz web (HTML/CSS/JS):** `modern-web-guidance` (global) y `frontend-design`.
- **Si usa React o Next.js:** `vercel-react-best-practices`.
- **Si es otro stack (Vue, ASP.NET Core, Python, Rust, etc.):** busca o sugiere solo skills relevantes si el usuario las pide; las 6 skills universales ya incluidas bastan para trabajar con rigor.

### 5. Backlog inicial (usando `issue-manager`)
- Crea **`docs/issues/I001-scaffold-and-guardrails.md`** con el alcance de Fase B:
  - Ejecutar el scaffolder oficial del stack (`dotnet new`, `pnpm create ...`, `uv init`, `cargo init`, etc.).
  - Completar `.gitignore` con las exclusiones propias del stack.
  - Configurar linter, formatter, suite de tests y pipeline de CI (`.github/workflows/ci.yml`) ejecutando `{{CHECK_COMMAND}}`.
  - Entregar un primer test unitario en verde + corte vertical mínimo verificable en local.
- Crea las siguientes issues iniciales del MVP (`I002`, `I003`…) y actualiza `docs/issues/000-roadmap.md`.

### 6. Autolimpieza y cierre de Fase A
1. **Elimina el bloque de disparador de autoinicio** (sección `0` y la marca `TEMPLATE_UNINITIALIZED`) de `AGENTS.md`.
2. **Borra por completo las carpetas `.agents/skills/project-bootstrap/` y `.claude/skills/project-bootstrap/`** (su puntero para Claude Code) para que no vuelva a activarse ni consuma contexto en sesiones futuras.
3. Verifica que no quedan marcadores `{{...}}` sin sustituir en `AGENTS.md`, `README.md` ni `docs/`.
4. Propón al usuario realizar el commit base en `{{MAIN_BRANCH}}`, crear la rama `development` y arrancar `feature/I001-scaffold-and-guardrails`.
