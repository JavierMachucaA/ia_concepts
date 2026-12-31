# Plan: ai_concepts

**Actualizado:** 2026-12-31

## Estado

| Fase | Estado |
|---|---|
| Research: harnesses locales, mecanismos, stacks | ✅ |
| `1-basic concepts`: puntos 1–6 | ✅ |
| `1-basic concepts`: puntos 7–10 en archivo propio | ✅ Escrito y enlazado desde el README |
| `2-harness` (teoría + práctica + 5 perfiles) | ✅ Escrito; perfiles sin probar en un proyecto real |
| `2-harness/practice`: auditoría de uso y capa de privacidad | ✅ Escrito; configuración aplicada solo en OpenCode |
| `2-harness/practice`: secretos, método de trabajo y registro de bugs | ✅ Escrito; sin aplicar en un proyecto real |
| `3-mechanisms` (teoría + práctica) | ✅ Escrito |
| `4-stacks` (teoría + práctica) | ✅ Escrito; ningún stack instalado |

## Decisiones

- Contenido en inglés, estilo emoji + color HTML + Mermaid.
- Harness: enfoque agnóstico y local; la nube queda fuera.
- Cada módulo separa `theory/` y `practice/`.
- Las valoraciones de las tablas son criterio editorial, no benchmarks.
- `anex-stacks.md` se conserva sin cambios como nota original.

## Datos que caducan

Estrellas, versiones, precios, comandos de instalación y políticas de datos de los proveedores
(`1-basic concepts/10-data-privacy-definition.md`): revisar cada 3 meses.

## Próximo paso

1. Aplicar la capa de privacidad, un harness a la vez, y probarla con datos falsos (`2-harness/practice/5-data-privacy-layer.md`).
   OpenCode ✅ aplicado (lectura de `.env` probada); faltan Claude Code, Pi y Codex.
2. Registrar 2 semanas de tareas por harness para medir utilidad (`2-harness/practice/4-usage-audit.md`).
3. Elegir la bóveda de secretos y migrar un proyecto de desarrollo (`2-harness/practice/6-secrets-management.md`).
4. Crear `docs/bugs/` en un proyecto con sus 3 últimos bugs (`2-harness/practice/8-bug-registry.md`).
5. Elegir un proyecto y comparar **Minimal** con otro perfil (`2-harness/practice/1-config-profiles.md`).
