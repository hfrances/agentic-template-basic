<!-- STATUS: TEMPLATE_UNINITIALIZED -->
# AGENTS.md — Constitución de Arquitectura, Seguridad y TDD

Este repositorio contiene **{{PROJECT_NAME}}** — {{PROJECT_ONE_LINER}}.
Cualquier agente de IA o desarrollador que opere sobre este código debe cumplir estrictamente estas reglas.

## 0. Autoinicio de Plantilla (Eliminar tras inicializar)
> **Activación automática:** Si existe [`.agents/skills/project-bootstrap/SKILL.md`](.agents/skills/project-bootstrap/SKILL.md) o este archivo aún contiene `{{PROJECT_NAME}}`, **detente antes de escribir código de producto**, lee esa skill y ejecuta su protocolo completo. Al terminar, borra `.agents/skills/project-bootstrap/`, su puntero `.claude/skills/project-bootstrap/`, esta sección `0` y la marca `TEMPLATE_UNINITIALIZED`.

---

## 1. Documentación de Referencia Obligatoria
Antes de implementar cualquier funcionalidad, consulta [`docs/000-table-of-contents.md`](docs/000-table-of-contents.md) y sus guías canónicas:
- [`docs/005-product-overview.md`](docs/005-product-overview.md): Visión de producto, usuarios/roles, glosario y flujos núcleo.
- [`docs/015-architecture-and-security.md`](docs/015-architecture-and-security.md): Stack, arquitectura por capas, persistencia, permisos e invariantes de seguridad.
- [`docs/020-testing-and-tdd.md`](docs/020-testing-and-tdd.md): Estrategia TDD, matriz de pruebas y protocolo anti-regresión.
- [`docs/025-local-setup-guide.md`](docs/025-local-setup-guide.md): Instalación, variables de entorno y comandos locales.
- [`docs/issues/000-roadmap.md`](docs/issues/000-roadmap.md): Backlog ordenado (`I001`, `I002`…). Ante cualquier funcionalidad nueva no registrada en `docs/issues/`, usa primero la skill `issue-manager` antes de escribir código.

## 2. Herramientas y Comandos Canónicos
- **Gestor de paquetes / build:** `{{BUILD_TOOL}}` *(no mezclar gestores ni lockfiles distintos)*.
- **Ejecución en local:** `{{DEV_COMMAND}}`.
- **Verificación integral:** `{{CHECK_COMMAND}}` *(compilación/tipos + lint + formato + tests)*.

## 3. Reglas de TDD e Inmutabilidad de Tests (CRÍTICO)
1. **Test First (Dado / Cuando / Entonces → Rojo → Verde → Refactor):** ante cualquier nueva funcionalidad o bug, escribe primero el test que reproduce el comportamiento esperado o el fallo, verifica que falla (ROJO) y solo entonces implementa el código mínimo para pasarlo (VERDE).
2. **Prohibido debilitar o borrar tests:** está terminantemente prohibido modificar, comentar, saltar (`skip`) o relajar aserciones de tests existentes para hacer pasar un cambio. Si un test contradice un requisito aprobado, detente y pide confirmación explícita al responsable humano antes de tocarlo.
3. **Bugs como tests de regresión:** todo fallo reportado debe convertirse primero en un test que falle antes de modificar código de aplicación o esquema de datos.

## 4. Arquitectura por Capas (Inversión de Dependencias)
Independientemente del lenguaje o framework, respeta la separación lógica de responsabilidades (rutas físicas concretas en [`docs/015-architecture-and-security.md`](docs/015-architecture-and-security.md)):
- **Dominio (`{{DOMAIN_PATH}}`):** Entidades, tipos, reglas de negocio y máquinas de estado puras. **Cero dependencias** de frameworks, BD, red o hardware.
- **Aplicación (`{{APPLICATION_PATH}}`):** Casos de uso y puertos (interfaces). Depende únicamente del Dominio.
- **Infraestructura (`{{INFRASTRUCTURE_PATH}}`):** Adaptadores concretos (BD, APIs externas, mensajería, almacenamiento, drivers). Implementa los puertos de Aplicación y traduce errores técnicos a errores de dominio.
- **Interfaz / Entrada (`{{ENTRY_PATH}}`):** UI, endpoints HTTP/gRPC, CLI o bucle de entrada. **Prohibido** saltarse Aplicación o duplicar reglas que pertenecen al Dominio.
- **Patrón molde (*Golden Path*):** `{{GOLDEN_PATH_REFERENCE}}` *(actualizar al cerrar el primer módulo completo real)*.

## 5. Mandamientos de Seguridad
El detalle técnico vive en [`docs/015-architecture-and-security.md`](docs/015-architecture-and-security.md):
1. **Cero secretos en código ni en Git:** nunca expongas claves privadas, tokens ni credenciales en código fuente o commits. Documenta la configuración requerida con ejemplos sin secretos y mantén los archivos locales de credenciales fuera de Git.
2. **Autorización en servidor/núcleo:** nunca confíes únicamente en controles del cliente; toda operación sensible debe validarse en backend, políticas de datos o capa de control autoritativa.
3. **Validación en fronteras:** valida y sanea todas las entradas externas (usuarios, APIs, archivos, sensores) antes de procesarlas o renderizarlas.
4. **Cambios de esquema no destructivos:** prohibido eliminar tablas, columnas o datos persistidos sin confirmación explícita del responsable humano.
5. **Inmutabilidad de guardrails:** prohibido modificar, debilitar o desactivar configuraciones de lint, CI (`.github/workflows/**`) o tests de invariantes de seguridad para hacer pasar un cambio.

## 6. Definición de Hecho y Cierre de Issue
Una issue (`feature/IXXX-...`) **solo se considera cerrada** cuando se cumplen en orden estas 4 condiciones:
1. **Checks técnicos en verde:** criterios de aceptación cumplidos y `{{CHECK_COMMAND}}` con 0 errores, sin tocar guardrails.
2. **Visto bueno del responsable humano:** verificación en entorno local (`{{DEV_COMMAND}}` o Preview) confirmada explícitamente. Nunca cierres ni integres una feature sin ese OK.
3. **Backlog y docs al día:** issue marcada como `HECHA` en `docs/issues/IXXX-...` y en `docs/issues/000-roadmap.md` (y actualizada cualquier guía de `docs/` afectada).
4. **Push e integración lineal:** rama `feature/IXXX-...` subida al remoto e integrada en `development` siguiendo `issue-manager`, con CI en verde.

## 7. Flujo Git Obligatorio (`development` y `{{MAIN_BRANCH}}`)
- **`{{MAIN_BRANCH}}`** *(ej. `main`)* es la rama protegida de producción. **Prohibido** hacer commits o push directo.
- **`development`** es la rama de convergencia de todos los desarrollos.
- Para cada issue, crea siempre una rama nueva desde `development` actualizada con el formato **`feature/IXXX-slug-corto`**.
- **Push obligatorio:** sube siempre la rama `feature/IXXX-...` al remoto (`git push -u origin ...`).
- Aplica siempre el ciclo completo de la skill **`issue-manager`** y el formato de la skill **`commit-message`**.

## 8. Skills Obligatorias por Tipo de Tarea
- **Gestión de backlog e integración:** `issue-manager` y `commit-message`.
- **Documentación del proyecto y código:** `project-docs` y `code-docs`.
- **Revisión de arquitectura y seguridad:** `code-audit` y `security-audit` (obligatoria antes de dar por buena una migración, política de acceso o frontera sensible).
- **Skills específicas del stack:** `{{STACK_SKILLS}}` *(añadir durante el autoinicio si aplican)*.
