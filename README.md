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

## Optimización del aggregation pipeline

Se desarrolló un pipeline complejo sobre las colecciones `product_catalog` y `product_reviews` para analizar el desempeño comercial de productos agrupados por categoría y región del vendedor.

El pipeline fue diseñado para cumplir con la complejidad mínima requerida por la actividad, incluyendo más de cinco stages y utilizando operaciones de filtrado, relación entre colecciones, agrupación, transformación, proyección y ordenamiento.

### Stages utilizados

| Stage | Uso dentro del pipeline |
|---|---|
| `$match` | Filtra productos activos por categoría y rango de precio |
| `$lookup` | Relaciona `product_catalog` con `product_reviews` mediante `product_id` |
| `$unwind` | Se utiliza en la versión original para procesar reseñas individualmente |
| `$group` | Agrupa resultados por categoría y región del vendedor |
| `$addFields` | Calcula el indicador `sales_score` |
| `$project` | Reduce y transforma los campos de salida |
| `$sort` | Ordena los resultados por `sales_score` |
| `$limit` | Limita la salida a los 10 mejores resultados |

---

### Técnicas de optimización aplicadas

Para mejorar el rendimiento del pipeline se aplicaron las siguientes técnicas:

1. **Orden correcto de stages:**  
   El stage `$match` se ubicó al inicio del pipeline para reducir la cantidad de documentos procesados desde las primeras etapas.

2. **Uso de índices:**  
   Se utilizaron índices sobre campos empleados en filtros y relaciones, como `status`, `category`, `seller_region`, `price` y `product_id`.

3. **Proyección temprana:**  
   En el pipeline optimizado se agregó un `$project` inmediatamente después del `$match`, conservando únicamente los campos necesarios para las siguientes etapas. Esto reduce el tamaño de los documentos procesados.

4. **Reducción de documentos intermedios:**  
   En la versión original se utilizaba `$unwind` para procesar reseñas, lo cual podía multiplicar documentos intermedios. En la versión optimizada se reemplazó este enfoque por el uso de `$size` sobre el arreglo `reviews`, evitando procesamiento innecesario.

5. **Uso de `allowDiskUse`:**  
   Se configuró `allowDiskUse=True` para permitir que MongoDB utilice almacenamiento temporal en disco cuando el pipeline supere el límite de memoria disponible para operaciones de agregación.

---

### Resultado de la medición

Se ejecutaron ambas versiones del pipeline y se calculó el tiempo promedio de ejecución.

| Pipeline | Tiempo promedio | Documentos retornados | Mejora vs original |
|---|---:|---:|---:|
| Pipeline original | 959.52 ms | 10 | 0% |
| Pipeline optimizado | 362.02 ms | 10 | 62.27% |

---

### Análisis del resultado

El pipeline optimizado redujo el tiempo promedio de ejecución de **959.52 ms** a **362.02 ms**, obteniendo una mejora aproximada del **62.27%** frente al pipeline original.

La mejora se explica principalmente por la reducción del volumen de datos procesado en las etapas intermedias. Al aplicar una proyección temprana después del `$match`, el pipeline conserva únicamente los campos necesarios para el análisis comercial. Además, el reemplazo de `$unwind` por `$size` evita la multiplicación de documentos generada al procesar reseñas individualmente.

Aunque ambos pipelines retornan la misma cantidad de resultados finales, el pipeline optimizado realiza menos trabajo intermedio, lo cual se refleja en una reducción significativa del tiempo de ejecución.

---

### Conclusión

La optimización del aggregation pipeline permitió mejorar el rendimiento del módulo analítico de Ecommify. La combinación de `$match` inicial, uso de índices, proyección temprana, reducción de documentos intermedios y configuración de `allowDiskUse=True` permitió reducir el tiempo promedio de ejecución en **62.27%**.

Este resultado evidencia que el orden de los stages y la reducción temprana de datos son factores clave para mejorar el desempeño de pipelines analíticos en MongoDB Atlas.

## Diseño de sharding y replica sets

