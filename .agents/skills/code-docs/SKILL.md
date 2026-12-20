---
name: code-docs
description: >-
  Crea, revisa y actualiza documentación dentro del código fuente (XML docs en C#/.NET,
  JSDoc/TSDoc en TypeScript/JavaScript y Dartdoc en Dart/Flutter) priorizando contratos,
  restricciones y decisiones útiles frente a comentarios de relleno. Úsala cuando el usuario
  pida documentar clases, métodos, funciones, propiedades o configuración, o revisar y limpiar
  comentarios de documentación existentes.
---

# Code docs

> Un comentario merece existir cuando aporta información útil que no se deduce fácilmente del nombre, la firma, los tipos o el código inmediato.
> La utilidad se mide por los contratos, restricciones y decisiones que permite entender, no por el número de comentarios. **Es preferible no documentar un elemento antes que añadir un comentario de relleno.**

Esta skill aplica al crear, revisar o actualizar comentarios de documentación en código fuente. No exige documentar masivamente todos los miembros ni autoriza cambios de comportamiento.

**Idioma de los comentarios:** sigue la convención del repositorio actual (`AGENTS.md`, `GEMINI.md` o los comentarios ya existentes del proyecto). Si el repositorio no define idioma ni tiene precedente claro, consúltalo con el usuario antes de escribir comentarios nuevos.

## 1. Elegir la referencia de formato

Carga únicamente la referencia correspondiente al lenguaje o formato que estés tocando antes de editar:

| Lenguaje / archivos | Formato | Referencia |
| --- | --- | --- |
| C# / .NET (`.cs`) | XML docs (`///`) | [references/xmldoc.md](./references/xmldoc.md) |
| TypeScript / JavaScript (`.ts`, `.tsx`, `.js`, `.jsx`) | JSDoc / TSDoc (`/** ... */`) | [references/jsdoc.md](./references/jsdoc.md) |
| Dart / Flutter (`.dart`) | Dartdoc (`///`) | [references/dartdoc.md](./references/dartdoc.md) |

Para soportar otro formato en el futuro (por ejemplo, `docstring.md` o `godoc.md`), añade su archivo en `references/` con la sintaxis y validaciones propias y regístralo en esta tabla sin duplicar las reglas generales.

## 2. Qué documentar

Documenta un elemento cuando puedas explicar algo concreto y verificable:

- **Contrato:** precondiciones, garantías, resultados especiales y condiciones o códigos de error.
- **Comportamiento no evidente:** prioridades, valores predeterminados, estados especiales y casos límite.
- **Efectos secundarios:** red, persistencia, almacenamiento local, creación o modificación de recursos, eventos y caché.
- **Restricciones:** permisos/roles, concurrencia, cancelación, orden obligatorio de llamadas o límites de entorno (cliente/servidor).
- **Decisiones técnicas:** motivos de una solución que podría parecer incorrecta o innecesaria.
- **Relaciones relevantes:** colaboración importante con otros componentes, repositorios o hooks.
- **Procedencia:** documentación oficial de la entidad, enum, propiedad u operación externa representada.

No hay que cubrir todos estos puntos en cada comentario. Que un miembro sea público o exportado no obliga a documentarlo; un miembro privado o interno sí puede necesitar documentación importante.

| Elemento | Información que aporta valor |
| --- | --- |
| Clase, servicio o caso de uso | Responsabilidad real, límites de capa y efectos del flujo completo. |
| Método o función | Precondiciones, resultados especiales, errores relevantes y efectos externos. |
| Constructor | Requisitos de inicialización o efectos no evidentes; no repetir la lista de dependencias. |
| Propiedad o constante | Unidades, rango, valores centinela, persistencia o significado de `null` / ausencia. |
| Enum o unión literal | Significado funcional de sus estados, transiciones o equivalencia con un proveedor. |
| DTO / Request / Input / Result | Restricciones de campos y significado del resultado; no repetir tipos. |
| Miembro privado o interno | Invariantes y decisiones que un mantenedor podría romper. |

### Propiedades de configuración

Un nombre de opción o clave rara vez explica por sí solo qué debe configurar un mantenedor. En clases o esquemas de configuración documenta, cuando corresponda:

- Qué recurso o comportamiento selecciona y para qué se utiliza.
- Qué formato o valor espera (GUID, nombre, URL, ID completo de recurso, lista, mapa, etc.).
- Dónde obtener el valor y con qué identificadores parecidos no debe confundirse.
- Ruta de configuración, valor predeterminado y requisitos de validación.
- Qué significa dejarlo vacío, usar `null` o activar/desactivar una opción booleana.
- Requisitos previos y efectos sobre permisos, recursos o entornos.
- Un ejemplo concreto cuando el formato no sea evidente.

