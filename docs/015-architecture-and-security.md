# 015 — Arquitectura y Seguridad

> **Estado:** Plantilla sin inicializar. Rellenar durante el autoinicio (`.agents/skills/project-bootstrap/SKILL.md`).

## 1. Stack técnico y restricciones
- **Lenguaje / Runtime:** _[Por definir]_
- **Interfaz / Entrada (UI, API, CLI, hardware):** _[Por definir]_
- **Persistencia / Servicios externos:** _[Por definir]_
- **Restricciones de infraestructura, coste o entorno:** _[Por definir]_

## 2. Arquitectura por capas (inversión de dependencias)
Concretar en el autoinicio las rutas físicas idiomáticas del stack elegido:
- **Dominio (`{{DOMAIN_PATH}}`):** Entidades, tipos y reglas puras sin dependencias externas.
- **Aplicación (`{{APPLICATION_PATH}}`):** Casos de uso y puertos (interfaces). Depende únicamente del Dominio.
- **Infraestructura (`{{INFRASTRUCTURE_PATH}}`):** Adaptadores concretos (BD, HTTP, almacenamiento, mensajería, drivers). Implementa los puertos de Aplicación.
- **Interfaz / Entrada (`{{ENTRY_PATH}}`):** Consume casos de uso; nunca importa adaptadores directamente ni duplica reglas de negocio.

## 3. Modelo de datos y permisos
- _[Documentar entidades/esquemas principales, relaciones y reglas de autorización]._

## 4. Invariantes de seguridad
1. Cero secretos en código fuente ni en Git.
2. Validación y saneamiento en todas las fronteras de entrada/salida.
3. Reglas críticas de autorización o integridad cubiertas por tests automatizados.
4. Cambios de esquema de datos siempre no destructivos salvo aprobación explícita.
