# Arquitectura y estructura de carpetas

FinanSmart mantiene una arquitectura por capas con el objetivo de separar la presentación, la validación, la lógica de negocio, el dominio, la infraestructura y la persistencia.

El flujo general de una operación es:

```text
Usuario / Cliente
        ↓
View HTML o APIView
        ↓
Form / Serializer
        ↓
Service Layer
        ↓
Builder / consultas / reglas de negocio
        ↓
Factory / Infraestructura
        ↓
Modelo / Base de datos
        ↓
Resultado
        ↓
View / APIView
        ↓
Usuario / Cliente
```

La idea principal es que las Views y APIViews se encarguen de recibir solicitudes y devolver respuestas, mientras que la lógica de negocio se concentra en los Services.

## Estructura principal

```text
FinanSmart/
│
├── expenses/
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── serializers.py
│   │   ├── urls.py
│   │   └── views.py
│   │
│   ├── domain/
│   │   ├── __init__.py
│   │   ├── exceptions.py
│   │   ├── expense_builder.py
│   │   └── recommendations.py
│   │
│   ├── infra/
│   │   ├── __init__.py
│   │   ├── recommendation_engines.py
│   │   └── recommendation_factory.py
│   │
│   ├── migrations/
│   ├── templates/
│   ├── admin.py
│   ├── apps.py
│   ├── container.py
│   ├── forms.py
│   ├── models.py
│   ├── services.py
│   ├── urls.py
│   └── views.py
│
├── finansmart/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
├── templates/
│   ├── base.html
│   └── registration/
│       └── login.html
│
├── .env.example
├── .gitignore
├── manage.py
└── requirements.txt
```

## Responsabilidad de cada componente

### `api/`

Contiene la capa REST de la aplicación.

* `views.py`: recibe las peticiones HTTP y llama a los Services.
* `serializers.py`: valida y transforma datos de entrada y salida.
* `urls.py`: define las rutas de la API.

Las APIViews no deben contener reglas de negocio ni consultas complejas directamente.

### `domain/`

Contiene elementos relacionados directamente con el dominio de FinanSmart.

Aquí se encuentran:

* Excepciones del dominio.
* `ExpenseBuilder`.
* Abstracciones del sistema de recomendaciones.

### `infra/`

Contiene las implementaciones concretas de componentes que pueden cambiar o sustituirse.

Aquí se encuentran:

* Motores de recomendaciones.
* `RecommendationEngineFactory`.

### `services.py`

Contiene el **Service Layer**.

Los Services coordinan los casos de uso principales de la aplicación y concentran la lógica de negocio.

Entre ellos se manejan operaciones relacionadas con:

* Gastos.
* Ingresos.
* Metas de ahorro.
* Abonos.
* Consultas.

### `container.py`

Funciona como punto de composición de dependencias.

Se encarga de construir los Services junto con las dependencias que necesitan, evitando que las Views conozcan directamente cómo se crean esas implementaciones.

### `models.py`

Contiene las entidades persistentes administradas mediante el ORM de Django.

Su responsabilidad principal es:

* Persistencia.
* Relaciones.
* Tipos de datos.
* Validaciones propias de cada entidad.

La lógica financiera compleja se mantiene fuera de los Models.

### `templates/`

Contiene los archivos HTML utilizados por la interfaz web.

## Regla principal de arquitectura

La arquitectura sigue principalmente este flujo:

```text
APIView / View
      ↓
Serializer / Form
      ↓
Service
      ↓
Dominio / ORM / Infraestructura
```

Esto permite reutilizar la lógica del sistema desde diferentes interfaces y evita duplicar reglas entre el frontend y la API.
