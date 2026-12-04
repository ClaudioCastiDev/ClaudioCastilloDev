# ClaudioCastilloDev
Full Stack Developer | Software Engineering

[Español](#claudio-castillo) · [English](#claudio-castillo-1)

# Claudio Castillo

Estudiante de Ingeniería en Informática en Duoc UC (egreso estimado 2028), enfocado en desarrollo **Backend y Full Stack**. Busco mi primera oportunidad como Junior o Trainee, o un programa para estudiantes, en jornada completa o part-time.

Me gusta construir sistemas completos: diseñar los servicios, asegurarlos, probarlos y desplegarlos en la nube.

## Proyectos destacados

### [TecnoMarket](https://github.com/ClaudioCastiDev/Tecnomarket-backend)

E-commerce de productos tecnológicos con arquitectura de microservicios en AWS. Diseñé y desarrollé el backend y la arquitectura; el frontend lo hice en coautoría.

- **Cuatro microservicios Java 17 + Spring Boot** (pedidos, productos, mensajería y administración de Kafka) en EC2, con base de datos propia por servicio en Amazon RDS (MySQL).
- **RabbitMQ para tareas y Kafka para eventos.** RabbitMQ (clúster de 2 nodos) reparte el descuento de stock, el ticket y la notificación con ACK manual, reintentos acotados y colas de errores (DLQ). Kafka (3 brokers) guarda el ciclo de vida de los pedidos para que varios consumer groups lo lean por separado, por ejemplo para analítica de ventas en tiempo real.
- **Inventario consistente:** consumidores idempotentes y descuento atómico para evitar stock negativo en compras simultáneas.
- **Seguridad:** Amazon Cognito (OAuth 2.0 / OIDC con PKCE), API Gateway con 17 rutas protegidas y JWT validado de nuevo en cada servicio.
- **195 pruebas automatizadas** (JUnit 5, Mockito, Vitest), 0 fallos.
- Cada repositorio documenta sus limitaciones conocidas y las mejoras propuestas (transactional outbox, Saga, quorum queues, Amazon MSK).

Repositorios: [pedidos](https://github.com/ClaudioCastiDev/Tecnomarket-backend) · [productos](https://github.com/ClaudioCastiDev/Tecnomarket-productos) · [mensajería](https://github.com/ClaudioCastiDev/Tecnomarket-mensajeria) · [Kafka](https://github.com/ClaudioCastiDev/Tecnomarket-kafka-admin) · [frontend](https://github.com/ClaudioCastiDev/Tecnomarket-frontend)

### [Agente de soporte con RAG](https://github.com/ClaudioCastiDev/Agente_Soporte_RAG)

Agente conversacional de atención al cliente, inspirado en un caso del retail (proyecto académico).

- Agente **ReAct** con **LangChain y LangGraph** sobre **Google Gemini**: decide qué herramienta usar, la ejecuta y responde.
- **RAG** con **ChromaDB** y embeddings locales: responde con documentos propios y cita la fuente.
- API REST con **FastAPI**, memoria por sesión y observabilidad (logs JSON, `trace_id` por request y métricas).
- Pruebas con **pytest** usando un modelo simulado, sin consumir ninguna API.

### [PERN-Store en AWS EKS](https://github.com/ClaudioCastiDev/PERN-Store)

Despliegue automatizado de una aplicación PERN de código abierto. Proyecto individual de DevOps: la aplicación base no es mía; mi trabajo fue todo lo que la rodea.

- Contenerización con **Docker** (imágenes multietapa) y Docker Compose.
- Infraestructura en AWS: VPC con subredes públicas y privadas, **EKS** y **ECR** con escaneo de vulnerabilidades.
- Pipeline en **GitHub Actions**: build, publicación de imágenes y despliegue en Kubernetes, con autoescalado horizontal (HPA).

### [HealthTrack](https://github.com/ClaudioCastiDev/HealthTrack)

App Android para registrar agua, comidas y ejercicio, con resumen diario y funcionamiento sin conexión.

- **Kotlin** y **Jetpack Compose** con arquitectura MVVM, Room, StateFlow y Flow.
- Foto de cada comida con la cámara del sistema y ubicación con Fused Location Provider.

## Stack

| Área | Tecnologías |
| --- | --- |
| Backend | Java, Spring Boot, Node.js / Express, Python (FastAPI) |
| Frontend | Angular, React, TypeScript |
| Móvil | Kotlin, Jetpack Compose |
| IA | LangChain, LangGraph, RAG, ChromaDB, Gemini |
| Mensajería y streaming | RabbitMQ, Apache Kafka |
| Bases de datos | MySQL, PostgreSQL, MongoDB |
| Cloud y DevOps | AWS (EC2, RDS, EKS, ECR, Cognito, API Gateway, Amplify), Docker, Kubernetes, GitHub Actions |
| Seguridad | OAuth 2.0, OpenID Connect, JWT |
| Testing | JUnit, Mockito, Vitest, pytest, Postman |

**Idiomas:** español nativo · inglés C2 (EF SET 74/100)

## Contacto

[LinkedIn](https://www.linkedin.com/in/claudiocastilloh)

---

# Claudio Castillo

Computer Engineering student at Duoc UC (expected graduation 2028), focused on **Backend and Full Stack** development. I'm looking for my first opportunity as a Junior or Trainee, or a student program, full-time or part-time.

I like building complete systems: designing the services, securing them, testing them and deploying them to the cloud.

## Featured projects

### [TecnoMarket](https://github.com/ClaudioCastiDev/Tecnomarket-backend)

Tech e-commerce built with a microservices architecture on AWS. I designed and built the backend and the architecture; the frontend was co-authored.

- **Four Java 17 + Spring Boot microservices** (orders, products, messaging and Kafka administration) on EC2, each with its own database on Amazon RDS (MySQL).
- **RabbitMQ for tasks, Kafka for events.** RabbitMQ (two-node cluster) dispatches stock updates, tickets and notifications with manual ACK, bounded retries and dead-letter queues (DLQ). Kafka (3 brokers) keeps the order lifecycle so several consumer groups can read it independently, for example for real-time sales analytics.
- **Consistent inventory:** idempotent consumers and atomic stock decrement to prevent negative stock under concurrent purchases.
- **Security:** Amazon Cognito (OAuth 2.0 / OIDC with PKCE), API Gateway with 17 protected routes, and JWT validated again in every service.
- **195 automated tests** (JUnit 5, Mockito, Vitest), 0 failures.
- Each repository documents its known limitations and proposed improvements (transactional outbox, Saga, quorum queues, Amazon MSK).

Repositories: [orders](https://github.com/ClaudioCastiDev/Tecnomarket-backend) · [products](https://github.com/ClaudioCastiDev/Tecnomarket-productos) · [messaging](https://github.com/ClaudioCastiDev/Tecnomarket-mensajeria) · [Kafka](https://github.com/ClaudioCastiDev/Tecnomarket-kafka-admin) · [frontend](https://github.com/ClaudioCastiDev/Tecnomarket-frontend)

### [RAG customer support agent](https://github.com/ClaudioCastiDev/Agente_Soporte_RAG)

Conversational customer support agent inspired by a retail use case (academic project).

- **ReAct** agent built with **LangChain and LangGraph** on **Google Gemini**: it chooses a tool, runs it and answers.
- **RAG** with **ChromaDB** and local embeddings: answers from its own documents and cites the source.
- REST API with **FastAPI**, per-session memory and observability (JSON logs, per-request `trace_id` and metrics).
- Tests with **pytest** using a mocked model, with no API calls.

### [PERN-Store on AWS EKS](https://github.com/ClaudioCastiDev/PERN-Store)

Automated deployment of an open-source PERN application. Solo DevOps project: the base application is not mine; my work was everything around it.

- Containerization with **Docker** (multi-stage images) and Docker Compose.
- AWS infrastructure: VPC with public and private subnets, **EKS** and **ECR** with vulnerability scanning.
- **GitHub Actions** pipeline: build, image publishing and deployment to Kubernetes, with horizontal autoscaling (HPA).

### [HealthTrack](https://github.com/ClaudioCastiDev/HealthTrack)

Android app to log water, meals and exercise, with a daily summary and offline storage.

- **Kotlin** and **Jetpack Compose** with MVVM, Room, StateFlow and Flow.
- Meal photos with the system camera and location with Fused Location Provider.

## Stack

| Area | Technologies |
| --- | --- |
| Backend | Java, Spring Boot, Node.js / Express, Python (FastAPI) |
| Frontend | Angular, React, TypeScript |
| Mobile | Kotlin, Jetpack Compose |
| AI | LangChain, LangGraph, RAG, ChromaDB, Gemini |
| Messaging & streaming | RabbitMQ, Apache Kafka |
| Databases | MySQL, PostgreSQL, MongoDB |
| Cloud & DevOps | AWS (EC2, RDS, EKS, ECR, Cognito, API Gateway, Amplify), Docker, Kubernetes, GitHub Actions |
| Security | OAuth 2.0, OpenID Connect, JWT |
| Testing | JUnit, Mockito, Vitest, pytest, Postman |

**Languages:** Spanish (native) · English C2 (EF SET 74/100)

## Contact

[LinkedIn](https://www.linkedin.com/in/claudiocastilloh)
