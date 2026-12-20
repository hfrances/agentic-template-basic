# Referencia de XML docs para C# y .NET

Reglas específicas de sintaxis, convenciones y validación para archivos `.cs`. Complementa el criterio general de [SKILL.md](../SKILL.md).

## 1. Sintaxis y etiquetas

Usa comentarios de documentación con tres barras (`///`) y XML válido. No uses sintaxis de enlaces Markdown ni de otros formatos (como Dartdoc) dentro de comentarios XML.

| Etiqueta | Cuándo utilizarla |
| --- | --- |
| `summary` | Propósito o significado del elemento en una frase independiente. |
| `param` / `typeparam` | Semántica o restricciones de parámetros y parámetros genéricos. |
| `returns` | Significado del resultado: `null`, ausencia, colección vacía o estados especiales. |
| `value` | Significado del valor de una propiedad cuando necesite explicación propia. |
| `remarks` | Detalles de uso, efectos secundarios, permisos, concurrencia y decisiones. |
| `exception` | Tipo de excepción y condición concreta comprobada en la implementación. |
| `example` / `code` | Ejemplo breve que aclare un uso no evidente. |
| `see` / `seealso` | Referencias a símbolos de C# (`cref`) o documentación externa (`href`). |
| `paramref` / `typeparamref` | Referencias a parámetros dentro de una explicación. |
| `c` / `para` / `list` | Código en línea, párrafos y listas XML. |
| `inheritdoc` | Reutilización de un contrato idéntico en implementaciones o sobrescrituras. |

Orden orientativo: `summary`, parámetros, resultado o valor, `remarks`, excepciones, ejemplo y referencias relacionadas. Incluye solo lo necesario y respeta las exigencias del compilador.

Para decisiones puramente internas que no pertenecen al contrato público (por ejemplo, por qué se mantiene un formato de proveedor o por qué una escritura va dentro de un bloqueo), usa comentarios normales `//` junto a la decisión.

## 2. Formato multilínea obligatorio

- En todos los archivos, incluidos comentarios breves existentes al tocarlos, escribe la apertura, el contenido y el cierre de `summary`, `remarks`, `param`, `returns`, `exception` y demás bloques documentales en líneas independientes.
- Todas las líneas llevan `///`. Divide frases largas en varias líneas sin alterar su significado.
- Usa `<para>` para separar asuntos distintos dentro de un único `<remarks>`; no abras varios bloques `<remarks>` en el mismo comentario.
- Mantén en línea `<see ... />` y `<paramref ... />` dentro de la frase.
- Las etiquetas vacías como `<inheritdoc />` no necesitan apertura y cierre separados.
- Conserva íntegros los destinos largos de `href` (sin partir la URL).

## 3. Resumen, detalles y XML válido

El `<summary>` debe leerse de forma autónoma en IntelliSense. No comprimas propósito, parámetros, resultados y errores en una sola frase.

```csharp
/// <summary>
/// Downloads the requested package version.
/// </summary>
/// <param name="input">
/// Identifies the feed, package version, and cache preference.
/// </param>
/// <param name="cancellationToken">
/// Cancels the operation and its outbound requests.
/// </param>
/// <returns>
/// The content stream and metadata needed to send the file.
/// </returns>
/// <remarks>
/// <para>
/// The caller is responsible for disposing the returned stream.
/// </para>
/// </remarks>
```

Reglas de referencias y escape XML:

- Símbolos de C#: `<see cref="ExecutionSummary"/>` (usa el nombre completo si es ambiguo).
- Parámetros: `<paramref name="cancellationToken"/>`.
- Palabras clave del lenguaje: `<see langword="null"/>`, `<see langword="true"/>`.
- Código en línea: `<c>net10.0</c>`.
- URLs externas: siempre `href`, nunca `cref`.
- Escapa caracteres reservados en texto y atributos: `&amp;`, `&lt;`, `&gt;`.
- Los nombres en `param` y `typeparam` deben coincidir exactamente con la firma actual, incluidos `record` y constructores primarios; elimina referencias a parámetros retirados.

## 4. URLs oficiales de entidades externas

**Convención por defecto: usa `<seealso href="...">` para una referencia externa independiente**, dejando `<summary>` para explicar la entidad:

