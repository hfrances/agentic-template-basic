# Ejemplos de mensajes de commit

Ejemplos portables que siguen las reglas de [SKILL.md](../SKILL.md).

## Funcionalidad con ticket de Jira

```text
feat: [PROJ-123] expone el detalle de salud de los servicios

    Devuelve el estado de disponibilidad actual de los servicios configurados en el endpoint de detalle del proyecto.

    API:
    - Incluye las entradas de estado de servicio en la respuesta de detalle del proyecto.
    - Mantiene los campos existentes y la compatibilidad de la ruta.

    Documentación:
    - Documenta los nuevos campos de estado y añade un ejemplo de respuesta a la referencia de la API.

    Pruebas y verificación:
    - Cubre los estados de servicio habilitado, deshabilitado y no disponible.
    - Verifica la serialización de la respuesta de detalle del proyecto.
```

## Refactorización sin ticket

```text
refactor: simplifica el mapeo de configuración por tenant

    Agrupa los valores por defecto compartidos y las sobreescrituras por tenant sin cambiar el comportamiento en ejecución.

    Configuración:
    - Mueve los ajustes de acceso compartidos bajo las opciones por defecto del tenant.
    - Mantiene los permisos de recursos acotados a cada entrada de tenant.

    Validación:
    - Reporta identificadores inválidos y nombres en blanco durante la validación de arranque.

    Pruebas y verificación:
    - Verifica el enlace de configuración por defecto y específica de cada tenant.
    - Ejecuta la suite de pruebas unitarias.
```

## Cambio solo de documentación

```text
docs: documenta la autenticación local en contenedor

    Explica cómo se autentican los desarrolladores e inician el servicio en un contenedor local.

    Guía de configuración:
    - Añade los comandos de inicio de sesión requeridos y los mensajes esperados.

    Resolución de problemas:
    - Describe cómo detectar y recuperar una sesión expirada de la CLI.
```
