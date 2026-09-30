# Migración a Microservicios (Strangler Pattern)

## Taller 02 – Arquitectura de Software 2026

Para el Taller 02, FinanSmart evoluciona parcialmente desde su arquitectura monolítica en Django hacia una arquitectura híbrida aplicando el **Strangler Pattern**.

El objetivo no es convertir toda la aplicación en microservicios, sino identificar una funcionalidad con una frontera clara, extraerla del monolito y permitir que ambos sistemas coexistan durante la transición.

La funcionalidad seleccionada fue el **motor de recomendaciones financieras**, que fue migrado a un microservicio independiente construido con **Flask**.

Durante esta etapa, **Django y Flask coexisten**, mientras **Nginx** funciona como punto de entrada y dirige cada solicitud hacia el servicio correspondiente.

---

# 1. Matriz de decisión

Antes de seleccionar el módulo a extraer se analizaron diferentes funcionalidades de FinanSmart teniendo en cuenta:

- Frecuencia de cambio.
- Consumo de recursos.
- Nivel de acoplamiento.
- Dependencia con la base de datos.
- Facilidad de separación del monolito.

| Módulo | Frecuencia de cambio | Consumo de recursos | Acoplamiento | Decisión |
|---|---|---|---|---|
| Ingresos | Baja | Bajo | Alto con Django ORM y usuarios | Mantener en Django |
| Metas de ahorro y abonos | Media | Bajo | Alto con SavingsGoal, SavingsContribution y persistencia | Mantener en Django |
| Recomendaciones financieras | Media/Alta | Potencialmente medio/alto | Bajo | **Migrar a Flask** |

## Justificación

El módulo de recomendaciones financieras fue seleccionado porque tiene una frontera de responsabilidad clara y un menor acoplamiento con el resto del sistema.

A diferencia de los módulos de ingresos o metas de ahorro, el motor de recomendaciones no necesita consultar directamente múltiples entidades de la base de datos.

Para generar una recomendación necesita principalmente:

- Nombre de la categoría.
- Valor gastado.
- Límite del presupuesto.

Además, esta funcionalidad podría aumentar su consumo de recursos en el futuro si se incorporan algoritmos más complejos, inteligencia artificial o servicios externos.

---

# 2. Módulo seleccionado

## Motor de recomendaciones financieras

El motor recibe información financiera ya procesada y genera una recomendación para el usuario.

### Ejemplo de entrada

```json
{
  "category_name": "Comida",
  "spent": 850000,
  "limit": 1000000
}
```

### Ejemplo de respuesta

```json
{
  "category_name": "Comida",
  "spent": "850000",
  "limit": "1000000",
  "recommendation": "Atención: has utilizado el 85.0% de tu presupuesto de Comida. Reduce los gastos no esenciales."
}
```

La separación de esta funcionalidad permite que pueda evolucionar y desplegarse independientemente del monolito Django.

---

# 3. Microservicio Flask

Se creó un microservicio independiente utilizando **Flask**.

La estructura utilizada es:

```text
recommendation_service/
├── app.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

El microservicio expone el endpoint:

```http
POST /api/v2/recommendations/
```

Este endpoint recibe información mediante JSON y devuelve también una respuesta JSON.

También se implementó un endpoint de salud:

```http
GET /health/
```

Una respuesta correcta es:

```json
{
  "status": "ok"
}
```

Este endpoint permite comprobar que el microservicio se encuentra funcionando correctamente.

---

# 4. Manejo de errores

El microservicio implementa validaciones y manejo estructurado de errores.

Por ejemplo, si no se envía el campo obligatorio `limit`:

```json
{
  "category_name": "Comida",
  "spent": 850000
}
```

la respuesta es:

```json
{
  "detail": "Faltan campos obligatorios: limit",
  "error": "missing_fields"
}
```

con código HTTP:

```text
400 Bad Request
```

También se contempla el manejo de errores internos mediante:

```text
500 Internal Server Error
```

con respuestas JSON estructuradas.

---

# 5. Contenedorización con Docker

La nueva arquitectura utiliza **Docker Compose** para ejecutar los diferentes componentes del sistema.

Se configuraron cuatro servicios:

| Servicio | Responsabilidad |
|---|---|
| `django_web` | Monolito Django |
| `recommendation_service` | Microservicio Flask |
| `db` | Base de datos PostgreSQL |
| `nginx` | Proxy inverso y punto de entrada |

El microservicio Flask posee un `Dockerfile` independiente.

Django también se ejecuta dentro de un contenedor independiente.

Para la arquitectura ejecutada con Docker Compose se configuró **PostgreSQL** como base de datos.

Los servicios pueden levantarse mediante:

```bash
docker compose up --build
```

La arquitectura permite iniciar los cuatro componentes de forma coordinada.

---

# 6. Orquestación del tráfico con Nginx

Nginx funciona como punto de entrada único para FinanSmart.

Las solicitudes se distribuyen según su URL:

```text
/                           → Django
/api/v1/...                 → Django
/api/v2/recommendations/    → Flask
```

La configuración principal utilizada es:

```nginx
server {
    listen 80;
    server_name localhost;

    location /api/v2/recommendations/ {
        proxy_pass http://recommendation_service:5000;
    }

    location /api/v1/ {
        proxy_pass http://django_web:8000/api/;
    }

    location / {
        proxy_pass http://django_web:8000;
    }
}
```

Esto permite que el cliente utilice un único punto de entrada.

Nginx determina internamente si la petición debe ser atendida por Django o por Flask.

---

# 7. Nueva arquitectura

```mermaid
flowchart TD
    C[Cliente Web / API] --> N[Nginx :8080]

    N -->|/ y /api/v1/...| D[Django Monolith]
    N -->|/api/v2/recommendations/| F[Flask Recommendation Service]

    D --> DB[(PostgreSQL)]

    F --> R[Motor de Recomendaciones]
