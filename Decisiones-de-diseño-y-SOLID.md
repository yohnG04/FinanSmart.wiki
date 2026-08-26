# Decisiones de diseño y SOLID

La arquitectura de FinanSmart busca mantener una separación clara de responsabilidades y reducir el acoplamiento entre los diferentes componentes.

## Decisiones de diseño principales

### Lógica de negocio fuera de Views

Las Views y APIViews se encargan de recibir solicitudes, llamar a los Services correspondientes y devolver una respuesta.

Los cálculos financieros y reglas del negocio se mantienen fuera de esta capa.

### Lógica de negocio fuera de Serializers

Los Serializers se utilizan para validar la estructura y los tipos de los datos de entrada y salida.

Los cálculos relacionados con presupuestos, progreso de metas y otras reglas financieras son responsabilidad del Service Layer.

### Reutilización del Service Layer

Tanto la interfaz web como la API REST utilizan Services para ejecutar los casos de uso.

Esto evita duplicar lógica entre el frontend y la API.

### Separación entre dominio e infraestructura

Las abstracciones relacionadas con el dominio se mantienen separadas de sus implementaciones concretas.

Un ejemplo es el sistema de recomendaciones, donde las implementaciones concretas se encuentran en `infra/`.

### Uso de Builder

`ExpenseBuilder` centraliza el proceso de construcción de un gasto y utiliza una Fluent Interface para construirlo paso a paso.

### Uso de Factory

`RecommendationEngineFactory` selecciona el motor de recomendaciones según la configuración `MOCK` o `REAL`.

Esto permite cambiar la implementación sin modificar el flujo principal del registro de gastos.

### Composición mediante container.py

`container.py` centraliza la construcción de Services y sus dependencias, evitando que las Views dependan directamente de implementaciones concretas.

---

# Relación con SOLID

## Single Responsibility Principle – SRP

Cada componente tiene una responsabilidad definida:

* Views/APIViews: comunicación con el cliente.
* Serializers: validación y transformación.
* Services: lógica de los casos de uso.
* Models: persistencia y relaciones.
* Builder: construcción de gastos.
* Factory: selección del motor de recomendaciones.

## Open/Closed Principle – OCP

El sistema de recomendaciones puede extenderse con nuevas implementaciones sin modificar directamente la lógica principal de registro de gastos.

## Dependency Inversion Principle – DIP

Los componentes de alto nivel no necesitan depender directamente de una implementación específica del motor de recomendaciones.

La abstracción del motor, la Factory y la composición mediante `container.py` reducen este acoplamiento.

## Interface Segregation Principle – ISP

Las responsabilidades se distribuyen entre componentes específicos, evitando concentrar operaciones no relacionadas dentro de una misma interfaz o clase.

---

Estas decisiones permiten que FinanSmart mantenga una arquitectura organizada, reutilizable y preparada para incorporar nuevas funcionalidades sin introducir lógica de negocio directamente en la capa de presentación.
