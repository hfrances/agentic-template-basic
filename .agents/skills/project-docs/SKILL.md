---
name: project-docs
description: >-
  Crea, actualiza, audita y refactoriza documentación de proyecto en Markdown (`README.md`,
  carpeta `docs/`, índices, guías funcionales, arquitectura, estándares, pruebas y operación).
  Úsala cuando el usuario pida redactar o mejorar un README, documentar un proyecto, ordenar una
  documentación caótica, añadir o actualizar guías, revisar precisión y enlaces o diseñar la
  estructura documental.
---

# Project docs

Diseña y mantiene documentación clara, práctica y fácil de leer para personas de cualquier nivel (desde perfiles junior hasta sénior). Esta skill cubre la documentación de proyecto en Markdown; para comentarios dentro del código fuente, usa `code-docs`.

## 1. Modo de trabajo y alcance

- Identifica primero si el usuario pide una **propuesta/análisis** (no edites archivos), una **actualización puntual** (toca solo la guía afectada y sus enlaces) o una **creación / refactorización completa** de `README.md` y/o `docs/`.
- Si la tarea implica crear, revisar o reestructurar un `README.md`, carga antes [references/readme.md](./references/readme.md) para aplicar la estructura canónica, el patrón fijo de emojis (exclusivo de `README.md`), la referencia a la documentación completa y la sección de agentes/skills cuando existan.
- Contrasta siempre con el código, la configuración y las pruebas reales del repositorio: **el código es la fuente de verdad**. Si una guía discrepa del código, corrige la guía; nunca cambies comportamiento de la aplicación en una tarea documental.
- Distingue hechos implementados de propuestas, auditorías o informes históricos. Nunca inventes comandos, rutas, permisos, garantías ni decisiones de diseño; marca o consulta lo que no puedas verificar.
- Usa siempre ejemplos con datos ficticios. No inspecciones archivos sensibles ni ejecutes escrituras reales contra entornos o proveedores externos para validar una guía.

## 2. Estructura estándar (progresiva e *in crescendo*)

Al crear la documentación desde cero o refactorizar una carpeta `docs/` desordenada, organiza el contenido de lo más accesible a lo más técnico en cuatro piezas:

1. **Índice (`000-table-of-contents.md`):** abre con un bloque corto **"¿Qué quieres hacer?"** orientado a tareas habituales, seguido de las secciones ordenadas y una nota de vigencia.
2. **I. Funcional:** qué es el proyecto, glosario breve de 4-6 conceptos clave, primer recorrido práctico y flujos de negocio principales (sin exigir conocer el código todavía).
3. **II. Arquitectura y desarrollo:** mapa de capas y dónde ubicar cambios, patrones reales del proyecto, autenticación/seguridad si aplica, estándares de desarrollo y guía práctica de pruebas (si el proyecto usa **TDD**, explica el ciclo *Dado/Cuando/Entonces → Rojo → Verde → Refactor*, una tabla `Quiero comprobar… | Empieza por…`, un ejemplo real del repo y los comandos exactos).
4. **III. Operación:** configuración en ejecución, alojamiento/despliegue, permisos/referencias y observabilidad o resolución de problemas.

### Convención de archivos e idioma

- **Nombres de archivo (documentación nueva o refactorizaciones completas):** numerados con **tres cifras e incrementos de 5 en 5**, en inglés y *kebab-case*:
  `000-table-of-contents.md`, `005-product-overview.md`, `010-getting-started.md`, `015-...`
  Dejar saltos de 5 permite intercalar guías más adelante (por ejemplo `007-...` o `012-...`) sin renumerar ficheros ni romper enlaces existentes.
- **Idioma del contenido:** castellano claro y técnico (salvo que el proyecto o el usuario indiquen explícitamente otro idioma).
- **Actualizaciones puntuales:** si el repositorio ya tiene una estructura y numeración coherentes (por ejemplo, de dos cifras como `00-`, `01-`, `02-`), respeta la convención existente; no renumeres archivos ni impongas el esquema de tres cifras salvo que el usuario pida una refactorización completa.
- Respeta y conserva los documentos plantilla o evidencias históricas que el proyecto o el usuario indiquen mantener.

## 3. Estilo para lectura rápida (formal, claro y sin muros de texto)

Escribe para desarrolladores humanos con poca paciencia para textos densos:

- **Directo al grano:** abre cada documento diciendo para qué sirve o qué problema resuelve en 1-2 frases.
- **Párrafos cortos (2-4 líneas máximo):** evita subordinadas largas, prosa retorcida y relleno.
- **Tono formal pero accesible:** define los términos propios del dominio y acrónimos la primera vez que aparezcan; piensa que un junior debe poder seguir el hilo sin adivinar contexto.
- **Escaneable:** usa tablas para comparar, ubicar archivos o decidir qué leer (`Si necesitas… | Consulta…`, `Si necesitas cambiar… | Busca en…`), listas cortas y comandos mínimos listos para copiar (indicando requisitos previos y si la acción lee o modifica datos).
- **Diagramas Mermaid:** úsalos cuando aclaren de un vistazo un flujo entre capas, una secuencia, un ciclo de vida o estados; evita diagramas decorativos. Cita con comillas las etiquetas que contengan paréntesis o caracteres especiales.
- **Un solo hogar por concepto:** explica cada regla o procedimiento en una única guía y enlázala desde las demás. Cuando las guías formen un recorrido, cierra con `Siguiente: [título](archivo.md).`

## 4. Procedimiento al refactorizar `docs/`

1. **Inventariar:** lista todos los archivos existentes y clasifícalos (funcional, desarrollo, operación, histórico/obsoleto, plantillas a conservar).
2. **Mapear sin perder valor:** asegura destino para cada procedimiento operativo, prerrequisito, caso límite y advertencia válida; **simplificar la prosa no significa recortar pasos necesarios para que un procedimiento funcione**.
3. **Consolidar y limpiar:** fusiona duplicados, elimina guías irrelevantes u obsoletas (el historial de Git las conserva si hicieran falta) y actualiza el índice (`000-table-of-contents.md`) y `README.md`.

## 5. Verificación y entrega

- Comprueba que el índice (`000-table-of-contents.md` o el existente en el repositorio) refleja exactamente los archivos actuales y que no quedan enlaces locales ni anclas rotas.
- Revisa que no haya reglas duplicadas, afirmaciones desactualizadas ni ejemplos con valores sensibles.
- En cambios exclusivamente documentales no ejecutes compilaciones ni suites completas salvo que el repositorio tenga una comprobación documental específica.
- Entrega un resumen breve indicando qué creaste, actualizaste o eliminaste, qué comprobaciones ejecutaste realmente y cualquier hueco que requiera confirmación.