```

La arquitectura de FinanSmart ahora es híbrida.

## Django continúa manejando

- Autenticación.
- Gastos.
- Ingresos.
- Presupuestos.
- Metas de ahorro.
- Abonos.
- Interfaz web.
- API versión 1.

## Flask maneja

- Generación independiente de recomendaciones financieras.
- Endpoint `/api/v2/recommendations/`.
- Health check del microservicio.

---

# 8. Aplicación del Strangler Pattern

Antes del Taller 02, FinanSmart funcionaba principalmente como un monolito en Django.

La arquitectura podía representarse así:

```text
Cliente
   ↓
Django
   ↓
Lógica de negocio
   ↓
Base de datos
```

Después de aplicar el Strangler Pattern:

```text
                     ┌────────→ Django
                     │
Cliente → Nginx ─────┤
                     │
                     └────────→ Flask Recommendations
```

Las funcionalidades existentes continúan funcionando dentro de Django.

Las solicitudes dirigidas a:

```text
/api/v2/recommendations/
```

son procesadas por Flask.

Las solicitudes dirigidas a:

```text
/api/v1/...
```

continúan siendo procesadas por Django.

Esto permite migrar progresivamente funcionalidades sin reemplazar todo el sistema de una sola vez.

---

# 9. Evidencia de funcionamiento

Durante las pruebas se verificó que la nueva arquitectura funciona correctamente.

## Estado de los servicios

Se comprobó mediante:

```bash
docker compose ps
```

que se encuentran activos:

- PostgreSQL.
- Django.
- Flask.
- Nginx.

PostgreSQL y el microservicio de recomendaciones fueron reportados como `healthy`.

## Frontend Django

Solicitud:

```http
GET /
```

Respuesta:

```text
302 Found
Location: /accounts/login/?next=/
```

Esto demuestra que Nginx dirige correctamente las rutas generales hacia Django.

## API Django

Solicitud:

```http
GET /api/v1/expenses/
```

Respuesta:

```text
403 Forbidden
```

con:

```json
{
  "detail": "Authentication credentials were not provided."
}
```

Este `403` confirma que la solicitud pasó por Nginx, llegó correctamente a Django y se aplicó la política de autenticación del API.

## Microservicio Flask

Solicitud:

```http
POST /api/v2/recommendations/
```

Entrada:

```json
{
  "category_name": "Comida",
  "spent": 850000,
  "limit": 1000000
}
```

Respuesta:

```text
200 OK
```

con:

```json
{
  "category_name": "Comida",
  "limit": "1000000",
  "recommendation": "Atención: has utilizado el 85.0% de tu presupuesto de Comida. Reduce los gastos no esenciales.",
  "spent": "850000"
}
```

## Error controlado

Una petición sin el campo `limit` produjo:

```text
400 Bad Request
```

con:

```json
{
  "detail": "Faltan campos obligatorios: limit",
  "error": "missing_fields"
}
```

Esto confirma que el microservicio maneja errores mediante respuestas JSON estructuradas.

---

# 10. Impacto esperado

La extracción del motor de recomendaciones permite:

- Reducir el acoplamiento de esta funcionalidad con el monolito.
- Desplegar el servicio de recomendaciones independientemente.
- Escalar únicamente este servicio si aumenta su carga.
- Incorporar algoritmos financieros más complejos.
- Facilitar una futura integración con inteligencia artificial.
- Evitar que procesamiento intensivo de recomendaciones afecte directamente a Django.
- Mantener el sistema existente funcionando durante la migración.
- Reducir el riesgo de una migración completa hacia microservicios.

---

# 11. Resultado

FinanSmart pasó de una arquitectura principalmente monolítica a una **arquitectura híbrida** aplicando el Strangler Pattern.

Actualmente coexisten:

- Django.
- Flask.
- PostgreSQL.
- Nginx.
- Docker Compose.

La funcionalidad seleccionada para la extracción fue el **motor de recomendaciones financieras**.

El resto del sistema continúa funcionando dentro del monolito Django.

Nginx permite que ambas arquitecturas coexistan y dirige las solicitudes hacia el servicio correspondiente según la URL.

Esta estrategia permite seguir evolucionando FinanSmart gradualmente sin necesidad de migrar todas sus funcionalidades a microservicios al mismo tiempo.