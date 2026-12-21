# Tareas: API de incidencias

Especificación: [spec.md](./spec.md). Este documento solo define tareas y verificaciones; no contiene implementación.

## Dependencias

- T-01 es prerrequisito de T-02 y T-03.
- T-02 y T-03 son prerrequisitos de T-04.
- T-04 es prerrequisito de T-05 y T-06.

## Tareas

### T-01: Modelo de datos y conexión SQLite

Definir las tablas `tickets` y `audit`, y la conexión SQLite con consultas parametrizadas.

- Verifica: RT-02; `audit` contiene las columnas indicadas en US-03.
- Verifica: la base de datos se crea al arrancar en un entorno vacío.

### T-02: US-01 Crear incidencia

Implementar `POST /tickets` con validación de `title`, `description` y `priority`.

- Verifica: CA-01.1 a CA-01.6.
- Verifica: RT-01, RT-03.

### T-03: US-02 Consultar incidencias

Implementar `GET /tickets` y `GET /tickets/{id}`.

- Verifica: CA-02.1 a CA-02.4.

### T-04: US-03 Cambiar estado y auditar

Implementar `PATCH /tickets/{id}/status` y la inserción en `audit` dentro de la misma transacción que el cambio de estado.

- Verifica: CA-03.1 a CA-03.6.
- Verifica: si falla la inserción en `audit`, el estado de la incidencia no cambia.

### T-05: Pruebas automatizadas

Crear pruebas en `tests/` que cubran los criterios CA-01.x, CA-02.x y CA-03.x. Cada criterio se cubre una vez.

- Verifica: las pruebas fallan si se elimina la validación de `title` o la inserción en `audit`.
- Verifica: se ejecutan con un único comando documentado.

### T-06: Verificación de seguridad y ejecución local

- Verifica: RT-05, el servidor escucha solo en localhost y no hay puertos publicados en la configuración.
- Verifica: RT-03, una petición con error no devuelve trazas.
- Verifica: RT-04, no hay datos personales ni secretos en el código, datos de ejemplo ni registros.
- Verifica: RT-06, `/docs` carga y permite ejecutar los tres endpoints.

### T-07: Registro de decisiones

Actualizar [project-state.md](../docs/project-state.md) con el estado final, decisiones tomadas (incluidos los supuestos de spec.md) y resultados de las pruebas.

## Pruebas de aceptación

| Criterio | Forma de verificación |
|---|---|
| CA-01.1 a CA-01.6 | Pruebas de integración de `POST /tickets` con los valores límite indicados |
| CA-02.1 a CA-02.4 | Pruebas de integración de los endpoints de consulta |
| CA-03.1 a CA-03.3, CA-03.6 | Pruebas de integración de `PATCH` y `GET` |
| CA-03.4 y CA-03.5 | Consulta directa a la tabla `audit` tras cada petición |
| RT-05 | Inspección de la configuración de arranque |
| RT-06 | Petición HTTP a `/docs` y `/openapi.json` |

## Estado

| Tarea | Estado |
|---|---|
| T-01 | pendiente |
| T-02 | pendiente |
| T-03 | pendiente |
| T-04 | pendiente |
| T-05 | pendiente |
| T-06 | pendiente |
| T-07 | pendiente |
