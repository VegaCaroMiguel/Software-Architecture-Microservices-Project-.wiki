# Provesi · Microservices Engineering Wiki

> **Sprint 4 — Architecture & Quality Attributes**  
> Documentación de arquitectura, experimentos controlados, resultados medidos y decisiones de ingeniería.

| Área | Resultado principal | Estado |
| --- | --- | --- |
| **Latencia · ASR #42** | 320 ms promedio, 378 ms máximo y 0.00% de errores con 100 usuarios concurrentes | **CUMPLE** |
| **Seguridad · ASR #45** | AWS WAF bloqueó tráfico excesivo con HTTP 403 sin bloquear a un cliente legítimo | **PARCIALMENTE VERIFICADO** |
| **Mantenibilidad · ASR #27** | Contrato de medición y plan experimental definidos | **VALIDACIÓN PENDIENTE** |

## Resumen ejecutivo

Esta Wiki documenta el diseño y la validación de tres atributos de calidad de la arquitectura de microservicios de Provesi:

1. **Latencia:** la consulta detallada de un producto debe responder en menos de un segundo bajo la carga normal de 100 usuarios concurrentes.
2. **Seguridad y disponibilidad:** una fuente que genere tráfico excesivo debe ser bloqueada temporalmente sin afectar a usuarios legítimos provenientes de otras direcciones IP.
3. **Mantenibilidad:** una nueva regla de validación debe implementarse en un microservicio independiente, sin modificar Productos ni Pedidos y conservando los criterios de calidad del código.

La documentación separa explícitamente:

- Diseño arquitectónico.
- Configuración del experimento.
- Resultados medidos.
- Interpretaciones técnicas.
- Limitaciones y evidencia pendiente.

## Arquitectura evaluada

```mermaid
flowchart TB
    C["Clientes API<br/>JMeter · Postman · Aplicación"] --> CF["Amazon CloudFront"]
    CF --> WAF["AWS WAF<br/>Rate-based Protection"]
    WAF --> ALB["Application Load Balancer<br/>Path Routing"]
    ALB --> P["Microservicio Productos<br/>Spring Boot · ECS Fargate"]
    P --> DB["Amazon RDS PostgreSQL"]
```

> [!NOTE]
> El diagrama representa la ruta directamente evaluada por los experimentos de latencia y seguridad. Los demás microservicios permanecen desacoplados y fuera del camino crítico medido.

## Stack tecnológico

| Capa | Tecnologías |
| --- | --- |
| **Backend** | Spring Boot, Django y Go |
| **APIs** | REST/HTTP y JSON |
| **Contenedores** | Docker y Amazon ECR |
| **Ejecución** | Amazon ECS Fargate |
| **Enrutamiento** | Application Load Balancer |
| **Seguridad perimetral** | Amazon CloudFront y AWS WAF |
| **Persistencia** | PostgreSQL y MongoDB según el microservicio |
| **Observabilidad** | Amazon CloudWatch |
| **Pruebas** | Apache JMeter y Postman |

## Quality Attribute Scorecard

| ASR | Criterio | Evidencia principal | Estado |
| --- | --- | --- | --- |
| **Latencia #42** | Respuesta < 1 s con 100 usuarios concurrentes | 320 ms promedio, 378 ms máximo, 0.00% errores | **CUMPLE** |
| **Seguridad #45 · bloqueo** | Bloquear una IP que supere 120 solicitudes/minuto | 119 respuestas HTTP 403 en la ejecución documentada | **CUMPLE** |
| **Seguridad #45 · disponibilidad** | Otra IP conserva acceso con latencia < 1.5 s | HTTP 200 en 138 ms | **CUMPLE EN LA OBSERVACIÓN** |
| **Seguridad #45 · mitigación** | Mitigación ≤ 30 s después de superar el umbral | No se suministraron timestamps suficientes | **EVIDENCIA PENDIENTE** |
| **Mantenibilidad #27** | < 4 h, duplicación ≤ 1%, complejidad < 10, éxito ≥ 99% a 150 TPS | Plan de medición definido | **VALIDACIÓN PENDIENTE** |

## Documentación

### Liderazgo y estándares

- [Líder · Sprint 4](Lider)

### Experimento de latencia

- [Diseño](Experimento-Latencia-Diseno)
- [Implementación y resultados](Experimento-Latencia-Implementacion)

### Experimento de seguridad

- [Diseño](Experimento-Seguridad-Diseno)
- [Implementación y resultados](Experimento-Seguridad-Implementacion)

### Mantenibilidad

- [ASR de Mantenibilidad](ASR-Mantenibilidad)

## Principios de documentación

- **Evidencia antes que afirmaciones:** cada conclusión se relaciona con un resultado observable.
- **Reproducibilidad:** se documentan endpoints, cargas, umbrales y herramientas.
- **Trazabilidad:** cada ASR se conecta con criterios de aceptación y evidencia.
- **Portabilidad:** los diagramas se mantienen como Mermaid y las imágenes usan rutas relativas.
- **Transparencia:** las métricas no disponibles se reportan como pendientes y no se aproximan.
- **Alcance controlado:** no se realizan afirmaciones de capacidad mayores que las pruebas ejecutadas.

---

**Proyecto:** Provesi / Inventum  
**Sprint:** 4  
**Responsable de documentación:** Miguel Vega