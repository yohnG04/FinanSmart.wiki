# Diagrama de secuencia

La funcionalidad seleccionada para el diagrama de secuencia es el **registro de un gasto**, debido a que es uno de los flujos más completos de FinanSmart.

Este proceso involucra:

* Validación de los datos de entrada.
* Uso del Service Layer.
* Construcción del gasto mediante `ExpenseBuilder`.
* Consulta del presupuesto correspondiente.
* Persistencia del gasto.
* Cálculo del gasto acumulado.
* Selección del motor de recomendaciones mediante `RecommendationEngineFactory`.
* Generación de la recomendación financiera.
* Construcción de la respuesta HTTP.

## Flujo general

1. El usuario envía una solicitud `POST /api/expenses/`.
2. `ExpenseAPIView` recibe la petición.
3. `ExpenseCreateSerializer` valida los datos.
4. La APIView llama a `ExpenseRegistrationService`.
5. El Service utiliza `ExpenseBuilder` para construir el gasto.
6. Se consulta el presupuesto correspondiente.
7. El gasto se almacena en la base de datos.
8. Se calcula el gasto acumulado.
9. El Service solicita un motor de recomendaciones a `RecommendationEngineFactory`.
10. El motor genera la recomendación.
11. El Service devuelve el resultado a la APIView.
12. La APIView responde con `201 Created`.

## Diagrama

```mermaid id="9dusnd"
sequenceDiagram
    actor Usuario
    participant API as ExpenseAPIView
    participant Serializer as ExpenseCreateSerializer
    participant Service as ExpenseRegistrationService
    participant Builder as ExpenseBuilder
    participant DB as Base de Datos
    participant Factory as RecommendationEngineFactory
    participant Engine as RecommendationEngine

    Usuario->>API: POST /api/expenses/
    API->>Serializer: Validar entrada
    Serializer-->>API: Datos válidos
    API->>Service: register(user, data)

    Service->>Builder: Construir Expense
    Builder-->>Service: Expense válido

    Service->>DB: Buscar presupuesto
    DB-->>Service: Budget

    Service->>DB: Guardar Expense
    Service->>DB: Calcular gasto acumulado
    DB-->>Service: Total gastado

    Service->>Factory: create()
    Factory-->>Service: RecommendationEngine

    Service->>Engine: generate(...)
    Engine-->>Service: Recomendación

    Service-->>API: Resultado
    API-->>Usuario: 201 Created
```

## Interpretación

El diagrama muestra cómo la APIView no ejecuta directamente las reglas del negocio.

Su responsabilidad consiste en recibir la solicitud, validar la información y delegar el caso de uso al `ExpenseRegistrationService`.

El Service coordina el resto del proceso:

* Utiliza `ExpenseBuilder`.
* Consulta el presupuesto.
* Persiste el gasto.
* Calcula la información necesaria.
* Solicita el motor de recomendaciones.
* Genera el resultado final.

Esta separación mantiene las responsabilidades distribuidas entre las diferentes capas de la arquitectura.