Comprueba el recorrido completo: enlace de configuración, registro de opciones, validación y consumidor. Si una opción no se propaga o no se utiliza, indícalo expresamente en lugar de atribuirle un efecto inexistente. La nulabilidad del tipo no prueba que una opción sea opcional: el validador puede exigirla al arrancar.

## 3. Estilo, tono y colocación

- Escribe para quien utiliza o mantiene el símbolo: lenguaje técnico habitual, concreto y directo, sin academicismo ni tono de informe de auditoría.
- Evita cadenas de negaciones defensivas («no acredita», «no afirma», «no demuestra») y giros artificiales («carece de final», «conserva la ausencia de dato»). Describe primero qué significa el valor o la operación y después sus límites relevantes.
- Conserva términos técnicos precisos de la plataforma cuando describan el comportamiento real (por ejemplo, transacción, idempotente, borrado lógico, UTC, isolate, Server Action, cookie HttpOnly).
- Separa el resumen inicial (una frase autónoma) de los detalles (parámetros, resultados, observaciones y errores) para no comprimir todo en una sola frase.

### Colocación y líneas en blanco

- Coloca siempre el bloque documental **inmediatamente pegado** a la declaración que documenta (o a sus atributos, anotaciones o decoradores), **sin ninguna línea en blanco** entre el cierre del comentario y la declaración.
- Cuando separes un tipo o miembro del bloque anterior (por ejemplo, tras un cierre `}`), la línea en blanco va **antes** del inicio del comentario documental, nunca después.

Incorrecto (comentario pegado al cierre anterior y separado de su declaración):

```text
}
<doc-comment>

<declaration>
```

Correcto (línea en blanco antes del comentario y cero líneas en blanco antes de la declaración o sus atributos/anotaciones):

```text
}

<doc-comment>
<optional attributes / annotations / decorators>
<declaration>
```

## 4. Qué evitar

1. Parafrasear el nombre (`Gets the project` / «Obtiene el proyecto» para `getProject`).
2. Narrar instrucciones evidentes o describir la implementación línea por línea.
3. Frases vacías («Gestiona la lógica de…», «Se encarga de…») sin responsabilidad concreta.
4. Repetir tipos, nombres de parámetros o valores de retorno sin explicar su significado.
5. Inventar permisos, excepciones, caché, reintentos, seguridad, rendimiento o motivaciones.
6. Pegar la misma plantilla a todos los miembros o dejar etiquetas/apartados vacíos.
7. Añadir comentarios para cumplir una cuota o descripciones mecánicas (`Name value`).
8. Cambiar lógica ejecutable, firmas o configuración de compilación/linting en una tarea documental.
9. Borrar una referencia oficial útil solo porque el resumen actual sea redundante.
10. Presentar una limitación desconocida o no verificada como contrato confirmado.

## 5. Procedimiento de revisión y entrega

1. **Investiga antes de escribir:** revisa la firma, la implementación, los llamadores, la validación de configuración y las pruebas existentes.
2. **Preserva lo valioso:** conserva comentarios correctos y URLs oficiales externas; corrige contratos desactualizados y simplifica textos largos sin perder restricciones.
3. **Aplica la prueba de eliminación** al comentario completo y a sus detalles/etiquetas:
   - ¿Dice algo que no se deduzca fácilmente del nombre, la firma y los tipos?
   - ¿Ayuda a utilizar, mantener o modificar el elemento?
   - ¿Es específico, verdadero y comprobable en el código?
   - ¿Explica un contrato, restricción o decisión en lugar de narrar lo obvio?
   - **Si lo elimino, ¿se pierde información importante o una referencia útil?**
   Si la respuesta a la última pregunta es no, simplifica o elimina el comentario donde la política del compilador o linter lo permita. Si existe obligación de documentar miembros públicos, resuélvelo con información útil y concisa, nunca con relleno.
4. **No adivines:** si detectas una ambigüedad que no puedes confirmar en el código, infórmala al usuario fuera del comentario en lugar de inventarla.
5. **Valida y resume:** ejecuta las comprobaciones de la referencia de formato correspondiente y revisa el diff de los archivos modificados para confirmar que no quedó ninguna línea en blanco entre el final de un comentario documental y su declaración (o atributos, anotaciones o decoradores), ni comentarios pegados al cierre `}` anterior. Al terminar, comunica brevemente qué información importante documentaste y qué ambigüedades quedaron sin verificar; no enumeres comentarios triviales.
