# ClubSync

Plataforma web para gestionar clubes extracurriculares: asignación de horario y aula sin conflictos, encuestas de horario, votación e inscripción a clubes.

**Tecnologías:** Node.js, TypeScript, Express, PostgreSQL, Vitest y OpenAPI 3.0.

## Actualización: primer flujo en arquitectura hexagonal

El flujo **CS-01 (Asignar horario y aula)** se implementó con arquitectura hexagonal (puertos y adaptadores), como pide el taller. Los demás casos de uso (autenticación, catálogo, encuestas e inscripciones) permanecen en la arquitectura en capas anterior y se migrarán en los siguientes flujos.

### Estructura del flujo hexagonal

src/

domain/ Entidades y reglas puras (Assignment, Club, Room)

application/

errors/ NotFoundError, ConflictError

ports/in/ CreateAssignmentUseCase (lo que ofrece el sistema)

ports/out/ AssignmentRepository, ClubRepository, RoomRepository, IdGenerator

use-cases/ CreateAssignment (orquesta la regla de negocio)

adapters/

in/http/ AssignmentController y assignmentRoutes (Express)

out/memory/ Repositorios en memoria

out/system/ SystemIdGenerator (UUID)

bootstrap/ createAssignmentController (único lugar que conoce las clases concretas)

app.ts / main.ts Aplicación Express y arranque



Las dependencias apuntan hacia adentro: adapters depende de application, application depende de domain, y el dominio no depende de nada.

### Puertos y adaptadores

| Elemento | Tipo | Descripción |
|---|---|---|
| `CreateAssignmentUseCase` | Puerto de entrada | Caso de uso que ofrece el sistema |
| `AssignmentRepository`, `ClubRepository`, `RoomRepository` | Puertos de salida | Acceso a datos que requiere el caso de uso |
| `IdGenerator` | Puerto de salida | Generación de identificadores |
| `AssignmentController` | Adaptador de entrada | Traduce HTTP al caso de uso y los errores a 400, 404 y 409 |
| `InMemory*Repository` | Adaptadores de salida | Implementaciones en memoria de los repositorios |
| `SystemIdGenerator` | Adaptador de salida | Implementa `IdGenerator` con UUID |

### Reglas del flujo CS-01

- dayOfWeek entre 1 y 7 y startHour entre 7 y 21 (400 si no se cumple).
- El club y el aula deben existir (404).
- La capacidad del aula debe cubrir la del club (409).
- Un club tiene un solo horario (409).
- Un aula no puede estar ocupada dos veces en el mismo día y hora (409).

### Endpoint

`POST /api/assignments`

```json
{ "clubId": 1, "roomId": 1, "dayOfWeek": 2, "startHour": 10 }
```

| Código | Significado |
|---|---|
| 201 | Asignación creada |
| 400 | Datos inválidos |
| 404 | Club o aula inexistente |
| 409 | Conflicto de horario, capacidad o club ya asignado |


## Limitaciones y trabajo pendiente

- Los repositorios del flujo hexagonal son en memoria; falta el adaptador `adapters/out/postgres`.
- Autenticación y roles aún no se aplican en `adapters/in/http` para este flujo.
- Migrar los casos CS-02 a CS-06 y retirar las carpetas `persistence` y `presentation`.
