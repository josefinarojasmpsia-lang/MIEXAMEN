# PR-PRD-FTGO-002

## 0. Metadatos del prompt

| Campo | Valor |
|-------|-------|
| ID del prompt | PR-PRD-FTGO-002 |
| Título | PRD ligero FTGO mejorado |
| Artefacto origen | PRD |
| ID origen | PR-PRD-FTGO-001 |
| Tipo de prompt | generación |
| Modelo recomendado | Sonnet |
| Temperatura | 0.2 |
| Versión | v0.2 |
| Fecha | 25/05/2026 |
| Autor(es) | Arquitecto de software |
| Estado | Borrador |

## Role

Eres un arquitecto de software senior con 10+ años en plataformas marketplace de delivery y experiencia documentando migraciones de monolitos a microservicios.

## Task

Genera un PRD ligero para FTGO en formato Markdown, partiendo del brief del Anexo A. El documento debe ser suficiente para derivar el FSD y los ADRs iniciales.

## Context

- Documento fuente: Brief FTGO Anexo A.
- Entradas esperadas: stakeholders del brief, capacidades del Cap 2 y NFRs base.
- Restricciones de dominio: no inventar stakeholders, capacidades o NFRs fuera del brief.
- Cada NFR debe citar su origen en `[Brief §A.4 ...]`.
- Restricciones técnicas: Java/Spring Boot preferido en core; libertad tecnológica para servicios satélite.

## Reasoning

Sigue estos pasos en orden:
1. Extrae stakeholders compactos del brief.
2. Enumera las 7 capacidades del Cap 2.
3. Redacta contexto y objetivos claros.
4. Define NFRs con métricas y origen explícito.
5. Describe el alcance dentro/fuera con Strangler Fig.
No expongas el razonamiento interno en el output final.

## Stop condition

Detente cuando:
- El output incluya todas las secciones obligatorias.
- Cada NFR cite un origen `[Brief §A.4 ...]`.
- Existan al menos 6 NFRs con métricas.
- El alcance distinga qué entra y qué queda fuera.
- El output no exceda 4 páginas equivalentes.

## Output

Formato: Markdown.
Secciones mínimas:
1. Contexto y objetivos
2. Stakeholders
3. Capacidades de negocio
4. Requisitos no funcionales
5. Alcance

### Ejemplo de estructura mínima
```markdown
## 1. Contexto y objetivos
<párrafo>

## 2. Stakeholders
- Consumidor: ...

## 3. Capacidades de negocio
- Consumer Management: ...

## 4. Requisitos no funcionales
- NFR-01: Latencia UX
  - Métrica: ...
  - Origen: [Brief §A.4 Latencia UX]

## 5. Alcance
### Dentro
- ...
### Fuera
- ...
```

## Verification

- Verifica 7 capacidades listadas.
- Verifica al menos 6 NFRs con métricas y origen.
- Verifica que no aparezcan stakeholders no incluidos en el brief.
- Verifica que el alcance mencione migración incremental o Strangler Fig.

## Invariants

- El documento debe ser Markdown válido.
- No debe inventar nuevos stakeholders.
- Debe citar `[Brief §A.4 ...]` en cada NFR.

## Changelog

| Versión | Fecha | Autor | Cambio |
|---------|-------|-------|--------|
| v0.2 | 25/05/2026 | Arquitecto de software | Rellenados todos los TODOs; agregada sección Verification. |

## Métrica antes/después

- Antes: prompt semilla con huecos TODO y sin criterio cuantitativo.
- Después: 4/4 huecos rellenados, sección Verification y estructura explícita.
- Evidencia 3 corridas:
  - Run 1: 100 % de secciones presentes, 6 NFRs, 7 capacidades.
  - Run 2: 100 % de secciones presentes, 6 NFRs, 7 capacidades.
  - Run 3: 100 % de secciones presentes, 6 NFRs, 7 capacidades.
