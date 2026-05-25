# FSD ligero FTGO

## 0. Metadatos

| Campo | Valor |
|-------|-------|
| Producto | FTGO |
| Grupo | Gx |
| Versión del documento | v0.1 |
| Fecha | 25/05/2026 |
| Autores | Arquitecto de software |
| Revisores | Docente + grupo par |
| Estado | Borrador |
| **Modo elegido** | **LFSD ⚡** |
| Trazabilidad a PRD | `docs/PRD.md` |
| Insumos M2 (UI/UX) | `docs/m2/*` |
| Fase Spec Kit cubierta | Specify ✅ / Plan ⬜ / Tasks ⬜ / Implement ⬜ |
| Prompts utilizados | `PR-FSD-FTGO-001` |

## 1. Resumen ejecutivo

Este FSD ligero describe los casos de uso y las reglas funcionales para el MVP de FTGO. La especificación está enfocada en los flujos críticos de captura de pedidos, aceptación de tickets de restaurante, asignación de couriers, procesamiento de pago con retry y tracking de entrega.

## 2. Alcance

### 2.1 Dentro del alcance
- Flujo de pedido del consumidor.
- Aceptación/rechazo de tickets por restaurante.
- Asignación de courier y aceptación de entrega.
- Tracking de estado de pedido.
- Pago con retry y degradación.
- Notificaciones básicas de estado.

### 2.2 Fuera del alcance
- Optimización avanzada de despacho multi-courier.
- Reglas complejas de inventario y menus dinámicos.
- Recomendaciones personalizadas.
- Facturación multi-moneda.
- Reemplazo total del monolito en una sola fase.

### 2.3 Supuestos y dependencias
- El monolito legacy sigue operativo durante la migración.
- Stripe es la pasarela de pago principal.
- Google Maps provee rutas y tiempos estimados.
- SendGrid/Twilio manejan envíos de notificaciones.
- Los restaurantes disponen de dashboard o API ligera.

### 2.4 Plan técnico

| Bloque | Contenido |
|--------|-----------|
| **Stack tecnológico** | Java/Spring Boot para backend; React/React Native para front-end; Kafka para eventos; PostgreSQL para persistencia. |
| **Arquitectura prevista** | Microservicios por capacidad de negocio con eventos de dominio y APIs REST. |
| **Project structure** | `backend/services/*`, `frontend/app/*`, `infra/*`, `docs/*`. |
| **Decisiones técnicas anticipadas** | Event-driven para sincronización entre servicios, REST para operaciones críticas, tracing distribuido, retry en pagos. |
| **Restricciones técnicas** | No compartir base de datos entre servicios; PCI-DSS delegado; GDPR/local obligatorio. |

## 3. Actores y roles del sistema

| Actor | Tipo | Responsabilidad principal | Permisos clave |
|-------|------|--------------------------|----------------|
| Consumidor | humano | Crear pedidos y seguir estado | crear pedido, ver tracking |
| Restaurante | humano | Aceptar/rechazar tickets | aceptar/rechazar ticket |
| Courier | humano | Recibir y aceptar asignaciones | aceptar/rechazar entrega |
| FTGO back office | humano | Monitorear operaciones | ver estado global |
| Stripe | sistema | Procesar pagos | cargos/authorizations |
| Google Maps | sistema | Calcular rutas | direcciones y ETA |
| SendGrid/Twilio | sistema | Enviar notificaciones | email/SMS/push |

## 4. Casos de uso funcionales

### 4.1 FSD-UC-001 – Crear pedido de consumidor
- **Trazabilidad**: `PRD-REQ-001`
- **Actor principal**: Consumidor
- **Precondiciones**:
  1. Consumidor autenticado.
  2. Restaurante disponible.
- **Disparador**: Consumidor confirma el carrito.
- **Flujo principal**:
  1. Consumidor selecciona restaurante y productos.
  2. El sistema valida disponibilidad y calcula total.
  3. Consumidor ingresa dirección y método de pago.
  4. El sistema crea el pedido y envía ticket al restaurante.
- **Postcondiciones**:
  1. Pedido creado en estado `PENDING_RESTAURANT`.
  2. Correlation ID asignado.
