# AI Goods Receipt Processing

Proyecto de aprendizaje orientado a Backend SSR/SR utilizando kotlin, Spring Boot, Kafka, OpenTelemetry, Grafana y LLMs.

## Objetivo

Procesar remitos mediante IA, actualizar stock automáticamente y publicar eventos de dominio.

El proyecto busca aprender:

* Arquitectura de microservicios
* Spring Boot 3
* kotlin
* PostgreSQL
* Kafka
* OpenTelemetry
* Grafana
* Docker
* Kubernetes
* Integración con LLMs

---

## Flujo principal

1. Usuario carga remito.
2. Document Processing Service recibe archivo.
3. AI Service extrae información utilizando un LLM.
4. Document Processing Service realiza reconciliación.
5. Se actualiza el stock.
6. Se publica evento Kafka.
7. Notification Service consume el evento.

---

## Roadmap

### Fase 1

* AI Service
* LLM running localy on graphic card
* PostgreSQL for LLM analisys and metrics
* Docker
* Extracción de remitos

### Fase 2

* CRUD inventario
* PostgreSQL

### Fase 3

* Kafka
* Notificaciones

### Fase 4

* OpenTelemetry
* Grafana

### Fase 5

* Kubernetes

---

## Objetivo Final

Demostrar conocimientos prácticos de:

* Microservicios
* Event Driven Architecture
* Observabilidad
* Integración con IA
* Arquitectura Backend Moderna
