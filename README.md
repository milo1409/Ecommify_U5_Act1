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

```

## Análisis de productividad de índices

La evaluación de productividad de índices se realizó utilizando `.explain("executionStats")` sobre las consultas principales del catálogo y del módulo analítico de Ecommify. Las métricas analizadas fueron:

- `nReturned`: documentos retornados por la consulta.
- `totalDocsExamined`: documentos examinados por MongoDB.
- `totalKeysExamined`: claves de índice examinadas.
- `executionTimeMillis`: tiempo de ejecución en milisegundos.
- `docsPerReturned`: relación entre documentos examinados y documentos retornados.

Un índice se considera productivo cuando reduce la cantidad de documentos examinados, evita escaneos completos de colección y mantiene o mejora el tiempo de ejecución.

---

### Resultados principales

| Colección | Índice evaluado | Consulta evaluada | Docs examinados antes | Docs examinados después | Tiempo antes | Tiempo después | Resultado |
|---|---|---|---:|---:|---:|---:|---|
| `product_catalog` | `idx_pc_esr_category_region_status_rating_price` | Catálogo por categoría, región, estado, rating y precio | 32.951 | 1.854 | 30 ms | 6 ms | Productivo |
| `product_catalog` | `idx_pc_esr_status_category_units_price` | Productos activos más vendidos por categoría y precio | 32.951 | 2.219 | 30 ms | 7 ms | Productivo |
| `product_catalog` | `idx_pc_partial_active_rating_price` | Productos activos con reseñas suficientes | 32.951 | 120 | 27 ms | 1 ms | Muy productivo |
| `product_reviews` | `product_id_1` / `idx_pr_product_id` | Reseñas por producto | 102.172 | 3 | 97 ms | 1 ms | Muy productivo |
| `product_reviews` | `idx_pr_rating_created_at` | Reseñas negativas recientes | 102.172 | 15.275 | 78 ms | 74 ms | Productivo en documentos examinados |
| `user_behavior` | `idx_ub_event_type_period` | Eventos `PURCHASE` | 112.650 | 112.650 | 176 ms | 190 ms | Baja productividad |
| `sellers` | `idx_sellers_region_city` | Vendedores por región y ciudad | 1.849 | 41 | 2 ms | 1 ms | Muy productivo |

---

### Análisis por colección

#### `product_catalog`

En la colección `product_catalog` se implementaron índices compuestos siguiendo la regla ESR:

- **E - Equality:** campos usados con igualdad.
- **S - Sort:** campos usados para ordenamiento.
- **R - Range:** campos usados con filtros de rango.

El índice `idx_pc_esr_category_region_status_rating_price` fue diseñado para consultas del catálogo que filtran por `category`, `seller_region` y `status`, ordenan por `ratings.average` y aplican rango sobre `price`.

Antes de utilizar el índice, MongoDB examinaba 32.951 documentos para retornar 1.854 resultados. Después de aplicar el índice, la consulta examinó 1.854 documentos y 1.942 claves de índice, reduciendo el tiempo de ejecución de aproximadamente 30 ms a 6 ms.

Esto demuestra que el índice es productivo porque evita el escaneo completo de la colección y mejora la eficiencia de la consulta.

El índice `idx_pc_esr_status_category_units_price` fue evaluado sobre una consulta de productos activos más vendidos. Antes del índice se examinaban 32.951 documentos para retornar 2.219 resultados. Después del índice se examinaron 2.219 documentos y 2.256 claves, reduciendo el tiempo de ejecución de aproximadamente 30 ms a 7 ms.

El índice parcial `idx_pc_partial_active_rating_price` presentó la mejora más significativa. La consulta asociada buscaba productos activos, con mínimo de reseñas, por categoría, región y rango de precio. Antes del índice se examinaban 32.951 documentos para retornar solo 120 resultados. Después del índice se examinaron 120 documentos y 168 claves, con un tiempo de ejecución cercano a 1 ms.

Este resultado evidencia que los índices parciales son especialmente útiles cuando las consultas se enfocan en subconjuntos relevantes de datos, como productos activos con suficiente información de calificación.

---

#### `product_reviews`

En la colección `product_reviews`, el índice por `product_id` fue altamente productivo. Esta colección almacena las reseñas completas y se relaciona lógicamente con `product_catalog` mediante el campo `product_id`.

Antes de utilizar el índice, la consulta por producto examinaba 102.172 documentos para retornar solo 3 reseñas. Después de utilizar el índice, MongoDB examinó únicamente 3 documentos y 3 claves de índice, reduciendo el tiempo de ejecución de aproximadamente 97 ms a 1 ms.

Este índice es fundamental para consultas de reseñas por producto y para optimizar operaciones `$lookup` entre `product_catalog` y `product_reviews`.

También se evaluó el índice `idx_pr_rating_created_at` para consultas de reseñas negativas recientes. Este índice redujo los documentos examinados de 102.172 a 15.275. Aunque el tiempo de ejecución no disminuyó de forma significativa, el plan de consulta fue más eficiente porque evitó el escaneo completo de la colección.

---

#### `user_behavior`

En la colección `user_behavior`, el índice `idx_ub_event_type_period` fue evaluado sobre eventos de tipo `PURCHASE`.

Los resultados muestran que la consulta retornó 112.650 documentos, examinando también 112.650 documentos. Después de aplicar el índice, MongoDB examinó 112.650 claves de índice y el tiempo de ejecución pasó de 176 ms a 190 ms.

Esto indica baja productividad para esta consulta específica, debido a que el valor `PURCHASE` está presente en una proporción muy alta de documentos. Cuando una consulta retorna gran parte de la colección, el índice pierde selectividad y puede no representar una mejora real.

Por esta razón, este índice no se considera prioritario para consultas generales por tipo de evento. Sin embargo, podría ser útil si se combina con filtros más selectivos, como `period`, `userId` o rangos temporales.

---

#### `sellers`

En la colección `sellers`, el índice compuesto `idx_sellers_region_city` fue productivo para consultas de segmentación geográfica.

Antes del índice, MongoDB examinaba 1.849 documentos para retornar 41 vendedores. Después de aplicar el índice, examinó únicamente 41 documentos y 41 claves de índice, reduciendo el tiempo de ejecución de 2 ms a 1 ms.

Aunque la colección `sellers` es pequeña en comparación con `product_catalog` y `product_reviews`, el resultado demuestra que los índices compuestos son útiles cuando se realizan consultas jerárquicas por región y ciudad.

---

### Conclusiones de la evaluación

La optimización de índices permitió mejorar de forma significativa las consultas principales del catálogo y del módulo analítico de Ecommify.

Los índices compuestos basados en la regla ESR fueron efectivos para consultas con filtros de igualdad, ordenamiento y rangos. En particular, los índices sobre `product_catalog` redujeron considerablemente los documentos examinados y mejoraron los tiempos de ejecución.

Los índices parciales demostraron ser especialmente productivos cuando las consultas se enfocan en subconjuntos relevantes, como productos activos con reseñas suficientes. Este enfoque reduce el tamaño del índice y mejora la eficiencia de búsqueda.

El índice por `product_id` en `product_reviews` fue uno de los más importantes, ya que permitió optimizar la relación lógica entre productos y reseñas, reduciendo una consulta de más de 102.000 documentos examinados a solo 3.

No todos los índices generaron mejoras. El índice sobre `events.type` en `user_behavior` mostró baja productividad porque el evento `PURCHASE` aparece en una proporción muy alta de documentos. Esto evidencia que la selectividad del campo es clave para determinar si un índice es realmente útil.

En conclusión, la evaluación con `.explain("executionStats")` permitió identificar qué índices son productivos, cuáles tienen impacto limitado y cuáles requieren consultas más selectivas para justificar su uso.


