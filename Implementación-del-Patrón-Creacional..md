# Implementación del Patrón Creacional

## Módulo seleccionado

La funcionalidad seleccionada para aplicar la refactorización arquitectónica fue el **registro de gastos con validación del presupuesto y generación de recomendaciones financieras**.

Cuando un usuario registra un gasto, el sistema:

1. Recibe los datos ingresados.
2. Construye y valida el gasto.
3. Busca el presupuesto mensual correspondiente al usuario y a la categoría.
4. Guarda el gasto en la base de datos.
5. Calcula cuánto dinero ha gastado el usuario durante ese mes.
6. Genera una recomendación según el porcentaje del presupuesto utilizado.

---

## Problema arquitectónico

El registro de un gasto involucra diferentes responsabilidades:

- Recibir y validar los datos del formulario.
- Construir un objeto `Expense`.
- Verificar que exista un presupuesto para la categoría y el mes.
- Consultar los gastos acumulados.
- Calcular el porcentaje del presupuesto consumido.
- Seleccionar un motor de recomendaciones.
- Guardar la información en la base de datos.
- Mostrar el resultado al usuario.

Para evitar que todas estas responsabilidades estuvieran concentradas en la Vista, se dividió el flujo en diferentes capas y componentes.

---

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

---

## Explicación

La arquitectura se divide en los siguientes componentes principales:

- **Vista (`ExpenseCreateView`):** es el punto de entrada de la funcionalidad. Recibe la solicitud del usuario mediante el formulario, obtiene los datos validados y llama al Servicio. La Vista no contiene la lógica financiera ni realiza directamente las consultas necesarias para validar el presupuesto.

- **Servicio (`ExpenseRegistrationService`):** contiene y coordina la lógica del negocio. Se encarga de construir el gasto, buscar el presupuesto correspondiente, guardar el gasto, calcular el consumo mensual y solicitar la generación de una recomendación financiera.

- **Builder (`ExpenseBuilder`):** es responsable de construir el objeto `Expense` paso a paso mediante una interfaz fluida. Antes de devolver el objeto al Servicio, verifica que existan los campos obligatorios y que se cumplan reglas como que el monto sea mayor que cero y que la fecha no se encuentre en el futuro.

- **Factory (`RecommendationEngineFactory`):** se encarga de crear el motor de recomendaciones adecuado según la configuración de la aplicación. Esto permite cambiar el comportamiento del sistema sin modificar el Servicio.

- **Motores de recomendación:** representan las diferentes implementaciones que puede devolver la Factory. El sistema cuenta con un motor simulado y un motor real basado en el presupuesto del usuario.

---

## Flujo de interacción

1. El usuario completa el formulario para registrar un gasto.
2. La Vista recibe la petición y obtiene los datos validados del formulario.
3. La Vista llama a `ExpenseRegistrationService`.
4. El Servicio utiliza `ExpenseBuilder` para construir el gasto.
5. El Builder valida que el usuario, el monto, la categoría y la fecha sean correctos.
6. El Servicio busca el presupuesto del usuario para la misma categoría, mes y año del gasto.
7. Si no existe un presupuesto, el sistema informa al usuario y no registra el gasto.
8. Si el presupuesto existe, el Servicio guarda el gasto.
9. El Servicio calcula el total gastado por el usuario en esa categoría durante el mes.
10. La Factory selecciona el motor de recomendaciones configurado.
11. El motor genera una recomendación según el porcentaje del presupuesto utilizado.
12. El Servicio retorna el gasto registrado y la recomendación a la Vista.
13. La Vista muestra el resultado al usuario.

---

## Implementación del patrón Builder

El patrón Builder se implementó mediante la clase `ExpenseBuilder`, ubicada en:

```text
expenses/domain/expense_builder.py
```

El Builder permite construir el gasto paso a paso mediante una interfaz fluida:

```python
expense = (
    ExpenseBuilder()
    .for_user(user)
    .with_amount(data["amount"])
    .in_category(data["category"])
    .on_date(data["date"])
    .with_description(data.get("description", ""))
    .build()
)
```

Antes de crear el objeto final, el Builder valida:

- Que exista un usuario.
- Que se haya indicado un monto.
- Que exista una categoría.
- Que se haya indicado una fecha.
- Que el monto sea mayor que cero.
- Que la fecha del gasto no se encuentre en el futuro.
- Que el modelo cumpla las validaciones definidas en Django.

El Builder no guarda directamente el gasto. Su responsabilidad es construir y devolver un objeto válido. El Servicio es quien decide cuándo almacenarlo en la base de datos.

