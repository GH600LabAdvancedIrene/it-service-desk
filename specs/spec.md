# Especificación: API de incidencias (Contoso IT)

Fuentes: [brief.md](../docs/input/brief.md), [contrato-api.md](../docs/input/contrato-api.md), [security-policy.md](../docs/security-policy.md) (SEC-01).

## Alcance

API REST para registrar, consultar y resolver incidencias ficticias. Prioridades: `low`, `medium`, `high`. Estados: `open`, `in_progress`, `resolved`.

Fuera de alcance: interfaz HTML, autenticación, datos personales (PII), despliegue en producción.

## Requisitos transversales

- **RT-01 Validación:** toda entrada inválida responde `422`.
- **RT-02 SQL parametrizado:** ninguna consulta concatena valores de entrada.
- **RT-03 Errores sin trazas:** las respuestas de error no exponen trazas ni detalles internos.
- **RT-04 Sin secretos ni PII:** no se almacenan ni registran datos personales ni credenciales.
- **RT-05 Red privada:** la demostración escucha solo en un puerto local privado; no se publica ningún puerto.
- **RT-06 Interfaz:** la documentación Swagger en `/docs` es la única interfaz de uso.

## US-01: Crear incidencia

**Como** miembro del equipo de IT, **quiero** registrar una incidencia **para** que quede constancia del problema.

**Endpoint:** `POST /tickets`

**Campos de entrada:**

| Campo | Tipo | Reglas |
|---|---|---|
| `title` | string | 1–120 caracteres; no puede estar formado solo por blancos |
| `description` | string | 1–1000 caracteres; no puede estar formado solo por blancos (supuesto, ver abajo) |
| `priority` | string | Uno de `low`, `medium`, `high` |

**Respuesta de éxito:** `201 Created` con el registro creado, que incluye `id` y `status: "open"`.

**Criterios de aceptación:**

- CA-01.1: una petición válida responde `201` y el cuerpo contiene `id` (no nulo) y `status` igual a `open`.
- CA-01.2: `title` de 1 y de 120 caracteres se acepta; de 0 o 121 caracteres responde `422`.
- CA-01.3: `title` compuesto solo por espacios responde `422`.
- CA-01.4: `description` de 1 y de 1000 caracteres se acepta; de 0 o 1001 caracteres responde `422`.
- CA-01.5: `priority` distinta de `low`, `medium`, `high` (incluidas mayúsculas y ausencia del campo) responde `422`.
- CA-01.6: tras una creación válida, la incidencia aparece en `GET /tickets` y `GET /tickets/{id}`.

## US-02: Consultar incidencias

**Como** miembro del equipo de IT, **quiero** listar y consultar incidencias **para** conocer su estado.

**Endpoints:**

- `GET /tickets`: devuelve la lista de incidencias.
- `GET /tickets/{id}`: devuelve el registro o `404`.

**Criterios de aceptación:**

- CA-02.1: `GET /tickets` responde `200` con una lista (vacía si no hay registros) que contiene todas las incidencias creadas.
- CA-02.2: `GET /tickets/{id}` con un id existente responde `200` con el registro completo (`id`, `title`, `description`, `priority`, `status`).
- CA-02.3: `GET /tickets/{id}` con un id inexistente responde `404`.
- CA-02.4: `GET /tickets/{id}` con un id que no es entero válido responde `422`.

## US-03: Cambiar estado de una incidencia

**Como** miembro del equipo de IT, **quiero** cambiar el estado de una incidencia **para** reflejar su avance hasta su resolución.

**Endpoint:** `PATCH /tickets/{id}/status`

**Campo de entrada:** `status`, uno de `open`, `in_progress`, `resolved`.

**Respuesta de éxito:** `200` con el registro actualizado. `404` si la incidencia no existe.

**Auditoría:** cada cambio de estado se registra en una tabla `audit` con, como mínimo: id de la incidencia, estado anterior, estado nuevo y marca de tiempo UTC.

**Criterios de aceptación:**

- CA-03.1: un `status` válido en una incidencia existente responde `200` y el cuerpo refleja el nuevo estado.
- CA-03.2: `status` fuera de `open`, `in_progress`, `resolved` (incluida ausencia del campo) responde `422` y no modifica la incidencia.
- CA-03.3: `PATCH` sobre un id inexistente responde `404`.
- CA-03.4: cada cambio aceptado inserta exactamente una fila en `audit` con estado anterior y nuevo correctos.
- CA-03.5: un `PATCH` rechazado (422 o 404) no inserta filas en `audit`.
- CA-03.6: tras el cambio, `GET /tickets/{id}` devuelve el nuevo estado.

## Supuestos

Estos puntos no están fijados en el brief; se adoptan para poder verificar la especificación:

1. Un `description` formado solo por blancos se trata como inválido, igual que `title`.
2. Los `id` son enteros autoincrementales.
3. El registro de incidencia en `GET` incluye `id`, `title`, `description`, `priority` y `status`.
4. Se permiten todas las transiciones entre estados, incluida la del mismo estado a sí mismo (se registra como fila de auditoría). El brief no define una máquina de estados restringida.

## Preguntas abiertas

- ¿Debe rechazarse un `PATCH` que no cambia el estado (mismo valor)? Actualmente se acepta y audita.

Estado: aprobada para el laboratorio
