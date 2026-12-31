# Referencia de Stacks y Guías para Agentes (pstack, gstack, mstack, Karpathy)

Este documento resume los marcos de *skills* y reglas de trabajo discutidos para orientar el comportamiento de agentes de programación (Claude Code, Cursor, agentes locales).

## Resumen comparativo

| Stack / Guía | Autor / Origen | Enfoque principal | Verificación / Disciplina |
| :--- | :--- | :--- | :--- |
| **pstack** (`poteto-mode`) | Lauren Tan (`poteto`) | Enrutamiento con *playbooks* y subagentes; prevención de código basura (*anti-slop*) | Evidencia verificable, reproducir antes de arreglar, trabajo paralelo limpio |
| **gstack** | Garry Tan | Roles de producto/ingeniería, QA real en navegador y flujos de despliegue | Pruebas/QA en navegador, guardias contra comandos destructivos |
| **mstack** | Manju Nani | Cobertura amplia (código, diseño, datos, ops) con enfoque determinista | Scripts en Python con veredicto comprobado (`pass`, `fail`, `not verified`, `blocked`) |
| **Karpathy Skills** (`karpathy-guidelines`) | Inspirado en Andrej Karpathy | Reglas minimalistas contra sobreingeniería | Preguntar ante ambigüedad, cambios quirúrgicos, criterios de éxito claros |

## Reglas operativas recomendadas para el agente

1. **Pensar antes de actuar:** Declarar supuestos y resolver ambigüedades antes de editar archivos.
2. **Alcance estricto:** Aplicar cambios mínimos y quirúrgicos; no refactorizar ni borrar código ajeno sin que se pida.
3. **Reproducir y verificar:** En *bugs*, reproducir el fallo antes de corregirlo; no dar una tarea por cerrada sin evidencia real de pruebas/ejecución.
4. **Elegir el lente según la tarea:**
   - Producto, UX, QA visual o release → enfoque tipo **gstack**.
   - Arquitectura, *debugging* profundo, PRs o subagentes → enfoque tipo **pstack**.
   - Validación automatizada con salidas explícitas → enfoque tipo **mstack**.
   - Tareas rápidas o repositorios sensibles → enfoque tipo **Karpathy Skills**.

## Nota sobre `astack`
No corresponde a un *stack* de *skills* de IA consolidado en este ecosistema. Si aparece en notas o *prompts*, revisar si se quiso referir a **tstack**, **estack** o **MemStack**.