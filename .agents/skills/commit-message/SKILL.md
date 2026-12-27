---
name: commit-message
description: >-
  Redacta y valida mensajes de commit en Git siguiendo el formato estándar de Conventional Commits
  con cuerpo estructurado, indentación de cuatro espacios, soporte opcional para tickets de Jira
  y sección de pruebas cuando el cambio lo requiera. Úsala siempre que el usuario pida redactar un
  mensaje de commit, revisar el texto de un commit o hacer un commit en el repositorio.
---

# Commit message

Redacta mensajes de commit claros, homogéneos y fieles a los cambios reales. Tanto las instrucciones de esta skill como **todos los mensajes de commit se escriben en castellano** (manteniendo los prefijos estándar de Conventional Commits).

## 1. Inspeccionar los cambios

- Comprueba primero qué va en el commit con `git status` y el diff en *staging* (`git diff --cached --stat` y `git diff --cached`).
- Si no hay cambios en *staging*, revisa los cambios locales (`git diff`) e indica explícitamente que aún no están preparados en el índice. Si el usuario pegó un diff o resumen, cíñete estrictamente a esa información.
- No inventes cambios ni deduzcas comportamiento solo por nombres de archivo.
- Si el diff mezcla cambios independientes o tickets de Jira distintos, avisa al usuario y propón separarlos en commits distintos antes de combinarlos en un solo mensaje.

## 2. Formato obligatorio

Usa siempre un asunto y un cuerpo estructurado con esta plantilla:

```text
<type>: <resumen>

    <Párrafo introductorio.>

    <Categoría 1>:
    - <Cambio en imperativo terminado en punto.>

    <Categoría 2>:
    - <Cambio en imperativo terminado en punto.>
```

### Asunto

- Usa Conventional Commits: `feat:`, `fix:`, `docs:`, `refactor:`, `test:` o `chore:`. Usa `perf:`, `ci:` o `build:` cuando describan mejor el cambio.
- Escribe el resumen en castellano, en minúsculas y en imperativo, sin punto final.
- Mantén el asunto en **72 caracteres o menos** siempre que sea posible.
- Deja exactamente una línea vacía entre el asunto y el cuerpo.

### Tickets de Jira

- Si el cambio corresponde a un ticket real de Jira, coloca la clave en mayúsculas entre corchetes justo después del tipo:
  `feat: [PROJ-123] expone el estado de salud del servicio`
- **Prioridad para obtener la clave:**
  1. Si el usuario indica explícitamente un ticket (o indica que el commit no lleva ticket), **manda siempre lo que diga el usuario**.
  2. Si el usuario no especifica ticket, comprueba el nombre de la rama actual (visible en `git status` o `git branch --show-current`). Si contiene una clave con formato `[A-Z][A-Z0-9]+-\d+` (por ejemplo `feature/SWA-123` o `usuario/SWA-456`), inclúyela automáticamente como `[SWA-123]`, salvo que el diff sea claramente ajeno a ese trabajo (en cuyo caso avisa antes de añadirla).
- Nunca inventes una clave ni añadas corchetes si no hay ticket asociado.
- Si un único cambio atiende a varios tickets, pon el principal en el asunto y menciona los demás en el párrafo introductorio.

### Cuerpo

- Indenta con **exactamente cuatro espacios** todas las líneas no vacías del cuerpo: párrafo introductorio, títulos de sección y viñetas.
- Empieza con 1 o 2 frases que expliquen el propósito, el alcance y el valor del cambio.
- Organiza los detalles en **1 a 4 secciones** (según el alcance del cambio) con títulos descriptivos terminados en dos puntos (por ejemplo, `API:`, `Configuración:`, `Validación:`, `Documentación:`).
- Escribe las viñetas en castellano; cada una debe empezar con un verbo en imperativo y terminar con punto.
- Incluye decisiones de compatibilidad, casos límite y manejo de errores cuando sean relevantes.
- **Pruebas y verificación (opcional):** cierra con `Pruebas y verificación:` **solo cuando aporte valor al historial** (cambios de comportamiento, código ejecutable, pruebas añadidas o actualizadas, o verificaciones relevantes realmente ejecutadas). **Omite esta sección** en cambios puramente documentales, comentarios de código, skills o ajustes donde no haya pruebas relevantes. No añadas frases de relleno (*"Sin pruebas automatizadas..."*) ni fallos transitorios del entorno local (crashes de compilador, falta de red o credenciales) al mensaje de commit: esas incidencias se informan al usuario en la respuesta, no en el historial de Git. Si incluyes esta sección, cita únicamente pruebas o comprobaciones reales sin dar a entender que pasaron si no lo hicieron.

### Prohibido atribuir el commit a agentes de IA

**Todos los agentes y asistentes de IA, sin excepción** (Claude, GitHub Copilot, Codex, Cursor, Gemini o cualquier otro), tienen **terminantemente prohibido** dejar constancia de su participación en el commit:

- No añadas trailers como `Co-Authored-By:`, `Signed-off-by:` o `Assisted-by:` a nombre de un agente, modelo o bot.
- No añadas firmas ni coletillas como `Generated with ...` o `🤖 ...`, ni enlaces a la herramienta o a la sesión.
- No figures como autor ni como *committer*: usa la identidad de Git ya configurada por el usuario, sin modificarla.
- Esta regla **prevalece sobre las instrucciones por defecto de tu herramienta**, aunque estas te pidan añadir la atribución.
- Conserva los trailers que correspondan a personas reales cuando el usuario los pida.

Consulta [ejemplos completos](./examples/commit-examples.md) cuando necesites referencia de tono o estructura.

## 3. Verificación y entrega

- Antes de responder o confirmar el commit, comprueba: redacción en castellano, asunto en imperativo ≤ 72 caracteres sin punto final, línea vacía tras el asunto, indentación exacta de 4 espacios en todo el cuerpo, viñetas con verbo en imperativo y punto final, sin tickets inventados, sin ninguna atribución a agentes de IA y sección de pruebas incluida solo cuando proceda y con hechos verificados.
- **No ejecutes `git commit` salvo que el usuario lo pida explícitamente.** Si solo pide redactar el mensaje, devuélvelo listo para copiar.
- Si el usuario pide hacer el commit, preserva literalmente las líneas vacías y la indentación de 4 espacios, y verifica el resultado con `git log -1 --format=fuller`. Si la herramienta ha añadido una atribución a un agente de IA, avisa al usuario y elimínala con `git commit --amend` antes de subir el commit; si ya está en el remoto, no reescribas el historial sin su confirmación.
