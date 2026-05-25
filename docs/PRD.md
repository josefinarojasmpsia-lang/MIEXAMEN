# PRD ligero FTGO

## 0. Metadatos

| Campo | Valor |
|-------|-------|
| Producto | FTGO |
| Grupo | Gx |
| Versión | v0.1 |
| Fecha | 25/05/2026 |
| Product Manager / Autor | Arquitecto de software |
| Revisores | Docente + Tech Lead + QA |
| Estado | Borrador |
| BRD de referencia | Brief FTGO Anexo A |
| MRD de referencia | No aplica |
| Insumos M2 (UI/UX) | `docs/m2/*` |
| Fase Spec Kit cubierta | Specify ✅ / Plan ⬜ / Tasks ⬜ / Implement ⬜ |
| Prompts utilizados | `PR-PRD-FTGO-001` |

## 1. Contexto y objetivos

FTGO es una plataforma de delivery de comida que debe migrar de un monolito Java/WAR a una arquitectura basada en microservicios. El objetivo del PRD es definir un producto mínimo viable de la nueva plataforma de pedidos que permita a consumidores, restaurantes y couriers operar en un flujo confiable, escalable y tolerante a fallos, respetando la migración incremental del monolito.

El producto inicial debe dar soporte a la toma de pedidos online, la gestión de tickets de restaurantes, la asignación de couriers y la notificación de estado, con criterios claros de latencia, disponibilidad, resiliencia y trazabilidad.

## 2. Stakeholders

- **Consumidor**: necesita realizar pedidos desde la app móvil/web, recibir confirmación rápida y seguimiento en tiempo real.
- **Restaurante**: necesita recibir tickets de pedido, aceptar o rechazar órdenes y gestionar la carga de cocina sin saturarse.
- **Courier**: necesita recibir asignaciones cercanas, aceptarlas o rechazarlas, y contar con rutas optimizadas y pago confiable.
- **Empleado FTGO (back office)**: necesita visibilidad operativa, reportes de incidentes y herramientas de soporte.
- **Equipo de arquitectura (tú)**: necesita una definición clara de la arquitectura objetivo para migrar incrementalmente el monolito.
- **Sistemas externos**: Stripe, Google Maps, SendGrid/Twilio, que deben integrarse con SLAs predecibles.

## 3. Capacidades de negocio

- **Consumer Management**: gestionar registro, perfiles, direcciones y preferencias de los consumidores.
- **Restaurant Management**: administrar restaurantes registrados, menús, horarios y disponibilidad.
- **Order Taking**: capturar pedidos, validar ítems, calcular totales y confirmar órdenes.
- **Order Fulfillment / Kitchen Tickets**: entregar tickets al restaurante y gestionar el estado de preparación.
- **Delivery**: asignar couriers, gestionar rutas y ofrecer tracking en tiempo real.
- **Billing & Accounting**: procesar cobros, comisiones y payouts a restaurantes y couriers.
- **Notifications**: enviar emails, SMS y push con confirmaciones, alertas y recibos.

## 4. Requisitos no funcionales

- **NFR-01: Latencia UX**
  - Métrica: tiempo de respuesta p95 de acciones del consumidor.
  - Umbral: < 200 ms.
  - Origen: [Brief §A.4 Latencia UX].
  - Justificación: asegura una experiencia fluida en horario pico.

- **NFR-02: Disponibilidad**
  - Métrica: uptime mensual del flujo crítico de toma de pedidos.
  - Umbral: ≥ 99.9 %.
  - Origen: [Brief §A.4 Disponibilidad].
  - Justificación: protege la confianza del usuario y reduce abandono.

- **NFR-03: Tolerancia a fallos externos**
  - Métrica: porcentaje de pedidos aceptados cuando Stripe está caída.
  - Umbral: ≥ 95 % con retry y degradación controlada.
  - Origen: [Brief §A.4 Tolerancia de fallos externos].
  - Justificación: el sistema debe seguir operando cuando la pasarela de pago falla.

- **NFR-04: Escalabilidad horizontal**
  - Métrica: capacidad de escalar servicios de forma independiente.
  - Umbral: autoscaling por servicio en CPU/latencia.
  - Origen: [Brief §A.4 Escalabilidad horizontal].
  - Justificación: soportar picos de 5x sin degradar el servicio principal.

- **NFR-05: Consistencia de datos**
  - Métrica: porcentaje de pedidos con coherencia transaccional dentro del aggregate.
  - Umbral: ≥ 99 %.
  - Origen: [Brief §A.4 Consistencia de datos].
  - Justificación: mantener integridad del pedido en un entorno eventual consistency.

- **NFR-06: Trazabilidad**
  - Métrica: 100 % de transacciones con correlation ID.
  - Umbral: 100 %.
  - Origen: [Brief §A.4 Trazabilidad].
  - Justificación: facilita debugging, auditoría y seguimiento end-to-end.

- **NFR-07: Cumplimiento**
  - Métrica: validación de PCI-DSS delegado y cumplimiento GDPR/local.
  - Umbral: obligatorio.
  - Origen: [Brief §A.4 Cumplimiento].
  - Justificación: protege datos sensibles de pagos y consumidores.

## 5. Alcance

### Dentro del alcance
- Registro y gestión de perfil del consumidor.
- Exploración de restaurantes y menús.
- Carrito, checkout y creación de pedidos.
- Envío de tickets al restaurante y aceptación/rechazo.
- Asignación y aceptación de courier.
- Tracking de estado de entrega.
- Procesamiento de pagos con retry y degradación.
- Notificaciones de estado por email/SMS/push.

### Fuera del alcance
- Gestión avanzada de inventario o múltiples restaurantes por pedido.
- Recomendaciones personalizadas o IA de sugerencias.
- Reemplazo completo del monolito en una sola fase.
- Soporte para múltiples monedas o facturación internacional.
- Funciones de loyalty y suscripción.

### Justificación
La primera versión debe ser un PRD ligero para guiar la arquitectura objetivo y la migración incremental con Strangler Fig. Se prioriza la funcionalidad core de pedido, aceptación y entrega sin agotar detalles secundarios.
