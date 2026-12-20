# 025 — Guía de Instalación Local

> **Estado:** Plantilla sin inicializar. Completar durante el autoinicio según el stack elegido.

## 1. Prerrequisitos
- Runtime y herramientas de build: _[Por definir]_
- Servicios locales adicionales (BD, contenedores, emuladores): _[Por definir o ninguno]_

## 2. Configuración local y secretos
- _[Documentar el mecanismo idiomático del stack: p. ej. `.env.example` → `.env.local`, `appsettings.Development.json` / User Secrets en .NET, `config.example.toml`, etc. Nunca subir secretos a Git.]_

## 3. Comandos principales
```bash
# Instalar dependencias / restaurar paquetes
{{INSTALL_COMMAND}}

# Ejecutar en local
{{DEV_COMMAND}}

# Verificación integral (compilación/tipos, lint, formato y tests)
{{CHECK_COMMAND}}
```
