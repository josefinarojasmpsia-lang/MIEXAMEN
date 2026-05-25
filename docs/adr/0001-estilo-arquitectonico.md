# ADR 0001: Estilo arquitectónico para FTGO

## Estado
Propuesto

## Contexto
FTGO migra de un monolito Java/WAR a una plataforma distribuida. La arquitectura debe soportar picos 5x, escalabilidad independiente y migración incremental mediante Strangler Fig.

## Decisión
Adoptar una arquitectura de **microservicios orientada a capacidades de negocio** con:
- servicios independientes por bounded context,
- API REST para comandos y queries síncronos,
- eventos de dominio para integración eventual,
- Kafka como broker de eventos,
- una capa de gateway/API Gateway centralizada.

## Opciones consideradas
- **Monolito modularizado**: menor complejidad inicial, pero perpetúa el lock-in y el escalado acoplado.
- **Microservicios por equipo funcional**: desacoplamiento, escalado independiente y mejor resiliencia.
- **Arquitectura híbrida**: viable como estado intermedio, pero no garantiza límites claros.

## Trade-offs
- Positivo: despliegue independiente, aislamiento de fallos y mejor capacidad de escalar por servicio.
- Negativo: más complejidad operativa y necesidad de observabilidad distribuida.
- Compromiso: mantener el monolito existente como fase de transición, evitando un corte total inmediato.

## Consecuencias
### Positivas
- Mejora el aislamiento de fallos y la escalabilidad.
- Facilita la implementación incremental y la migración de equipos.
- Permite introducir nuevas tecnologías en servicios satélite.
- Reduce el riesgo de cambios globales al tener límites claros.

### Negativas
- Requiere inversión en plataforma, monitoreo y tracing.
- Aumenta la complejidad de la coordinación entre servicios.
- Implica mayor esfuerzo inicial de contratos y pruebas de integración.
