# Optimización en MongoDB Atlas - Ecommify

## Descripción

Este repositorio contiene el desarrollo de la actividad práctica de optimización en MongoDB Atlas para el catálogo de productos y el módulo analítico de Ecommify.

La actividad incluye la implementación de índices compuestos, índices parciales, índices de texto, validación mediante `explain("executionStats")` y optimización de pipelines de agregación.

## Objetivo general

Aplicar técnicas de optimización en MongoDB Atlas sobre colecciones relacionadas con un escenario de comercio electrónico, evaluando el impacto de los índices y de la estructura de los pipelines de agregación.

## Objetivos específicos

- Crear una base de datos en MongoDB Atlas para el caso Ecommify.
- Cargar datos de prueba para catálogo de productos y reseñas.
- Implementar índices compuestos aplicando la regla ESR: Equality, Sort, Range.
- Crear índices parciales para subconjuntos relevantes de datos.
- Implementar índices de texto para búsquedas full-text.
- Validar el impacto de los índices mediante `explain("executionStats")`.
- Construir y optimizar un aggregation pipeline con mínimo cinco stages.
- Documentar el proceso técnico y las evidencias obtenidas.

## Estructura del repositorio

```text
MongoDB_Ecommify_Optimizacion/
│
├── README.md
├── .gitignore
├── integrantes.txt
│
├── notebooks/
│   └── ecommify_optimizacion.ipynb
│
├── scripts/
│   ├── 01_carga_datos.py
│   ├── 02_indices.py
│   ├── 03_explain_queries.py
│   └── 04_aggregation_pipeline.py
│
├── evidencias/
│   └── README.md
│
├── docs/
│   └── informe_optimizacion.md
│
└── datasets/