---

## Implementación del patrón Factory

El patrón Factory se implementó mediante la clase `RecommendationEngineFactory`, ubicada en:

```text
expenses/infra/recommendation_factory.py
```

La Factory selecciona el motor de recomendaciones según la variable de entorno:

```env
RECOMMENDATION_ENGINE=MOCK
```

o:

```env
RECOMMENDATION_ENGINE=REAL
```

### Modo MOCK

Cuando la configuración es `MOCK`, la Factory crea una instancia de:

```text
MockRecommendationEngine
```

Este motor devuelve una recomendación simulada. Se utiliza para demostrar que el comportamiento puede reemplazarse sin modificar el Servicio.

### Modo REAL

Cuando la configuración es `REAL`, la Factory crea una instancia de:

```text
BudgetRecommendationEngine
```

Este motor calcula el porcentaje del presupuesto utilizado y genera una recomendación según tres escenarios:

- Menos del 70 %: el usuario se encuentra dentro de su presupuesto.
- Entre el 70 % y el 99 %: el usuario recibe una advertencia.
- 100 % o más: el sistema informa cuánto dinero excedió el presupuesto.

---

## Inyección de dependencias

La creación del Servicio se realiza en:

```text
expenses/container.py
```

El archivo funciona como punto de composición de dependencias:

```python
def build_expense_registration_service():
    recommendation_factory = RecommendationEngineFactory()

    return ExpenseRegistrationService(
        recommendation_factory=recommendation_factory,
    )
```

De esta manera, `ExpenseRegistrationService` no crea directamente el motor de recomendaciones ni depende de una implementación específica.

El Servicio recibe la Factory desde el exterior:

```python
class ExpenseRegistrationService:
    def __init__(self, recommendation_factory):
        self._recommendation_factory = recommendation_factory
```

Esto reduce el acoplamiento y permite cambiar o reemplazar la dependencia sin modificar la lógica principal del registro de gastos.

---

## Service Layer

La lógica principal se encuentra en:

```text
expenses/services.py
```

`ExpenseRegistrationService` se encarga de:

- Construir el gasto mediante el Builder.
- Buscar el presupuesto mensual.
- Guardar el gasto.
- Calcular el gasto acumulado.
- Calcular el porcentaje utilizado.
- Obtener el motor mediante la Factory.
- Generar la recomendación.
- Retornar el resultado a la Vista.

La operación utiliza `transaction.atomic` para garantizar que el proceso se ejecute de manera completa. Si ocurre un error antes de finalizar, la transacción se revierte y no se guarda información incompleta.

---

## Aplicación de SOLID

### Principio de responsabilidad única

Cada componente tiene una responsabilidad definida:

- La Vista maneja la solicitud y la respuesta.
- El Servicio coordina la lógica del negocio.
- El Builder construye y valida el gasto.
- La Factory selecciona el motor de recomendaciones.
- Los motores generan las recomendaciones.

### Principio abierto/cerrado

Es posible agregar un nuevo motor de recomendaciones sin cambiar la lógica del Servicio. Solo sería necesario crear una nueva implementación y registrarla en la Factory.

### Principio de inversión de dependencias

El Servicio no depende directamente de `MockRecommendationEngine` ni de `BudgetRecommendationEngine`. Depende de una Factory que recibe mediante inyección de dependencias.

---

## Decisiones de diseño

- Se utilizó una View basada en clase para manejar el formulario.
- La lógica financiera se trasladó al Service Layer.
- Se utilizó un Builder para impedir la creación de gastos incompletos o inválidos.
- Se utilizó una Factory para cambiar el motor de recomendaciones mediante una variable de entorno.
- Se aplicó inyección de dependencias para reducir el acoplamiento.
- El presupuesto se valida por usuario, categoría, mes y año.
- El gasto solo se guarda si existe un presupuesto correspondiente.
- Se utilizó `DecimalField` para manejar correctamente los valores monetarios.
- Se utilizó una transacción para conservar la consistencia de la operación.

---

## Resultado

La implementación permite registrar un gasto mediante una arquitectura desacoplada.

La Vista se mantiene enfocada en la interacción con el usuario, mientras que la lógica del negocio se encuentra en el Servicio. El Builder garantiza la creación de un gasto válido y la Factory permite cambiar el comportamiento de las recomendaciones mediante configuración externa.

Con esta estructura, la funcionalidad queda más organizada, mantenible y preparada para futuras extensiones.
