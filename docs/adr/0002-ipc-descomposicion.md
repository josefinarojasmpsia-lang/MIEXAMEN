# ADR 0002: Decisión de IPC y descomposición de servicios FTGO

## Estado
Propuesto

## Contexto
Los servicios FTGO deben coordinar pedidos, restaurantes, couriers, pagos y notificaciones. Se requiere un mecanismo de comunicación que soporte tolerancia a fallos y migración incremental.

## Decisión
Adoptar un modelo híbrido de interacción:
- **REST/HTTPS** para operaciones síncronas de consulta y comandos puntuales.
- **Eventos de dominio** publicados en Kafka para notificaciones asíncronas y actualización de estado cruzado.
- **IPC principal**: `order-service` publica eventos `ORDER_CREATED`, `ORDER_ACCEPTED`, `COURIER_ASSIGNED`, `PAYMENT_CONFIRMED`.
- **Servicios consumidores**: `restaurant-service`, `delivery-service`, `billing-service`, `notification-service`.

## Opciones consideradas
- **Base de datos compartida**: evita IPC pero crea acoplamiento y rompe límites de servicio.
- **REST-only**: simple, pero limita tolerancia a fallos y la migración incremental.
- **Event-driven**: desacopla servicios y soporta eventual consistency, a costa de mayor complejidad.

## Trade-offs
- Positivo: menor acoplamiento, resiliencia a fallos y mejor migración incremental.
- Negativo: eventual consistency, manejo de duplicados y necesidad de reconciliación.
- Compromiso: usar REST para transacciones críticas y eventos para propagación de estado.

## Consecuencias
### Positivas
- Los servicios pueden desplegarse y escalar independientemente.
- Permite coexistir con el monolito legacy.
- Facilita la adopción de un pipeline de eventos y la trazabilidad.

### Negativas
- Requiere observabilidad distribuida y manejo de at-least-once.
- Añade complejidad en el desarrollo y pruebas.
- Necesita contratos de eventos bien definidos.
