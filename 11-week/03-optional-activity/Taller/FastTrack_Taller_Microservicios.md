# Aplicación de un Patrón Arquitectónico para FastTrack — Plataforma de Envíos y Logística

**Autor:** Victor Manuel Brand Cepeda
**Curso:** Arquitectura de software 
**Institución:** Corhuila
**Fecha:** 04/09/2025

---

## Objetivos

**Objetivo general:**  
Diseñar y justificar la aplicación de un patrón arquitectónico adecuado para la plataforma FastTrack que permita escalabilidad, mantenibilidad y crecimiento futuro.

---

## Introducción

FastTrack es una plataforma orientada a la gestión de envíos y logística (nacional e internacional) que requiere funcionalidades como: creación y seguimiento de envíos, administración de flota y personal, notificaciones a clientes, y posicionamiento en tiempo real mediante GPS. El presente trabajo propone y fundamenta la elección de un patrón arquitectónico, describe su aplicación práctica al sistema FastTrack y entrega el diseño de solución, diagramas y la estructura técnica necesaria para un desarrollo escalable.

---

## Justificación

La naturaleza distribuida y con picos de carga variables del dominio de logística (p. ej. alta ingestión de posiciones durante ventanas de envío) demanda una arquitectura que:

- Permita escalar partes del sistema de forma independiente (tracking vs notificaciones).  
- Facilite despliegues independientes y actualizaciones sin impacto a todo el sistema.  
- Favorezca la adopción de equipos pequeños responsables por dominios acotados (bounded contexts).  

Por estas razones, se propone la **arquitectura de Microservicios**, que facilita escalabilidad, mantenibilidad y evolución del producto.

---

## Marco teórico

### 1. Principios de Arquitectura de Software
- Separación de responsabilidades, modularidad, cohesión y bajo acoplamiento.  
- Principio de responsabilidad única y diseño orientado a contratos.

### 2. Patrones Arquitectónicos: MVC, Cliente–Servidor, Microservicios
- **MVC:** ideal para separar presentación/negocio en aplicaciones monolíticas; limitado para despliegue independiente de subsistemas.  
- **Cliente–Servidor:** define interacción básica entre cliente y servidor; no especifica particionamiento para escalabilidad por dominios.  
- **Microservicios:** colecciones de servicios pequeños e independientes que comunican por APIs y/o eventos; cada servicio gestiona su propio almacenamiento.

### 3. Comunicación entre servicios
- **Síncrona (REST/gRPC):** adecuada para operaciones CRUD y respuestas inmediatas.  
- **Asíncrona (Mensajería/event-driven):** indispensable para desacoplar componentes, mejorar resiliencia y soportar procesamiento en segundo plano (p. ej. notificaciones a partir de eventos de tracking).

### 4. Persistencia y consistencia en sistemas distribuidos
- Patrón **Database per Service**: cada microservicio administra su propio esquema/DB.  
- **Eventual consistency**: adoptar estrategias de compensación y diseño de eventos para mantener consistencia entre servicios.

### 5. DevOps y observabilidad
- CI/CD, monitoreo (Prometheus/Grafana), logging centralizado (ELK) y tracing (OpenTelemetry/Jaeger) son esenciales para operar microservicios en producción.

---

## Desarrollo del trabajo

### Selección del patrón
**Patrón elegido:** Microservicios.  
**Resumen de la justificación técnica:** permite escalabilidad por servicio, despliegues independientes, soporte para procesamiento en tiempo real vía eventos y un camino claro para añadir nuevas capacidades (optimización de rutas, ML para ETA, etc.).

### Componentes y responsabilidades

- **API Gateway**: punto único de entrada, ruteo, autenticación, rate-limiting y composición de respuestas.  
- **auth-service**: gestión de usuarios, roles y tokens (OAuth2/JWT).  
- **shipments-service**: CRUD de envíos, estados, historial y reglas de negocio.  
- **tracking-service**: ingestión de posiciones, almacenamiento geoespacial, cálculo de ubicaciones recientes y emisión de eventos de ubicación.  
- **notifications-service**: consumidor de eventos (envío de email, SMS, push).  
- **fleet-service**: gestión de vehículos y conductores, asignación de rutas.  
- **admin-service**: panel administrativo para reportes y controles.  
- **Message Broker**: RabbitMQ o Kafka para comunicación asíncrona y eventos.  
- **Datastores**: PostgreSQL (+ PostGIS), Redis (cache) y object storage (S3).

