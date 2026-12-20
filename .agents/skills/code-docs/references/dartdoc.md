# Referencia de Dartdoc (Dart y Flutter)

Reglas específicas de sintaxis, organización y validación para archivos `.dart`. Complementa el criterio general de [SKILL.md](../SKILL.md).

## 1. Sintaxis y estilo

- Usa `///` para comentarios de documentación **Dartdoc**.
- Usa Markdown ligero cuando ayude a leer; evita encabezados decorativos y bloques innecesariamente largos.
- Usa referencias entre corchetes como `[UserRepository]` o `[refreshToken]` para enlazar símbolos y parámetros existentes.
- **No uses etiquetas XML de .NET ni etiquetas de JSDoc:** evita `<summary>`, `<param>`, `<remarks>`, `@param`, `@returns` o `@throws`. Dartdoc expresa parámetros, resultados y errores en **prosa**.
- Para notas de implementación internas que no forman parte de la API, usa comentarios normales `//` en lugar de `///`.
- Conserva los términos propios de Dart cuando describan el comportamiento real (por ejemplo, *isolate*; no lo sustituyas por «hilo» o «proceso»).

## 2. Estructura y correspondencia con estilo de API .NET

Empieza con **una frase de resumen en su propio párrafo**, separada del resto mediante una línea `///` vacía. Dartdoc usa ese primer párrafo como resumen en los listados de tipos y miembros.

Después del resumen, añade solo los párrafos necesarios, normalmente en este orden:

1. **Parámetros y precondiciones:** restricciones, unidades, valores especiales y valores predeterminados relevantes, referenciando cada parámetro como `[paramName]`.
2. **Resultado o valor:** significado del resultado, casos de `null`, colecciones vacías o estados especiales.
3. **Observaciones:** efectos secundarios, persistencia, caché, concurrencia, prioridades y restricciones de uso.
4. **Excepciones:** tipo de error (`[ExceptionType]`) y condición concreta comprobada.
5. **Ejemplo:** bloque de código Markdown `dart` solo cuando aclare un uso difícil de explicar en prosa.

| Concepto de API .NET | Convención en Dartdoc |
| --- | --- |
| `summary` | Primera frase en párrafo independiente al inicio del comentario `///`. |
| `param` | Párrafo en prosa sobre el parámetro, referenciado como `[parameter]`. |
| `returns` | Párrafo que explica el resultado y sus casos especiales. |
| `value` | Resumen y detalles sobre el significado del valor de la propiedad. |
| `remarks` | Párrafos adicionales con observaciones, efectos y restricciones. |
| `exception` | Frase en prosa indicando `[ExceptionType]` y la condición verificada. |
| `see` / `seealso` | Referencias a símbolos existentes mediante `[Type]` o `[member]`. |
| `example` | Bloque de código Markdown (`dart`) dentro del comentario. |

- En comentarios breves bastan párrafos sin título. Solo en contratos extensos puedes usar títulos en negrita (por ejemplo `**Parámetros**` / `**Parameters**`, `**Observaciones**` / `**Remarks**`, `**Excepciones**` / `**Exceptions**`) separados por líneas `///` vacías como ayuda visual, nunca como plantilla obligatoria.
- Documenta únicamente errores comprobados en la implementación o en sus dependencias. **Distingue entre una excepción lanzada síncronamente al invocar el método y un `Future` que finaliza con error** cuando esa diferencia afecte a quien llama.

## 3. Ejemplos

### Prohibido: repite la firma sin aportar contrato

```dart
/// Obtiene un usuario por su ID.
///
/// [id] es el identificador del usuario.
///
/// Devuelve el usuario encontrado.
Future<User?> getUserById(String id);
```

### Evidente: no añadir comentario

```dart
bool get isLoading => _pendingRequests > 0;
```

### Útil: contrato de caché, `null` y error confirmado

```dart
/// Obtiene un usuario del servidor sin utilizar la caché local.
///
/// Devuelve `null` cuando el servidor responde que el usuario no existe.
///
/// El Future finaliza con [SessionExpiredException] si la sesión ha dejado
/// de ser válida.
Future<User?> getUserById(String id);
```

### Útil: restricción de orden de llamadas

```dart
/// Inicia la sincronización con las credenciales almacenadas.
///
/// Debe invocarse después de guardar la sesión, ya que el proceso
/// de sincronización lee las credenciales del almacenamiento local.
Future<void> startSync();
```

### Útil: propiedad con límite explícito

```dart
/// Indica si la sesión tiene fecha de inicio y no tiene fecha de finalización.
///
/// No comprueba si el dispositivo sigue conectado o activo en tiempo real.
bool get isSessionActive =>
    sessionStartTime != null && sessionEndTime == null;
```

### Útil: validación, transacción y error en `Future`

```dart
/// Guarda el perfil e incrementa su número de revisión.
///
/// La capacidad de [profile] debe ser finita y positiva, y la eficiencia
/// debe estar en el rango `(0, 1]`.
///
/// Si [profile] queda marcado como predeterminado, los demás perfiles dejan
/// de serlo dentro de la misma transacción.
///
/// El Future finaliza con [ArgumentError] si la capacidad o la eficiencia
/// incumplen estas restricciones.
Future<void> save(DeviceProfile profile);
```

*(Los ejemplos están en español como muestra de formato; redacta siempre en el idioma que siga el repositorio actual).*

## 4. Análisis y validación

- **No actives ni impongas `public_member_api_docs`** en `analysis_options.yaml` como requisito global sin decisión expresa del equipo: incentiva comentarios de relleno.
- Si el proyecto ya tiene reglas de análisis activas (como `comment_references` o `dangling_library_doc_comments`), corrige las referencias rotas sin suprimir advertencias con `// ignore:`.
- Valida los cambios con `dart analyze` (o `flutter analyze` en proyectos Flutter) para verificar que todas las referencias `[Symbol]` resuelven correctamente y no se introducen advertencias.

## 5. Referencias oficiales

- [Effective Dart: Documentation](https://dart.dev/effective-dart/documentation)
- [Dart doc comments: References](https://dart.dev/tools/doc-comments/references)