El diseño de sharding y replica sets se documenta de forma teórica debido a que el ambiente utilizado corresponde a MongoDB Atlas Free Tier. Este entorno permite validar consultas, índices y pipelines, pero no permite implementar una arquitectura productiva completa con sharding real, múltiples shards, config servers y routers `mongos`.

### Shard key final para `product_catalog`

Para la colección `product_catalog` se propone la siguiente shard key compuesta:

```javascript
{
  "category": 1,
  "seller_region": 1,
  "_id": "hashed"
}
```

Esta shard key combina criterios funcionales y técnicos. El campo `category` permite optimizar consultas frecuentes por categoría de producto. El campo `seller_region` permite segmentar productos por ubicación del vendedor. Finalmente, `_id hashed` ayuda a distribuir documentos de forma uniforme entre shards.

Usar únicamente `category` podría generar hotspots en categorías populares. Usar únicamente `_id hashed` distribuiría bien los documentos, pero no favorecería las consultas frecuentes del catálogo. Por esta razón se selecciona una shard key compuesta que balancea eficiencia de consulta y distribución.

### Configuración teórica de sharding

En un ambiente productivo, la configuración se realizaría de la siguiente forma:

```javascript
sh.enableSharding("ecommify_db")

db.product_catalog.createIndex({
  "category": 1,
  "seller_region": 1,
  "_id": "hashed"
})

sh.shardCollection(
  "ecommify_db.product_catalog",
  {
    "category": 1,
    "seller_region": 1,
    "_id": "hashed"
  }
)
```

Estos comandos no se ejecutan en el cluster gratuito, por lo cual se documentan como referencia para una arquitectura productiva.

### Simulación de distribución across shards

Como alternativa práctica, se simuló la distribución de documentos utilizando una función hash sobre la clave compuesta `category + seller_region + _id`. Esta simulación permite estimar cómo podrían distribuirse los documentos entre tres shards.

Una distribución cercana al 33% por shard se considera adecuada para una arquitectura de tres shards, ya que indica balance de datos y menor riesgo de concentración.

### Sharding para otras colecciones

| Colección         | Shard key propuesta                                | Justificación                                                   |
| ----------------- | -------------------------------------------------- | --------------------------------------------------------------- |
| `product_catalog` | `{ category: 1, seller_region: 1, _id: "hashed" }` | Balance entre consultas de catálogo y distribución              |
| `product_reviews` | `{ product_id: "hashed" }`                         | Distribuye reseñas y evita concentración en productos populares |
| `user_behavior`   | `{ userId: "hashed", period: 1 }`                  | Distribuye usuarios y organiza eventos por periodo              |
| `search_logs`     | `{ created_at: 1, _id: "hashed" }`                 | Permite consultas temporales y distribución uniforme            |
| `recommendations` | `{ user_id: "hashed" }`                            | Optimiza recomendaciones por usuario                            |

### Configuración teórica de replica set

Se propone un replica set de tres nodos en diferentes zonas de disponibilidad:

| Nodo          | Rol       | Zona | Función                                      |
| ------------- | --------- | ---- | -------------------------------------------- |
| `mongo-rs-01` | Primary   | AZ-1 | Recibe escrituras                            |
| `mongo-rs-02` | Secondary | AZ-2 | Replica datos y atiende lecturas no críticas |
| `mongo-rs-03` | Secondary | AZ-3 | Replica datos y permite failover             |

Esta configuración permite alta disponibilidad. Si el nodo Primary falla, los nodos Secondary pueden elegir automáticamente un nuevo Primary.

No se recomienda utilizar Arbiter porque no almacena datos. Para Ecommify es preferible contar con tres nodos completos con datos replicados.

### Consideraciones de latencia y topología

La topología propuesta considera despliegue multi-AZ dentro de una misma región cloud. Esto permite reducir latencia entre nodos y mantener tolerancia a fallos.

Las escrituras críticas se dirigen al Primary. Las lecturas analíticas y consultas no críticas pueden dirigirse a Secondary para reducir carga sobre el nodo principal.

### Estrategias de Read Preference y Write Concern

