# Implementación del Patrón Creacional

## Interacción entre la Vista, el Servicio y el Builder

### Diagrama

```mermaid
flowchart LR

A[Usuario] --> B[Vista]

B -->|Envía la solicitud| C[Servicio]

C -->|Solicita la construcción del objeto| D[Builder]

D -->|Construye y valida el objeto| C

C -->|Guarda o procesa la información| E[(Base de Datos)]

C -->|Retorna el resultado| B

B --> A
```

## Explicación

La arquitectura se divide en tres componentes principales:

- **Vista (View):** Es el punto de entrada de la aplicación. Recibe la solicitud del usuario, obtiene los datos del request y los envía al servicio. No contiene lógica de negocio.

- **Servicio (Service):** Contiene la lógica del negocio. Se encarga de coordinar el flujo de la operación y delega la creación del objeto al Builder.

- **Builder:** Es responsable de construir el objeto paso a paso y verificar que toda la información requerida sea válida antes de devolverlo al servicio.

### Flujo de interacción

1. El usuario realiza una solicitud desde la aplicación.
2. La Vista recibe la petición y la envía al Servicio.
3. El Servicio solicita al Builder la creación del objeto necesario para ejecutar la operación.
4. El Builder construye y valida el objeto antes de devolverlo.
5. El Servicio utiliza ese objeto para realizar la operación correspondiente (por ejemplo, guardar información en la base de datos).
6. Finalmente, el Servicio retorna el resultado a la Vista y esta envía la respuesta al usuario.