### Estilo de comunicación
- **REST** para operaciones CRUD y APIs públicas (documentadas con OpenAPI).  
- **Mensajería/eventos** para notificaciones y sincronización (ej.: `shipment.created`, `location.updated`).  
- **WebSocket / gRPC** opcional para actualizaciones en tiempo real en la UI.

### Flujo de ejemplo (caso de uso: seguimiento en tiempo real)
1. Cliente crea un envío: `POST /api/shipments` → `shipments-service` crea registro y publica `shipment.created` en el broker.  
2. Dispositivo del transportista envía posiciones: `POST /api/tracking/{shipmentId}/location` → `tracking-service` almacena en PostGIS y publica `location.updated`.  
3. `notifications-service` consume `location.updated` y decide (según reglas) enviar notificación al cliente.  
4. UI (web/móvil) suscrita a un canal WebSocket recibe actualizaciones en tiempo real.

### Persistencia y diseño de datos
- Cada servicio posee su esquema en PostgreSQL.  
- `tracking-service` usa PostGIS para consultas geoespaciales (p. ej. `ST_DWithin`, índices GIST).  
- Redis almacena posiciones recientes y tokens de sesión para lecturas rápidas.

### Seguridad
- Autenticación basada en OAuth2/JWT.  
- TLS para transporte.  
- Gestión de secretos con Vault o Kubernetes Secrets.

---


### Estructura sugerida del repositorio (monorepo)
```
fasttrack/
├─ README.md
├─ docs/
│  ├─ architecture.md
│  └─ plantuml/
│     └─ components.puml
├─ infra/
│  ├─ docker-compose.yml
│  ├─ k8s/
│  └─ helm/
├─ services/
│  ├─ auth-service/
│  ├─ shipments-service/
│  ├─ tracking-service/
│  ├─ notifications-service/
│  └─ fleet-service/
├─ web/
│  ├─ app-web/
│  └─ app-admin/
└─ tools/
   └─ scripts/
```

### Estructura de paquetes (ejemplo backend Java Spring Boot)
- `controller` — endpoints HTTP
- `service` — lógica de negocio
- `repository` — acceso a la base de datos
- `dto` — objetos de transferencia
- `config` — configuración y beans

---

## Publicación de la estructura del proyecto (detalle por capa)

### Backend
- Servicios desacoplados, contract-driven (OpenAPI), pruebas unitarias y contract tests (Pact) entre servicios.

### Frontend
- Web App en React + TypeScript.
- Pattern: `pages/`, `components/`, `services/` (cliente HTTP), `sockets/` (websocket handlers).

### Database
- Postgres por servicio, PostGIS para datos geoespaciales y Redis para cache y sesiones.

### DevOps / Docker
- Dockerfile por servicio, `docker-compose` para desarrollo y manifiestos/Helm para despliegue en Kubernetes.

---


---

---

## Conclusiones

- La arquitectura de Microservicios es adecuada para FastTrack por su capacidad de escalar y permitir desarrollos paralelos.  
- El enfoque event-driven desacopla la ingestión masiva de datos (tracking) de subsistemas consumidores (notifications), mejorando resiliencia.  
- Recomendación práctica: implementar incrementalmente un MVP con `auth-service`, `shipments-service`, `tracking-service` y `notifications-service`, provisto de CI/CD y observabilidad mínima.

---

## Bibliografía (formato APA)

- Fowler, M. (2014). *Microservices: a definition of this new architectural term*.  
- Richardson, C. (2018). *Microservices Patterns: With examples in Java*. Manning Publications.  
- Bass, L., Clements, P., & Kazman, R. (2012). *Software Architecture in Practice* (3rd ed.). Addison-Wesley.  
- Fielding, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures* (Ph.D. thesis). University of California, Irvine.

---
