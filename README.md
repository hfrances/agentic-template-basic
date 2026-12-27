# agentic-template-basic

> La base que le falta a un repo vacío antes de soltar a un agente de IA. Sin frameworks ni boilerplate impuestos: un autoinicio breve fija arquitectura, seguridad, TDD e issues a medida de tu stack para que el proyecto nazca limpio.

> [!NOTE]
> Este `README.md` presenta la plantilla. Al crear un proyecto nuevo y ejecutar el autoinicio con tu agente de IA, se reemplazará automáticamente por el `README.md` de tu proyecto y se eliminará la skill `project-bootstrap`.

---

## Cómo usar esta plantilla

### 1. Crea tu repositorio desde la plantilla

Desde GitHub con el botón **Use this template → Create a new repository**, o desde la terminal con GitHub CLI:

```bash
gh repo create mi-proyecto --template hfrances/agentic-template-basic --private --clone
cd mi-proyecto
```

### 2. Abre el repo con tu agente de IA y describe tu proyecto

En cuanto abras el repositorio, `AGENTS.md` activará automáticamente la skill [`.agents/skills/project-bootstrap/SKILL.md`](.agents/skills/project-bootstrap/SKILL.md). Solo tienes que contarle qué quieres construir y con qué stack, por ejemplo:

> *"Vamos a construir una API de gestión de reservas en ASP.NET Core con PostgreSQL y un panel web en Vue 3. Quiero autenticación por roles (admin y operador), gestión de franjas horarias y despliegue en Docker."*

El agente te hará las preguntas mínimas que falten (en un solo turno), adaptará toda la documentación y reglas a tu stack, y preparará `I001-scaffold-and-guardrails` para arrancar el código con el pie derecho.

---

## Cómo funciona el autoinicio (en 2 fases)

La plantilla separa deliberadamente la **definición del proyecto** de la **generación de código** para no mezclar decisiones de arquitectura con boilerplate de ningún framework:

```mermaid
flowchart LR
    A["Plantilla agnóstica\n(agentic-template-basic)"] --> B["Fase A — Bootstrap\n(project-bootstrap)\nEntrevista · AGENTS.md · docs/ · I001"]
    B --> C["Autolimpieza\nBorra project-bootstrap\ny marca TEMPLATE_UNINITIALIZED"]
    C --> D["Fase B — I001\n(feature/I001-scaffold-and-guardrails)\nScaffolder oficial · lint · tests · CI"]
```

- **Fase A (Bootstrap documental y de reglas):** aterriza visión de producto, arquitectura física de capas, comandos canónicos, `AGENTS.md` y backlog inicial (`I001`, `I002`…), y se autodestruye al terminar.
- **Fase B (`I001-scaffold-and-guardrails`):** ejecuta el scaffolder oficial del stack elegido (`dotnet new`, `pnpm create`, `uv init`, `cargo init`…), completa `.gitignore`, configura linter/formatter/tests/CI y entrega el primer corte vertical en verde.

---

## Qué incluye

### 1. Constitución de ingeniería ([`AGENTS.md`](AGENTS.md))
Reglas obligatorias para humanos y agentes de IA:
- **TDD estricto e inmutabilidad de tests:** ciclo Rojo → Verde → Refactor, prohibido saltar o debilitar aserciones.
- **Arquitectura por capas (inversión de dependencias):** separación lógica de Dominio, Aplicación, Infraestructura y Entrada, adaptable a cualquier lenguaje.
- **Mandamientos de seguridad:** cero secretos en Git, validación en fronteras, autorización en servidor/núcleo, cambios de esquema no destructivos e inmutabilidad de guardrails.
- **Flujo Git lineal:** rama de producción protegida, integración en `development` desde ramas `feature/IXXX-...` y verificación humana obligatoria antes de cerrar una issue.

### 2. Skills reutilizables (`.agents/skills/`)

Claude Code solo descubre skills en `.claude/skills/`, así que esa carpeta contiene un puntero por skill. El contenido se edita siempre en `.agents/skills/`; si añades, renombras o eliminas una skill, o cambias su `name` o `description`, actualiza también su puntero.

| Skill | Propósito |
| --- | --- |
| [`project-bootstrap`](.agents/skills/project-bootstrap/SKILL.md) | Entrevista mínima, adaptación al stack elegido, creación de `I001` y autolimpieza tras inicializar. |
| [`issue-manager`](.agents/skills/issue-manager/SKILL.md) | Gestión del backlog secuencial (`I001`, `I002`… y sub-issues `.1`, `.2`), cortes verticales e integración lineal en `development`. |
| [`commit-message`](.agents/skills/commit-message/SKILL.md) | Redacción y validación de commits siguiendo Conventional Commits con cuerpo estructurado. |
| [`project-docs`](.agents/skills/project-docs/SKILL.md) | Creación, auditoría y mantenimiento de `README.md` y documentación en `docs/`. |
| [`code-docs`](.agents/skills/code-docs/SKILL.md) | Documentación de código de alto valor (XML docs, JSDoc/TSDoc, Dartdoc) sin comentarios de relleno. |
| [`code-audit`](.agents/skills/code-audit/SKILL.md) | Auditoría de arquitectura, complejidad accidental, duplicación de reglas y riesgos de corrección. |
| [`security-audit`](.agents/skills/security-audit/SKILL.md) | Revisión de seguridad y vulnerabilidades para código, APIs, permisos, despliegue y migraciones. |

### 3. Documentación semilla y backlog (`docs/`)
- [Índice documental](docs/000-table-of-contents.md)
- [Visión de producto](docs/005-product-overview.md)
- [Arquitectura y seguridad](docs/015-architecture-and-security.md)
- [Estrategia de pruebas y TDD](docs/020-testing-and-tdd.md)
- [Guía de instalación local](docs/025-local-setup-guide.md)
- [Roadmap de issues](docs/issues/000-roadmap.md)

---

## Filosofía

- **Cero boilerplate impuesto:** sin `package.json`, dependencias ni opiniones de framework hasta que eliges tu stack en `I001`.
- **Primero acuerdo, luego código:** el agente no improvisa estructura ni permisos; primero fija arquitectura, seguridad y backlog contigo.
- **Base minimalista (`basic`):** pensada como núcleo ligero y estable sobre el que pueden existir variantes especializadas en el futuro.
