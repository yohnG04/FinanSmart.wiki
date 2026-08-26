# Service Layer y patrones creacionales

FinanSmart utiliza una arquitectura donde la lógica de negocio se mantiene separada de las Views y de los Serializers.

Para lograrlo, el proyecto utiliza principalmente:

* **Service Layer**
* **Builder**
* **Factory**
* Composición de dependencias mediante `container.py`

---

## Service Layer

El **Service Layer** concentra y coordina los casos de uso principales de FinanSmart.

Las Views y APIViews no deben encargarse de realizar cálculos financieros ni ejecutar directamente reglas de negocio.

El flujo general es:

```text
APIView / View
      ↓
Serializer / Form
      ↓
Service
      ↓
Dominio / ORM / Infraestructura
      ↓
Resultado
```

De esta forma, una APIView se encarga principalmente de:

1. Recibir una petición.
2. Validar los datos mediante un Serializer.
3. Llamar al Service correspondiente.
4. Recibir el resultado.
5. Devolver una respuesta HTTP.

Los Services concentran operaciones relacionadas con:

* Gastos.
* Ingresos.
* Metas de ahorro.
* Abonos a metas.
* Consultas de información financiera.

Esta separación permite que tanto la interfaz web como la API REST puedan reutilizar la misma lógica sin duplicarla.

---

# ExpenseBuilder

Para la construcción de gastos se utiliza el patrón creacional **Builder** mediante la clase:

`ExpenseBuilder`

El objetivo del Builder es permitir construir un gasto paso a paso antes de persistirlo.

Además, utiliza una **Fluent Interface**, por lo que los métodos pueden encadenarse.

Conceptualmente:

```python
ExpenseBuilder() \
    .for_user(user) \
    .with_amount(amount) \
    .in_category(category) \
    .on_date(date) \
    .with_description(description) \
    .build()
```

Cada método devuelve nuevamente el Builder.

El método `build()` completa la construcción del objeto `Expense` una vez se cuenta con los datos necesarios.

## Ventajas del Builder

* Centraliza la construcción de un gasto.
* Evita que la construcción quede repartida entre diferentes Views.
* Mejora la legibilidad.
* Facilita agregar validaciones.
* Reduce el acoplamiento entre la capa de presentación y la creación de entidades.

---

# RecommendationEngineFactory

FinanSmart utiliza el patrón creacional **Factory** para seleccionar el motor encargado de generar recomendaciones financieras.

La clase encargada de esta responsabilidad es:

`RecommendationEngineFactory`

La selección depende de la variable de entorno:

```text
RECOMMENDATION_ENGINE
```

Actualmente puede configurarse como:

```text
RECOMMENDATION_ENGINE=MOCK
```

o:

```text
RECOMMENDATION_ENGINE=REAL
```

## Modo MOCK

El modo `MOCK` utiliza una implementación simulada del motor de recomendaciones.

Es útil para:

* Desarrollo.
* Demostraciones.
* Pruebas.
* Evitar depender de un servicio externo.

## Modo REAL

El modo `REAL` utiliza la implementación real configurada para generar las recomendaciones financieras.

## Flujo del Factory

```text
ExpenseRegistrationService
          ↓
RecommendationEngineFactory
          ↓
RecommendationEngine
          ↓
generate(...)
```

El Service no necesita conocer directamente cuál implementación concreta se está utilizando.

Esto permite cambiar el motor de recomendaciones sin modificar el flujo principal del registro de gastos.

---

# Inyección y composición mediante container.py

El archivo `container.py` funciona como punto de composición de dependencias.

Su responsabilidad es construir los Services con las dependencias que necesitan.

Conceptualmente:

```text
APIView
   ↓
container.py
   ↓
Service
   ↓
Dependencias
```

Esto evita que las Views tengan que crear directamente las implementaciones utilizadas por los Services.

Además, permite sustituir dependencias con mayor facilidad y mantener un menor acoplamiento entre capas.

---

# Relación con SOLID

Esta arquitectura se relaciona principalmente con varios principios SOLID.

## Single Responsibility Principle – SRP

Cada componente tiene una responsabilidad específica:

* Views/APIViews: comunicación HTTP.
* Serializers: validación y transformación de datos.
* Services: casos de uso y lógica de negocio.
* Builder: construcción de gastos.
* Factory: selección del motor de recomendaciones.
* Models: persistencia y relaciones.

## Open/Closed Principle – OCP

El sistema de recomendaciones puede extenderse con nuevas implementaciones sin modificar directamente el flujo principal de registro de gastos.

## Dependency Inversion Principle – DIP

Los componentes de alto nivel no necesitan depender directamente de una implementación concreta del motor de recomendaciones.

La Factory y la composición mediante `container.py` permiten reducir ese acoplamiento.

---

# Decisión de diseño principal

La decisión más importante de esta arquitectura es mantener la lógica de negocio fuera de:

* `views.py`
* `expenses/api/views.py`
* Serializers

Estos componentes deben delegar los casos de uso al Service Layer.

Esto permite mantener una arquitectura más organizada, reutilizable y fácil de extender.
