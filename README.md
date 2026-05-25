# FTGO - Examen práctico módulo 4

## Estructura del repositorio

- `docs/PRD.md` – PRD ligero de FTGO.
- `docs/FSD.md` – FSD ligero de FTGO.
- `docs/adr/0001-estilo-arquitectonico.md` – ADR de estilo arquitectónico.
- `docs/adr/0002-ipc-descomposicion.md` – ADR de IPC y descomposición.
- `docs/diagrams/c4_context.mmd` – Diagrama C4 nivel 1 (Context).
- `docs/diagrams/c4_container.mmd` – Diagrama C4 nivel 2 (Container).
- `prompts_mejorados/prd_mejorado.md` – Prompt mejorado para PRD.
- `prompts_mejorados/fsd_mejorado.md` – Prompt mejorado para FSD.

## Comandos de generación

Estos comandos documentan cómo invocar los prompts mejorados desde el repositorio local.

```bash
python scripts/run_prompt.py prompts_mejorados/prd_mejorado.md --output docs/PRD.md
python scripts/run_prompt.py prompts_mejorados/fsd_mejorado.md --output docs/FSD.md
```

## Métricas declaradas

- PRD: 7 capacidades + 7 NFRs con métricas + 5 secciones obligatorias.
- FSD: 5 user stories con Given/When/Then + 5 casos de uso críticos.
- Prompts mejorados: cumplidos los 5 requisitos D4 y evidencias de 3 corridas.

## Self-check

- [x] PRD en `docs/PRD.md`
- [x] FSD en `docs/FSD.md`
- [x] 2 ADRs en `docs/adr/`
- [x] 2 diagramas C4 en `docs/diagrams/`
- [x] 2 prompts mejorados en `prompts_mejorados/`
- [x] Comandos reproducibles documentados
