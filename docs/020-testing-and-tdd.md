# 020 — Estrategia de Pruebas y TDD

> **Estado:** Plantilla sin inicializar. Ajustar a las herramientas y convenciones de test del stack elegido durante el autoinicio.

## 1. Ciclo TDD obligatorio
1. **ROJO:** escribir el test (Dado / Cuando / Entonces) que describe el requisito o reproduce el bug y comprobar que falla.
2. **VERDE:** implementar el código mínimo para que el test pase.
3. **REFACTOR:** limpiar manteniendo toda la suite y el comando `{{CHECK_COMMAND}}` en verde.

## 2. Matriz de pruebas
| Alcance | Ubicación / Proyecto | Qué valida |
| --- | --- | --- |
| Dominio puro | _[Por definir según stack]_ | Reglas de negocio, cálculos, invariantes y máquinas de estado sin IO real. |
| Casos de uso | _[Por definir según stack]_ | Orquestación de aplicación con puertos en memoria / dobles de prueba. |
| Interfaz / Contrato | _[Por definir según stack]_ | Comportamiento visible en UI, endpoints API o comandos CLI. |
| Invariantes y seguridad | _[Por definir según stack]_ | Permisos, integridad de datos y flujos críticos de extremo a extremo. |

## 3. Protocolo anti-regresión
- Todo bug reportado se convierte primero en un test que falle antes de aplicar el arreglo.
- Prohibido saltar (`skip`), comentar o debilitar aserciones existentes para hacer pasar CI.
