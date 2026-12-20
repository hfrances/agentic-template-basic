# Guía canónica de README

Referencia específica para crear, revisar o refactorizar el `README.md` de un repositorio. Complementa los criterios de veracidad, estilo directo y verificación de [SKILL.md](../SKILL.md).

## 1. Propósito del README

El `README.md` es la puerta de entrada del repositorio. Debe resolver cinco preguntas en pocos minutos, incluso para un desarrollador junior que llega por primera vez:

1. **Qué es este repositorio** y qué problema resuelve.
2. **Qué necesito instalado** antes de tocar nada.
3. **Cómo lo pongo en marcha la primera vez** (desde `git clone` hasta la configuración inicial) y **cómo lo arranco las siguientes veces** en el día a día.
4. **Cómo se prueba, compila y publica.**
5. **Dónde está la documentación completa**, qué **agentes/skills de IA** trae el repo y qué reglas de **contribución y licencia** aplican.

### Regla de delegación a `docs/`

El README debe seguir siendo ágil y escaneable. Cuando la preparación inicial, la configuración de entorno o el despliegue superen ~15-20 líneas o impliquen varios servicios/permisos, **resume los pasos clave en el README y enlaza a la guía detallada dentro de `docs/`** en lugar de duplicar el manual entero en la raíz.

## 2. Convención de emojis (exclusiva de `README.md`)

Usa siempre el mismo patrón de emojis en los encabezados de nivel `##` del `README.md` para facilitar la lectura visual entre proyectos. **No traslades emojis a las guías dentro de `docs/`.**

| Sección | Encabezado en castellano | Encabezado en inglés | Cuándo incluirla |
| --- | --- | --- | --- |
| Índice *(opcional)* | `## 📑 Tabla de contenido` | `## 📑 Table of Contents` | Solo si el README supera ~80-100 líneas. |
| Paquetes *(librerías)* | `## 📦 Paquetes` | `## 📦 Packages` | Repositorios que publican una o varias librerías. |
| Requisitos | `## 🧰 Requisitos previos` | `## 🧰 Prerequisites` | Siempre en aplicaciones; en librerías, para desarrollo local. |
| Instalación *(librerías)* | `## 🛠️ Instalación` | `## 🛠️ Installation` | Repositorios de librerías/paquetes consumibles. |
| Primera vez *(apps)* | `## 🚀 Puesta en marcha (primera vez)` | `## 🚀 First-Time Setup` | Siempre en aplicaciones y servicios. |
| Día a día / Quick Start | `## ⚡ Uso diario` | `## ⚡ Quick Start` | Siempre: comandos habituales (apps) o ejemplo mínimo (librerías). |
| Pruebas *(si va aparte)* | `## 🧪 Pruebas` | `## 🧪 Testing` | Cuando tenga varios niveles o comandos que merezcan bloque propio. |
| Compilar y publicar | `## 🚢 Compilar y publicar` | `## 🚢 Build and Publish` | Siempre que exista artefacto, imagen o paquete publicable. |
| Documentación | `## 📚 Documentación` | `## 📚 Documentation` | Siempre que exista carpeta `docs/` o guías complementarias. |
| Agentes e IA | `## 🤖 Agentes de IA y skills` | `## 🤖 AI Agents and Skills` | Siempre que el repo incluya `AGENTS.md`, `GEMINI.md` o `.agents/skills/`. |
| Contribución | `## 🤝 Contribución` | `## 🤝 Contributing` | Cuando existan guías de contribución, código de conducta o seguridad. |
| Licencia | `## 📜 Licencia` | `## 📜 License` | Siempre (enlace a `LICENSE` en open source o nota de uso interno). |

Omite las secciones que no apliquen al repositorio; nunca dejes secciones vacías ni enlaces a archivos inexistentes.

## 3. Estructura canónica para aplicaciones y servicios

1. **Cabecera:**
   - Badges reales arriba del todo solo si existen (CI, versión, cobertura, licencia). Nunca inventes badges.
   - `# Nombre del proyecto` + 1-2 frases claras diciendo qué hace, para quién sirve y stack principal (sin jerga interna sin explicar).
   - Una línea destacada enlazando a la documentación completa (`docs/000-table-of-contents.md` o el índice real del repo).
2. **`## 📑 Tabla de contenido`** *(solo si el README es largo).*
3. **`## 🧰 Requisitos previos`:**
   - Herramientas y versiones exactas (Git, SDK/runtime, gestor de paquetes, Docker, CLI de nube, acceso a feeds privados).
   - Comandos breves de comprobación cuando ayuden a un junior a verificar su máquina.
4. **`## 🚀 Puesta en marcha (primera vez)`:**
   - Lista numerada, en orden y lista para copiar:
     1. Clonar el repositorio (`git clone <url>` y `cd <carpeta>`, añadiendo `--recurse-submodules` si usa submodulos).
     2. Restaurar o instalar dependencias.
     3. Preparación inicial de un solo uso (copiar `.env.example`, levantar base de datos como PostgreSQL, aplicar migraciones/seed, login inicial o permisos locales).
   - Si el paso 3 es extenso, resume los hitos y enlaza a la guía detallada en `docs/`.
