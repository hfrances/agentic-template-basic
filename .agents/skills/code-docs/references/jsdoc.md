# Referencia de JSDoc / TSDoc (TypeScript y JavaScript)

Reglas específicas de sintaxis, etiquetas y validación para archivos `.ts`, `.tsx`, `.js` y `.jsx`. Complementa el criterio general de [SKILL.md](../SKILL.md).

## 1. Sintaxis y estilo

- Usa bloques `/** ... */` compatibles con **TSDoc** y los tooltips de TypeScript/IDE.
- Usa Markdown ligero cuando facilite la lectura; evita secciones decorativas.
- Referencia símbolos existentes con `{@link SymbolName}` (en línea) o `@see {@link SymbolName}` para facilitar la navegación en el IDE.
- **No uses etiquetas XML de .NET** (`<summary>`, `<param>`, `<remarks>`).
- **En TypeScript (`.ts`, `.tsx`), nunca repitas tipos:** no escribas `{string}`, `{Promise<User | null>}`, `@type` ni `@typedef` dentro de `@param` o `@returns`. TypeScript ya es la fuente de verdad de los tipos. (En `.js` puro sin tipos, usa anotaciones de tipo solo si el proyecto emplea typechecking basado en JSDoc).
- Para notas de implementación internas que no pertenecen al contrato del símbolo, usa comentarios normales `//` en lugar de `/** ... */`.

## 2. Estructura y correspondencia con estilo de API .NET

Empieza con **una frase de resumen en su propio párrafo**, separada del resto por una línea vacía (` *`). Los editores usan ese primer párrafo en autocompletado y listados.

Añade después solo los bloques o etiquetas necesarios, normalmente en este orden:

1. **Observaciones o comportamiento relevante:** efectos secundarios, persistencia, caché, concurrencia, prioridades o restricciones de entorno (párrafo libre o `@remarks` si es extenso).
2. **Parámetros (`@param`):** solo para parámetros con restricciones, unidades, valores por defecto no evidentes o semántica ambigua. Formato: `@param name - Description.` (sin `{Type}`).
3. **Resultado (`@returns`):** significado de `null`, `undefined`, colecciones vacías o prioridades; omítelo en `void` o `Promise<void>`.
4. **Errores (`@throws`):** tipo de error (`{@link ErrorType}`) con código funcional o condición comprobada.
5. **Ejemplo (`@example`):** bloque de código Markdown (`ts` / `tsx`) solo cuando aclare un uso difícil de expresar en prosa.

| Concepto de API .NET | Convención en JSDoc / TSDoc |
| --- | --- |
| `summary` | Primera frase en párrafo independiente al inicio de `/** ... */`. |
| `param` | `@param name - Explanation` solo si aporta valor (sin `{Type}`). |
| `returns` | `@returns Explanation of special cases` (sin `{Type}`). |
| `value` | Resumen y detalles sobre el significado de la propiedad o campo. |
| `remarks` | Párrafos tras el resumen o `@remarks` si el bloque es extenso. |
| `exception` | `@throws {@link ErrorType} Condition...` con errores confirmados. |
| `see` / `seealso` | `{@link Symbol}` en línea o `@see {@link Symbol}`. |
| `example` | `@example` seguido de un bloque de código `ts` / `tsx`. |

No conviertas esta lista en plantilla obligatoria ni documentes todos los parámetros por rutina. Puedes adelantar una precondición o advertencia crítica si es esencial para usar correctamente el símbolo.

## 3. Casos propios del ecosistema JS/TS y React

- **Hooks y componentes React:** documenta contratos de estado o efectos no evidentes, requisitos de contexto/provider, interacción con caché/almacenamiento local (IndexedDB, React Query) o restricciones de ejecución exclusiva en cliente.
- **Funciones de servidor y endpoints (por ejemplo, Server Actions o handlers):** indica requisitos de autenticación/rol, uso exclusivo en servidor (`server-only`), efectos secundarios y códigos funcionales de error.
- **Promesas (`Promise`):** documenta únicamente errores confirmados en la implementación o dependencias, indicando cuándo la promesa se rechaza con un error de dominio o validación si afecta al manejo del llamador. No enumeres errores genéricos de red o infraestructura por rutina.

## 4. Ejemplos

### Prohibido: repite firma y duplica tipos

```ts
/**
 * Gets an item by ID.
 *
 * @param {string} id - The item identifier.
 * @returns {Promise<ItemDto>} The item found.
 */
async function getItemById(id: string): Promise<ItemDto>;
```

### Evidente: no añadir comentario

```ts
export const isDomainError = (value: unknown): value is DomainError =>
  value instanceof DomainError;
```

### Útil: prioridad y caso especial en el retorno

```ts
/**
 * Resolves the active period for read-only views.
 *
 * Prioritizes the period in `ACTIVE` status. When none is active,
 * returns the most recent period ordered by `startDate` descending.
 *
 * @returns The resolved period, or `null` when no periods exist.
 */
async function getDefaultPeriod(): Promise<PeriodDto | null>;
```

### Útil: restricción de uso e invariante de concurrencia

```ts
/**
 * Flushes pending local mutations to the server in the background.
 *
 * Call only while online with a valid session. Confirmed items are removed
 * from the local queue by `clientCommandId` so concurrent UI writes are not lost.
 */
async function flushPendingCommands(userId: string): Promise<void>;
```

### Útil: propiedad con límite explícito

```ts
interface OfflineSessionState {
  /**
   * Indicates whether the local token allows operating in offline views.
   *
   * Does not verify whether the remote session was revoked or grant extra
   * permissions once changes sync with the server.
   */
  hasLocalAuthorization: boolean;
}
```

### Útil: validación y `@throws` sin `@returns` redundante

```ts
/**
 * Validates that all entities referenced by the entry exist and match scope.
 *
 * Verifies that the period is `ACTIVE` and that, when `memberId` is provided,
 * the member belongs to the specified group and period.
 *
 * @throws {@link DomainError} With `INVALID_REFERENCE` (400) if a referenced
 * entity does not exist, `PERIOD_NOT_ACTIVE` (400) if the period is closed, or
 * `MEMBER_MISMATCH` (400) if the member belongs to another group.
 */
async function validateEntryReferences(input: EntryReferenceInput): Promise<void>;
```

*(Los ejemplos están en inglés solo como muestra de formato; redacta siempre en el idioma que siga el repositorio actual).*

## 5. Linting y validación

- **No actives ni impongas reglas de linter que exijan JSDoc obligatorio** en todos los símbolos exportados (por ejemplo `jsdoc/require-jsdoc`) sin decisión expresa del equipo: incentivan comentarios de relleno.
- Si el repositorio ya tiene reglas de ESLint/TSDoc activas, respétalas sin desactivarlas ni añadir comentarios vacíos para acallarlas.
- Verifica que la tarea documental no introduce errores ejecutando el typecheck y linter del proyecto (por ejemplo `tsc --noEmit`, `pnpm typecheck` o `eslint` sobre los archivos tocados).

## 6. Referencias oficiales

- [TSDoc: especificación de etiquetas](https://tsdoc.org/)
- [TypeScript Handbook: JSDoc Reference](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html)
