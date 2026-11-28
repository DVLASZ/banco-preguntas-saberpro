# Banco de Preguntas Saber Pro

Sistema para la gestión, validación y administración de un banco de preguntas para la preparación de las pruebas
Saber Pro. Proyecto de curso de Ingeniería de Software II, Universidad del Cauca, periodo 2026.2.

Los autores redactan preguntas de selección múltiple que el sistema valida estructuralmente; un administrador asigna de 1 a 3 revisores;
los revisores evalúan y la pregunta se aprueba por unanimidad; el administrador publica las aprobadas. Cada paso genera notificaciones (con
correo simulado) y queda en un historial que el autor puede leer para mejorar su pregunta. Con las preguntas publicadas, los estudiantes presentan
simulacros con tiempo y calificación automática, y los docentes ven el desempeño del grupo.

## Roles

| Rol | Qué hace |
|---|---|
| Autor | Redacta, envía a revisión, lee las observaciones y corrige sus preguntas |
| Revisor | Evalúa las preguntas que le asignaron |
| Administrador | Asigna de 1 a 3 revisores, publica las aprobadas y consulta la auditoría |
| Estudiante | Presenta simulacros y ve su progreso, sus fortalezas y sus debilidades |
| Docente | Ve el seguimiento de los estudiantes y el reporte del grupo |

## Tecnología

| Parte | Tecnologías |
|---|---|
| Backend | Java 21, Spring Boot 3, Spring Data JPA, Flyway, PostgreSQL, RabbitMQ |
| Seguridad | Keycloak (OAuth2 con PKCE, JWT) |
| Frontend | Angular, TypeScript |
| Infraestructura | Docker y Docker Compose, con un volumen con nombre por cada base de datos y por Keycloak |
| Calidad | JUnit 5, MockMvc, ArchUnit, JaCoCo, PostgreSQL embebido en las pruebas |
| Monolito del primer corte | Java 17, Swing, SQLite |

## Arquitectura

Microservicios orientados a eventos: cada servicio tiene su propia base de datos y se comunican por RabbitMQ a través de un API Gateway. Son
doce servicios pequeños, cada uno con una sola responsabilidad: usuarios, preguntas, validación, ciclo de vida, asignación de revisores,
evaluación, notificaciones, correo, historial, auditoría, simulacros y seguimiento. `evaluation-service` está organizado con arquitectura hexagonal
y DDD.

```mermaid
flowchart LR
  FE["Frontend Angular"] --> GW["API Gateway"]
  GW --> U["user-service"]
  GW --> Q["question-service"]
  GW --> A["assignment-service"]
  GW --> E["evaluation-service"]
  GW --> N["notification-service"]
  GW --> EM["email-service"]
  GW --> H["history-service"]
  GW --> AU["audit-service"]
  GW --> SI["simulation-service"]
  GW --> TR["tracking-service"]
  Q -- "REST (interno)" --> V["validation-service"]
  Q -- "REST (interno)" --> L["lifecycle-service"]
  L & A & E & N & U & SI -- eventos --> MQ{{"RabbitMQ"}}
  MQ --> Q & L & A & E & N & EM & H & AU & SI & TR
```

El diseño está en la [documentación del segundo corte](docs/corte-2/README.md) y la del [tercer corte](docs/corte-3/README.md).

Los servicios tienen cada uno su README con la API, los eventos, la base de datos y la configuración. El avance del trabajo se ve en el historial de
Git (un commit por cambio, con la autoría de quien lo hizo) y en el tablero de Jira, como se explica en el [flujo de trabajo](docs/general/flujo-de-trabajo.md).

## Estructura del repositorio

```
├── docs/             Documentación: general, corte-1, corte-2 y corte-3
├── monolito/         Corte 1: aplicación de escritorio (app y modulos)
└── microservicios/   Cortes 2 y 3: plataforma y servicios
```

## Cómo ejecutarlo

La pila completa (bases de datos, RabbitMQ, Keycloak, los servicios, el gateway y el frontend), con Docker Desktop:

```bash
cd microservicios
docker compose up -d --build
```

La aplicación queda en http://localhost:4200 y la API en http://localhost:8080 (Swagger agregado en
`/swagger-ui.html`). Los usuarios de prueba y las demás direcciones están en el
[README de microservicios](microservicios/README.md).

Monolito de escritorio (primer corte), con Java 17 y Maven:

```bash
cd monolito
mvn package
java -jar app/target/banco-preguntas-saberpro.jar
```

Más detalles en el [README del monolito](monolito/README.md).

## Documentación

| Documento | Contenido |
|---|---|
| [`docs/general`](docs/general/README.md) | Visión general, flujo de trabajo, convenciones, respuestas de los docentes y enunciados |
| [`docs/corte-1`](docs/corte-1/README.md) | Monolito: historias de usuario, C4, patrones, pruebas |
| [`docs/corte-2`](docs/corte-2/README.md) | Microservicios: contextos y eventos, arquitectura, patrones, prototipos y contratos de la API |
| [`docs/corte-3`](docs/corte-3/README.md) | Hexagonal y DDD, seguridad, simulacros y seguimiento, cobertura de pruebas y el [documento final de arquitectura](docs/corte-3/Documento-Arquitectura-Final.md) con los diagramas C4 |

## Estado

| Corte | Estado |
|---|---|
| 1. Monolito | Entregado |
| 2. Microservicios | Entregado: diez servicios, gateway, frontend web, Docker Compose y pruebas de carga |
| 3. Hexagonal y DDD, seguridad, simulacros y seguimiento | Construido y documentado: doce servicios, 1102 pruebas en verde, cobertura del dominio entre 97 % y 100 % y la pila completa en Docker Compose. La sustentación es el 3 de diciembre de 2026 |

## Autores

- Edward Esteban Dávila Salazar: edwarddavila@unicauca.edu.co
- Laura Isabel Sánchez Fernández
- Kevin Yesid Castaño Herrera