```csharp
/// <summary>
/// Status reported by the external provider for a Git reference.
/// </summary>
/// <seealso href="https://learn.microsoft.com/en-us/rest/api/azure/devops/git/refs/list?view=azure-devops-rest-6.0&amp;tabs=HTTP#gitstatusstate">
/// External GitStatusState reference.
/// </seealso>
```

Usa `<remarks>` con `<see href="...">` cuando el enlace forme parte de una explicación:

```csharp
/// <remarks>
/// Values correspond to the
/// <see href="https://learn.microsoft.com/en-us/rest/api/azure/devops/git/refs/list?view=azure-devops-rest-6.0&amp;tabs=HTTP#gitstatusstate">
/// external GitStatusState contract</see>.
/// </remarks>
```

Al revisar enlaces existentes:

1. Conserva todas las URLs útiles (estén en `summary` o en `remarks`).
2. Si `summary` contiene solo la URL, escribe una descripción concreta y mueve el enlace a `seealso`.
3. Si `remarks` tiene una URL suelta, pásala a `seealso`; si explica una relación, conserva `remarks` con `see`.
4. No dupliques la misma URL en `summary`, `remarks` y `seealso`.
5. No elimines parámetros de consulta, anclas ni versiones del contrato al normalizar (el paso de `&` a `&amp;` es solo escape XML).
6. No actualices una versión antigua del enlace sin comprobar que corresponde al modelo implementado.
7. Ten presente que el compilador valida el XML, no si la URL existe ni si Swagger/generadores muestran `seealso`; cuando una referencia sea esencial para consumidores OpenAPI/Swagger, comprueba el resultado generado y usa `remarks` si hace falta, sin modificar el pipeline documental por tu cuenta.

## 5. Casos específicos de C# y .NET

### Propiedad con semántica no evidente

```csharp
/// <summary>
/// Indicates whether any step failed, was skipped, or is pending.
/// </summary>
/// <remarks>
/// This is not the inverse of <see cref="Succeeded"/>:
/// a result containing only planned steps satisfies neither property.
/// </remarks>
```

### Excepciones y métodos asíncronos

```csharp
/// <exception cref="OperationCanceledException">
/// The operation was canceled through <paramref name="cancellationToken"/>.
/// </exception>
```

- Documenta `<exception>` solo si la implementación o sus dependencias confirman realmente esa excepción; no pegues listas genéricas.
- En métodos `Task` / `ValueTask`, distingue una validación síncrona de un fallo al esperar la tarea cuando afecte al contrato.

### Interfaces, herencia y `record`

- Documenta el contrato compartido en la interfaz o tipo base cuando corresponda.
- Usa `/// <inheritdoc />` solo si la implementación cumple exactamente ese contrato (añade `<remarks>` propios si aporta detalles extra) y existe realmente un miembro base o interfaz del que heredar.
- Recuerda que el compilador conserva `<inheritdoc />` sin expandirlo en el XML emitido; comprueba si las herramientas consumidoras lo resuelven antes de depender exclusivamente de él.
- En `record` y constructores primarios, documenta los parámetros con `<param name="...">` usando sus nombres reales; no copies plantillas de propiedades.

## 6. Políticas del compilador y validación

Antes de añadir o eliminar comentarios en un proyecto .NET, inspecciona `Directory.Build.props` y el `.csproj` afectado para comprobar si están activos `GenerateDocumentationFile`, `TreatWarningsAsErrors`, `CS1591` o `CS1573`:

- **Si `CS1591` aplica**, no elimines comentarios públicos mecánicamente aunque sean redundantes: sustitúyelos por una descripción breve y útil.
- **Si `CS1573` aplica**, al documentar un parámetro documenta de forma concisa y veraz todos los parámetros requeridos por esa firma (y análogamente `typeparam`).
- Mantén XML válido incluso en proyectos sin `GenerateDocumentationFile` activo.
- **No añadas `NoWarn`, no desactives advertencias ni cambies `GenerateDocumentationFile`** para sortear reglas documentales sin aprobación explícita.

Valida los proyectos afectados compilando en Debug y Release:

```powershell
dotnet build <solution-or-project> --configuration Debug
dotnet build <solution-or-project> --configuration Release
```

Para proyectos sin generación de archivo XML, revisa además manualmente el cierre de etiquetas, los escapes (`&amp;`, `&lt;`, `&gt;`) y la correspondencia de `cref` y `param`.

## 7. Referencias oficiales

- [Etiquetas XML recomendadas por Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/recommended-tags)
- [Comentarios de documentación XML en C#](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/xmldoc/)