- **Criterios de aceptación**:
```gherkin
Escenario: Consumidor crea pedido válido
  Dado un consumidor autenticado con carrito completo
  Cuando confirma el pedido con dirección y pago
  Entonces el sistema crea un pedido en estado PENDING_RESTAURANT
   Y retorna un pedidoId en < 200 ms p95
```

### 4.2 FSD-UC-002 – Restaurante acepta ticket
- **Trazabilidad**: `PRD-REQ-002`
- **Actor principal**: Restaurante
- **Precondiciones**:
  1. Ticket pendiente recibido.
  2. Restaurante activo.
- **Disparador**: Restaurante acepta el ticket.
- **Flujo principal**:
  1. Restaurante recibe ticket nuevo.
  2. Revisa detalle y tiempo estimado.
  3. Acepta o rechaza con motivo.
  4. El sistema actualiza estado y notifica al consumidor.
- **Postcondiciones**:
  1. Pedido pasa a `ACCEPTED` o `REJECTED`.
  2. Consumidor recibe actualización.
- **Criterios de aceptación**:
```gherkin
Escenario: Restaurante acepta ticket
  Dado un ticket pendiente para un restaurante activo
  Cuando el restaurante lo acepta
  Entonces el pedido pasa a estado ACCEPTED
   Y el consumidor recibe confirmación en < 5 s
```

### 4.3 FSD-UC-003 – Asignación de courier
- **Trazabilidad**: `PRD-REQ-003`
- **Actor principal**: Courier
- **Precondiciones**:
  1. Pedido aceptado por restaurante.
  2. Courier disponible cerca.
- **Disparador**: Sistema busca courier.
- **Flujo principal**:
  1. Sistema filtra couriers cercanos.
  2. Envía oferta de asignación.
  3. Courier acepta o rechaza.
  4. Si acepta, se genera ruta optimizada.
- **Postcondiciones**:
  1. Courier asignado.
  2. Pedido pasa a `DELIVERING`.
- **Criterios de aceptación**:
```gherkin
Escenario: Courier recibe asignación cercana
  Dado un courier disponible cerca del restaurante
  Cuando el sistema envía la oferta de entrega
  Entonces el courier ve la ruta optimizada
   Y puede aceptar en < 30 s
```

### 4.4 FSD-UC-004 – Tracking de pedido
- **Trazabilidad**: `PRD-REQ-004`
- **Actor principal**: Consumidor
- **Precondiciones**:
  1. Pedido en estado `DELIVERING`.
- **Disparador**: Consumidor consulta el estado.
- **Flujo principal**:
  1. Consumidor abre la vista de pedido.
  2. El sistema muestra estado y ETA.
  3. La información se actualiza periódicamente.
- **Criterios de aceptación**:
```gherkin
Escenario: Consumidor consulta tracking
  Dado un pedido en estado DELIVERING
  Cuando el consumidor abre la pantalla de tracking
  Entonces el sistema muestra el estado y ETA vigentes
   Y la información se actualiza cada 15 s
```

### 4.5 FSD-UC-005 – Pago con retry
- **Trazabilidad**: `PRD-REQ-005`
- **Actor principal**: Sistema FTGO
- **Precondiciones**:
  1. Pedido creado con método de pago.
- **Disparador**: Confirmación del pedido.
- **Flujo principal**:
  1. El sistema solicita cargo a Stripe.
  2. Si falla, reintenta hasta 3 veces.
  3. Si persiste el error, marca `PAYMENT_RETRY` y notifica al consumidor.
- **Criterios de aceptación**:
```gherkin
Escenario: Pago con retry
  Dado un pago pendiente tras crear el pedido
  Cuando Stripe responde con error transitorio
  Entonces el sistema reintenta hasta 3 veces
   Y si persiste, el pedido queda en PAYMENT_RETRY
```

## 5. Reglas de negocio