5. **`## ⚡ Uso diario`:**
   - Separado explícitamente de la primera vez: los 1-3 comandos para arrancar el proyecto cada día (local, Docker o IDE) y las URLs locales resultantes (web, API, Swagger, dashboard).
   - Si las pruebas son 1-2 comandos cortos, pueden ir aquí; si tienen más detalle, usa **`## 🧪 Pruebas`** y enlaza a la guía de testing/TDD de `docs/`.
6. **`## 🚢 Compilar y publicar`:**
   - Comandos concretos para generar el artefacto o imagen de publicación y qué incluye el resultado. Enlaza a la guía de alojamiento/despliegue en `docs/` si hay varios modos o entornos.
7. **`## 📚 Documentación`:**
   - Enlace principal al índice de la documentación completa y 3-4 accesos directos a las guías clave (recorrido funcional, arquitectura, estándares/TDD, configuración/operación).
8. **`## 🤖 Agentes de IA y skills`** *(cuando el repo tenga configuración de agentes):*
   - Indica qué archivo define las instrucciones del proyecto para agentes (por ejemplo `AGENTS.md` o `GEMINI.md`) con enlace directo.
   - Incluye una tabla breve (`Skill | Cuándo usarla`) con las skills **reales** disponibles en `.agents/skills/` (sin inventar ninguna).
   - Enlaza a la guía de seguridad o protección de secretos para agentes si el repositorio dispone de una.
9. **`## 🤝 Contribución`:**
   - Evita frases vacías (*«PRs welcome»* sin instrucciones); concreta en 4-5 puntos cómo contribuir de verdad según el tipo de repositorio:
     - **Proyecto privado / de equipo:** flujo de ramas (incluyendo clave de ticket si aplica), enlace a los estándares de desarrollo y pruebas/TDD en `docs/`, formato de commits (mencionando la skill `commit-message` si existe), actualización de documentación cuando cambien contratos, prohibición de subir secretos y PRs pequeñas y enfocadas.
     - **Proyecto open source:** abrir issue antes de cambios grandes o para reportar bugs con pasos de reproducción, *fork* + rama + pruebas en verde antes de la PR, convenciones de código/commits y enlace a `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md` y `SECURITY.md` (reporte privado de vulnerabilidades) **solo si existen en el repo**; si faltan, informa al usuario en el resumen final sin dejar enlaces rotos.
10. **`## 📜 Licencia`:**
    - Comprueba primero si el repositorio ya tiene un archivo `LICENSE` (o metadatos explícitos como `PackageLicenseExpression` en `.csproj` o `"license"` en `package.json`). Si existe, indica esa licencia real y enlaza a `[LICENSE](LICENSE)` cuando el archivo esté presente.
    - Si es un **proyecto privado o corporativo**, redacta un aviso explícito y rotundo de **software propietario y confidencial, todos los derechos reservados**, indicando uso interno exclusivo y prohibición de copia, distribución, publicación o reutilización externa sin autorización expresa por escrito (en lugar de frases débiles como *«no incluye archivo LICENSE»*).
    - Si **no hay evidencia clara** de la licencia ni de si el repositorio es privado u open source, **pregunta al usuario antes de rellenar esta sección** (por ejemplo: licencia MIT, Apache-2.0, proyecto privado/propietario u otra) y adapta también el tono de `## 🤝 Contribución` en consecuencia.
    - Si aún no se ha decidido y el usuario quiere generar el README igualmente, **nunca inventes una licencia ni pongas enlaces rotos**: deja una nota breve indicando que la licencia está pendiente de definir y señálalo en el resumen final.

## 4. Variante para librerías y paquetes

Para repositorios que publican paquetes (NuGet, npm, pub.dev, etc.), conserva la cabecera, `## 📚 Documentación`, `## 🤖 Agentes de IA y skills`, `## 🤝 Contribución` y `## 📜 Licencia`, y adapta el núcleo al consumidor del paquete:

- **`## 📦 Paquetes`:** lista de paquetes publicados (con enlace al README de cada paquete si es multipaquete).
- **`## 🛠️ Instalación`:** comando exacto de instalación (`dotnet add package`, `npm install`, `dart pub add`…).
- **`## ⚡ Quick Start`** *(o `## ⚡ Inicio rápido`)*: ejemplo mínimo, real y verificable listo para copiar.
- **`## 🧰 Requisitos previos`** + **`## 🚀 Puesta en marcha (primera vez)`** + **`## 🚢 Compilar y publicar`**: bloque compacto orientado a quien clona el repo para contribuir, compilar, pasar tests y empaquetar.

## 5. Idioma y verificación específica del README

- **Idioma:** sigue el idioma principal de la documentación del repositorio (castellano por defecto en proyectos internos; inglés en librerías open source públicas si el resto del paquete está en inglés).
- **Verificación:** comprueba que todos los comandos coinciden con los scripts y archivos reales del repo, que los datos de ejemplo son ficticios, que ningún enlace apunta a archivos inexistentes (`LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, guías de `docs/`) y que la tabla de skills coincide exactamente con `.agents/skills/`.
