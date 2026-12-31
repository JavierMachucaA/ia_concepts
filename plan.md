# Plan: ai_concepts

**Actualizado:** 2026-12-31

## Estado

| Fase | Estado |
|---|---|
| Research: harnesses locales, mecanismos, stacks | ✅ |
| `1-basic concepts`: puntos 1–6 | ✅ |
| `1-basic concepts`: puntos 7–10 en archivo propio | ✅ Escrito y enlazado desde el README |
| `2-harness` (teoría + práctica + 5 perfiles) | ✅ Escrito; perfiles sin probar en un proyecto real |
| `2-harness/2.2-practice`: auditoría de uso y capa de privacidad | ✅ Escrito; configuración aplicada en OpenCode y Claude Code |
| `2-harness/2.2-practice`: secretos, método de trabajo y registro de bugs | ✅ Escrito; sin aplicar en un proyecto real |
| `3-mechanisms` (teoría + práctica) | ✅ Escrito |
| `4-stacks` (teoría + práctica) | ✅ Escrito; ningún stack instalado |
| `5-software-factory` (teoría + práctica) | ✅ Escrito; fábrica mínima sin construir |
| `6-best-practices` (evidencia, glosario, prácticas, radar) | ✅ Escrito |
| `7-integrations-defense` (integraciones, monitoreo, amenazas de IA, plan de defensa) | ✅ Escrito; configuración sin probar |

## Decisiones

- Contenido en inglés, estilo emoji + color HTML + Mermaid.
- Harness: enfoque agnóstico y local; la nube queda fuera.
- Los módulos 2 a 7 separan `N.1-theory/` y `N.2-practice/`: subcarpetas numeradas en secuencia, la teoría siempre primero.
- Las valoraciones de las tablas son criterio editorial, no benchmarks.
- `anex-stacks.md` se conserva sin cambios como nota original.

## Datos que caducan

Estrellas, versiones, precios, comandos de instalación y políticas de datos de los proveedores
(`1-basic concepts/10-data-privacy-definition.md`): revisar cada 3 meses.

## Próximo paso

1. Aplicar la capa de privacidad, un harness a la vez, y probarla con datos falsos (`2-harness/2.2-practice/5-data-privacy-layer.md`).
   OpenCode ✅ aplicado (lectura de `.env` probada); Claude Code ✅ aplicado; faltan Pi y Codex.
2. Registrar 2 semanas de tareas por harness para medir utilidad (`2-harness/2.2-practice/4-usage-audit.md`).
3. Probar el ejemplo open source de secretos (SOPS + age) con valores falsos y luego migrar un proyecto de desarrollo (`2-harness/2.2-practice/6-secrets-management.md`).
4. Crear `docs/bugs/` en un proyecto con sus 3 últimos bugs (`2-harness/2.2-practice/8-bug-registry.md`).
5. Construir la fábrica mínima, un paso por semana, empezando por el comando `check` (`5-software-factory/5.2-practice/1-minimal-factory.md`).
6. Probar el colector local con Claude Code y datos falsos (`7-integrations-defense/7.2-practice/1-connect-monitoring.md`).
7. Hacer el inventario de un producto, paso 1 del plan de defensa (`7-integrations-defense/7.2-practice/2-defense-plan.md`).
8. Elegir un proyecto y comparar **Minimal** con otro perfil (`2-harness/2.2-practice/1-config-profiles.md`).
