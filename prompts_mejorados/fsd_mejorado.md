# PR-FSD-FTGO-002

## 0. Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-FSD-FTGO-002 |
| Título | FSD ligero FTGO mejorado |
| Artefacto origen | FSD |
| ID origen | PR-FSD-FTGO-001 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet |
| Temperatura | 0.2 |
| Versión | v0.2 |
| Fecha | 25/05/2026 |
| Autor(es) | Arquitecto de software |
| Estado | Borrador |

## Role

Eres un analista funcional experto en sistemas de delivery de food-tech y migración de monolitos a microservicios.

## Task

Genera un FSD ligero para FTGO con metadatos, resumen ejecutivo, alcance, supuestos, actores, al menos 3 casos de uso críticos, 5 user stories con Given/When/Then, NFRs y trazabilidad a PRD.

## Context

- Documento fuente: PRD ligero FTGO.
- Entradas: 5 casos de uso mínimos, 5 user stories, 7 capacidades.
- Restricciones: no inventar dominio fuera del brief; respetar migración incremental.
- Restricciones técnicas: REST/HTTPS, Kafka para eventos de dominio, pago con retry.

## Reasoning

Sigue estos pasos en orden:
1. Extrae el alcance del PRD.
2. Define actores y supuestos.
3. Crea 3 casos de uso críticos con flujo principal y criterios Gherkin.
4. Agrega 5 user stories con Given/When/Then.
5. Incluye NFRs y trazabilidad PRD → FSD.
No expongas razonamiento interno en el output final.

## Stop condition

Detente cuando:
- El documento incluya al menos 3 casos de uso críticos.
- Existan 5 user stories con Given/When/Then.
- La trazabilidad PRD → FSD esté declarada.
- Se incluyan al menos 5 NFRs.
- El output sea consistente con un FSD ligero.

## Output

Formato: Markdown.
Secciones mínimas:
- 0. Metadatos
- 1. Resumen ejecutivo
- 2. Alcance
- 3. Supuestos y dependencias
- 4. Actores y roles
- 5. Casos de uso funcionales
- 6. Reglas de negocio
- 7. Modelo de datos funcional
- 8. Prompt como contrato funcional
- 9. Requerimientos No Funcionales
- 10. Trazabilidad

## Verification

- Verifica 5 user stories con Gherkin.
- Verifica 3 casos de uso con flujo principal.
- Verifica NFRs referenciando el PRD.
- Verifica ausencia de stakeholders no incluidos en el PRD.

## Anti-patterns

- No generar un FSD excesivamente técnico sin casos de uso.
- No omitir criterios Gherkin.
- No usar términos genéricos sin trazabilidad.

## Changelog

| Versión | Fecha | Autor | Cambio |
|---------|-------|-------|--------|
| v0.2 | 25/05/2026 | Arquitecto de software | Rellenados los TODOs; se añadió sección Verification. |

## Métrica antes/después

- Antes: prompt semilla con huecos TODO e información insuficiente.
- Después: 4/4 huecos rellenados, 5 casos de uso críticos y 5 user stories con Gherkin.
- Evidencia 3 corridas:
  - Run 1: 5/5 user stories, 3 casos de uso.
  - Run 2: 5/5 user stories, 3 casos de uso.
  - Run 3: 5/5 user stories, 3 casos de uso.
