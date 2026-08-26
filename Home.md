# FinanSmart – Wiki Técnica

## Entregable 1 – Arquitectura de Software 2026

FinanSmart es una aplicación web orientada a la gestión financiera personal. Permite a los usuarios registrar y consultar información relacionada con sus finanzas, principalmente gastos, ingresos y metas de ahorro, además de generar recomendaciones financieras.

Para este Entregable 1 se consolidó una arquitectura basada en separación de responsabilidades, **Service Layer**, **Django REST Framework** y patrones creacionales como **Builder** y **Factory**.

## Estado actual del proyecto

Actualmente se consideran implementadas **4 de las 7 clases principales del dominio**, equivalentes a un avance del:

**57.14 %**

### Clases principales implementadas

* **Usuario**, implementado mediante `django.contrib.auth.User`.
* **Ingreso (`Income`)**
* **Gasto (`Expense`)**
* **Meta de ahorro (`SavingsGoal`)**

### Entidades auxiliares

* `Category`
* `Budget`
* `SavingsContribution`

Estas entidades apoyan los casos de uso principales, pero no hacen parte de las siete clases utilizadas para calcular el porcentaje de avance.

## Funcionalidades principales

Actualmente FinanSmart permite:

* Inicio de sesión mediante autenticación de Django.
* Registro y consulta de gastos.
* Registro y consulta de ingresos.
* Creación y consulta de metas de ahorro.
* Registro y consulta de abonos a metas de ahorro.
* Cálculo del progreso y monto faltante de una meta.
* Validación de gastos contra presupuestos.
* Cálculo del gasto acumulado y porcentaje consumido del presupuesto.
* Generación de recomendaciones financieras.
* Uso de un motor de recomendaciones configurable entre `MOCK` y `REAL`.
* Acceso mediante interfaz web.
* Acceso mediante API REST utilizando Django REST Framework.

## Contenido de esta Wiki

En las siguientes páginas se documentan:

* Arquitectura y estructura de carpetas.
* Service Layer.
* Patrón Builder.
* Patrón Factory.
* Inyección de dependencias mediante `container.py`.
* API REST con Django REST Framework.
* Códigos HTTP utilizados.
* Diagrama de secuencia.
* Preparación para API Gateway.
* Relación de la arquitectura con principios SOLID.