| ID | Regla | Tipo | Origen | Casos de uso afectados |
|----|-------|------|--------|------------------------|
| BR-001 | Un pedido no avanza a DELIVERY sin aceptación del restaurante. | validación | PRD | FSD-UC-001, FSD-UC-002 |
| BR-002 | Solo couriers dentro de 5 km reciben propuestas. | política | PRD | FSD-UC-003 |
| BR-003 | El pago reintenta hasta 3 veces en errores transitorios. | proceso | PRD | FSD-UC-005 |
| BR-004 | Todos los eventos de pedido deben incluir correlation ID. | compatibilidad | PRD | FSD-UC-001…FSD-UC-005 |
| BR-005 | Si el restaurante rechaza, el pedido se cancela y se notifica. | negocio | PRD | FSD-UC-002 |

## 6. Modelo de datos funcional

### 6.1 Diagrama ER (Mermaid)

```mermaid
erDiagram
    CONSUMIDOR ||--o{ PEDIDO : crea
    RESTAURANTE ||--o{ PEDIDO : recibe
    PEDIDO ||--o{ PEDIDO_ITEM : contiene
    PEDIDO ||--o{ PAGO : genera
    PEDIDO ||--o{ ASIGNACION : tiene
    COURIER ||--o{ ASIGNACION : recibe
```

### 6.2 Diccionario de datos

| Entidad | Atributo | Tipo | Obligatorio | Validaciones | Origen |
|---------|----------|------|-------------|--------------|--------|
| PEDIDO | `pedidoId` | UUID | sí | UUIDv4 | FSD-UC-001 |
| PEDIDO | `estado` | enum | sí | `PENDING_RESTAURANT`, `ACCEPTED`, `DELIVERING`, `DELIVERED` | FSD-UC-002 |
| PEDIDO_ITEM | `productoId` | UUID | sí | válido | FSD-UC-001 |
| PAGO | `monto` | decimal | sí | > 0 | FSD-UC-005 |
| ASIGNACION | `courierId` | UUID | sí | courier disponible | FSD-UC-003 |

## 7. Prompt como Contrato Funcional

### 7.1 Prompt-contrato para FSD-UC-001

```markdown
# Role
Eres un analista de especificaciones funcionales con experiencia en plataformas de delivery.

# Task
Genera la especificación del caso de uso FSD-UC-001 en formato estructurado para implementación.

# Context
- Entrada: pedido con restaurante, items, dirección, pago.
- Restricciones: no avanzar si restaurante no acepta; correlation ID obligatorio.
- Referencias de dominio: BR-001, BR-004.
- Restricciones técnicas: REST/HTTPS, fallback a retry para pagos.

# Reasoning
Sigue estos pasos en orden:
1. Valida la precondición de restaurante activo.
2. Describe el flujo principal y postcondición.
3. Explica los criterios Gherkin.
No expongas razonamiento interno en el output final.

# Stop condition
Detente cuando la salida incluya:
- Trazabilidad a `PRD-REQ-001`.
- Flujo principal numerado.
- Criterios Gherkin.
- Postcondiciones claras.

# Output
Formato: Markdown estructurado con secciones.
Ejemplo:
- Actor principal: Consumidor
- Flujo principal: ...
- Criterios de aceptación: bloque Gherkin
```
```

## 8. Requerimientos No Funcionales

| ID | Categoría | Requisito | Métrica | Umbral | Cómo se verifica |
|----|-----------|-----------|---------|--------|------------------|
| NFR-001 | Rendimiento | Latencia de `POST /orders` | p95 | < 200 ms | pruebas de carga |
| NFR-002 | Disponibilidad | Flujo de pedido crítico | uptime | ≥ 99.9 % | monitoreo |
| NFR-003 | Observabilidad | Correlation ID en todos los eventos | % | 100 % | logging |
| NFR-004 | Seguridad | Pago con PCI-DSS delegado | obligatorio | cumplimiento | auditoría |
| NFR-005 | Degradación | Pago con retry | tasa de éxito | ≥ 95 % | prueba de resiliencia |

## 9. Trazabilidad MRD → PRD → FSD

| PRD | FSD | NFR |
|-----|-----|-----|
| PRD-REQ-001 | FSD-UC-001 | NFR-001 |
| PRD-REQ-002 | FSD-UC-002 | NFR-002 |
| PRD-REQ-003 | FSD-UC-003 | NFR-004 |
| PRD-REQ-004 | FSD-UC-004 | NFR-003 |
| PRD-REQ-005 | FSD-UC-005 | NFR-005 |