| Operación                    | Colección         | Read Preference      | Write Concern | Justificación                      |
| ---------------------------- | ----------------- | -------------------- | ------------- | ---------------------------------- |
| Consulta general de catálogo | `product_catalog` | `secondaryPreferred` | No aplica     | Reduce carga del Primary           |
| Detalle de producto          | `product_catalog` | `secondaryPreferred` | No aplica     | Tolera una pequeña demora          |
| Creación de producto         | `product_catalog` | `primary`            | `majority`    | Requiere durabilidad               |
| Actualización de precio      | `product_catalog` | `primary`            | `majority`    | Dato sensible para negocio         |
| Actualización de métricas    | `product_catalog` | `secondaryPreferred` | `w:1`         | Métricas reprocesables             |
| Registro de reseña           | `product_reviews` | `primary`            | `majority`    | Información visible para usuarios  |
| Consulta de reseñas          | `product_reviews` | `secondaryPreferred` | No aplica     | Tolera consistencia eventual       |
| Evento de navegación         | `user_behavior`   | No aplica            | `w:1`         | Evento masivo y reprocesable       |
| Analítica de comportamiento  | `user_behavior`   | `secondary`          | No aplica     | No requiere consistencia inmediata |
| Recomendaciones              | `recommendations` | `secondary`          | `w:1`         | Puede recalcularse                 |
| Logs de búsqueda             | `search_logs`     | `secondary`          | `w:1`         | Dato analítico de alto volumen     |

### Consistencia eventual

La consistencia eventual es aceptable para recomendaciones, navegación, logs de búsqueda y métricas aproximadas. Sin embargo, no se recomienda para operaciones sensibles como actualización de precios, pagos, órdenes o inventario.

Para mitigar riesgos se propone:

* Leer desde Primary en operaciones críticas.
* Usar `writeConcern: majority` en cambios importantes.
* Aplicar causal consistency cuando una lectura dependa de una escritura previa.
* Monitorear `replication lag`.
* Mantener pagos, órdenes e inventario en PostgreSQL.


## Monitoreo de rendimiento

El monitoreo de rendimiento se realizó combinando herramientas de MongoDB Atlas y análisis desde el notebook.

Se utilizaron las siguientes fuentes de información:

- MongoDB Atlas Metrics.
- MongoDB Atlas Performance Advisor.
- Query Profiler / Query Insights.
- `.explain("executionStats")`.
- `$indexStats`.

---

### MongoDB Atlas Performance Advisor

Se revisó Performance Advisor para identificar recomendaciones automáticas de índices. Esta herramienta permite detectar consultas que podrían beneficiarse de nuevos índices o de ajustes en los índices existentes.

En esta actividad, las recomendaciones de Performance Advisor se contrastaron con los índices implementados manualmente:

- Índices compuestos ESR en `product_catalog`.
- Índices parciales en `product_catalog` y `product_reviews`.
- Índices para `$lookup` entre `product_catalog` y `product_reviews`.
- Índices analíticos en `user_behavior`.
- Índices geográficos en `sellers`.

Si Performance Advisor no muestra recomendaciones adicionales, esto puede interpretarse como una señal de que las consultas evaluadas ya cuentan con índices adecuados o que el volumen de carga del cluster Free Tier no fue suficiente para generar recomendaciones automáticas.

---

### Slow query log y análisis de consultas

Se revisó el profiler de consultas en MongoDB Atlas para identificar operaciones lentas o consultas con alto número de documentos examinados.

Debido a las limitaciones del cluster Free Tier, el análisis se complementó con `.explain("executionStats")`, lo que permitió revisar:

| Métrica | Descripción |
|---|---|
| `nReturned` | Cantidad de documentos retornados |
| `totalDocsExamined` | Cantidad de documentos examinados |
| `totalKeysExamined` | Cantidad de claves de índice examinadas |
| `executionTimeMillis` | Tiempo de ejecución de la consulta |
| `docsPerReturned` | Relación entre documentos examinados y retornados |

Este análisis permitió identificar consultas eficientes y consultas con baja selectividad.

---

### Estadísticas de uso de índices

Se utilizó `$indexStats` para revisar el número de accesos a los índices creados.

Ejemplo:

```python
list(product_catalog.aggregate([
    {
        "$indexStats": {}
    }
]))