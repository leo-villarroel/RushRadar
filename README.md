# RushRadar

Análisis y pronóstico de demanda para **21 restaurantes en París** que operan con el POS Tiller (octubre 2015 – febrero 2020). Mediante ingeniería de menú, SQL en BigQuery y **LightGBM Cuantílico (P10 / P50 / P90)**, el proyecto estima cuándo ocurren los picos de afluencia, cuánto preparar de cada producto clave y cuántos mozos asignar de forma escalonada por hora, reduciendo el error de pronóstico en **22,7 pp de WAPE** en salón frente al mapa de calor histórico y en **9,4 %–10,6 % de MAE** en stock frente a la media móvil de 4 semanas.

![BigQuery](https://img.shields.io/badge/BigQuery-SQL-4285F4?logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![LightGBM](https://img.shields.io/badge/Model-LightGBM-02569B)
![statsmodels](https://img.shields.io/badge/GLM-statsmodels-1F4E78)
![scikit-learn](https://img.shields.io/badge/ML-scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/Data-pandas-150458?logo=pandas&logoColor=white)
![Looker Studio](https://img.shields.io/badge/BI-Looker%20Studio-4285F4?logo=looker&logoColor=white)

---

## Vista previa

**Dashboard interactivo (insights adicionales y exploración por local):** [Abrir reporte en Looker Studio](https://datastudio.google.com/reporting/44538715-8475-45eb-b6f2-6ce7ed5e9582/page/p_xvevrwfq9d)
<img width="543" height="398" alt="dashboard_overview" src="https://github.com/user-attachments/assets/c4a086f4-6af9-4890-a2e9-0e64781432d7" />

<img width="1920" height="1080" alt="H3" src="https://github.com/user-attachments/assets/7e50d633-c8d9-42af-a26e-174009829802" />

<img width="1389" height="737" alt="image" src="https://github.com/user-attachments/assets/9b845d09-fbe6-4e06-af24-37d3cec3ba45" />

---

## Problema de negocio y preguntas

Los restaurantes que usan Tiller carecen de una herramienta para anticipar sus picos y valles de demanda: planifican turnos y *mise en place* por intuición o costumbre. Esto provoca falta o exceso de personal, quiebres de stock o merma, y cartas con referencias de baja rotación.

**Pregunta principal:** ¿Cuándo ocurren los picos de demanda de cada restaurante, dentro de su horario real de apertura, y cómo varían según la hora, el día de la semana y la temporada?

**Preguntas derivadas:**
1. ¿Qué productos sostienen la facturación y cuáles conviene revisar o retirar de la carta?
2. ¿Cuánto preparar de los productos clave (y por categoría en salón) cada día y turno?
3. ¿Cuántos mozos asignar por turno en locales de salón y desde qué hora conviene que entre cada uno?
4. ¿Qué días, franjas y zonas de París facturan más y menos?

---

## Datos

Los datos provienen del sistema POS **Tiller** (París) e incluyen **21 locales**: **12 de salón**, **3 híbridos** y **6 take-away**. El histórico transaccional abarca del **2015-10-22 al 2020-02-29** (corte previo a la pandemia en Francia); `dim_calendar` se extiende hasta el **2020-12-31** para proyecciones.

* **Tablas fuente en BigQuery (`mi_proyecto.tiller`):** `order_data`, `order_line`, `payment_data`, `store_data`.
* **Volumen total de órdenes limpias:** `[PENDIENTE: nº exacto de órdenes válidas]` | **Catálogo:** más de 400 productos únicos (`5,455` combinaciones tienda-producto).

### Marts analíticos y dimensiones (`data/*.parquet`, 5,1 MB total)

| Tabla | Granularidad | Filas | Tamaño | Uso principal |
| :--- | :--- | ---: | ---: | :--- |
| `mart_store_hour` | Tienda × día operativo × hora (incluye horas abiertas con 0) | 113,097 | 0,80 MB | Curva horaria y modelo H1 (mozos) |
| `mart_store_shift` | Tienda × día operativo × turno (`service_period`) | 35,219 | 0,48 MB | Turnos, picos (`peak_hour_covers`/`orders`) y H3 |
| `mart_store_product` | Tienda × producto (histórico acumulado) | 5,455 | 0,26 MB | Clasificación ABC, *menu engineering* y ciclo de vida |
| `mart_store_product_day` | Tienda × día × turno × producto | 568,425 | 3,42 MB | Pronóstico diario de stock H2 |
| `dim_calendar` | Fecha (`2015-01-01` a `2020-12-31`) | 2,192 | 0,02 MB | Feriados fijos, temporada y `strike_flag` |
| `dim_store_schedule` | Tienda × día semana × hora habitual | 1,783 | 0,01 MB | Distinción entre ceros reales y cierres |

---

## Metodología

```mermaid
flowchart LR
    A[BigQuery: tablas crudas Tiller] --> B[Limpieza SQL<br/>Europe/Paris · Corte 04:00 · Sin CONSIGNE]
    B --> C[Marts + Dims<br/>Exportados a data/*.parquet]
    C --> D[Looker Studio<br/>Exploración e insights]
    C --> E[Python / LightGBM Cuantílico<br/>Validación rolling origin]
    E --> F[H1: Dotación 2 Tiers<br/>H2: Plan de stock 7d · H3: Riesgo turno]
