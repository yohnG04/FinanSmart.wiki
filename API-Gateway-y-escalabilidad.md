# API Gateway y escalabilidad

Para este Entregable 1 **no se implementa un API Gateway real**.

El objetivo es documentar cómo la arquitectura actual de FinanSmart permite incorporar uno en el futuro sin tener que reescribir la lógica principal del sistema.

## Visión futura de arquitectura

```text
Cliente web / móvil
        ↓
    API Gateway
        ↓
      /api/...
        ↓
   DRF APIViews
        ↓
   Service Layer
        ↓
Dominio / Infraestructura
        ↓
   Base de datos
```

El API Gateway actuaría como un punto de entrada central para las solicitudes realizadas por los clientes.

## Responsabilidades futuras del API Gateway

En una evolución del sistema, un API Gateway podría encargarse de funciones como:

* Autenticación centralizada.
* Routing de solicitudes.
* Rate limiting.
* Logging.
* Versionamiento de la API.
* Balanceo de carga.
* Monitoreo del tráfico.

## Relación con la arquitectura actual

FinanSmart mantiene separadas las APIViews de la lógica de negocio.

Actualmente, el flujo principal es:

```text
APIView
   ↓
Service Layer
   ↓
Dominio / Infraestructura
```

Esto significa que las APIViews funcionan principalmente como una capa de exposición.

La lógica financiera y los casos de uso permanecen concentrados en los Services.

Por esta razón, si en el futuro se incorpora un API Gateway, la lógica de negocio no tendría que trasladarse ni reescribirse.

La nueva estructura podría ser:

```text
Cliente
   ↓
API Gateway
   ↓
APIView
   ↓
Service
   ↓
Dominio
```

## Ventajas de esta preparación

La separación actual permite:

* Cambiar la forma en la que los clientes acceden al sistema sin modificar las reglas de negocio.
* Incorporar mecanismos de control de tráfico.
* Centralizar autenticación y monitoreo.
* Facilitar un posible versionamiento de la API.
* Preparar el sistema para una futura ampliación de infraestructura.

## Escalabilidad

Actualmente FinanSmart funciona como una aplicación Django organizada por capas.

La arquitectura no requiere utilizar microservicios para este entregable.

Sin embargo, la separación entre:

* API.
* Service Layer.
* Dominio.
* Infraestructura.
* Persistencia.

facilita futuras modificaciones en la forma de desplegar o exponer las funcionalidades.

La incorporación de un API Gateway sería una evolución de la capa de acceso al sistema y no un cambio en la lógica central de los casos de uso.
