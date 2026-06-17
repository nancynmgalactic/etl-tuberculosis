# 🦠 ETL: Tuberculosis Investment Analytics

Pipeline ETL completo para análisis de inversión en salud pública, enfocado en datos globales de Tuberculosis (TB) en Asia, África y América (2000–2024).

---

## ¿Qué hace este proyecto?

Este notebook implementa un pipeline **ETL (Extract, Transform, Load)** que:

1. **Extrae** datos de tuberculosis global (Kaggle / datos sintéticos basados en estadísticas de la OMS)
2. **Transforma** los datos calculando métricas clave para inversionistas en salud
3. **Carga** las tablas en una base de datos PostgreSQL en AWS RDS
4. **Visualiza** los resultados en un dashboard interactivo con Plotly

---

## 🗂️ Estructura del pipeline

| Paso | Descripción |
|------|-------------|
| 0 | Configuración de conexión (SQLite local o AWS Aurora/RDS) |
| 1 | Extracción de datos desde Kaggle o generación sintética |
| 2 | Exploración rápida del dataset |
| 3 | Transformación y cálculo de métricas |
| 4 | Modelo dimensional (esquema en estrella) |
| 5 | Carga a la base de datos |
| 6 | Validación con consultas SQL |
| 7 | Exportación a Excel |
| 8 | Dashboard HTML interactivo |

---

## 🗄️ Modelo de datos (esquema en estrella)

```
dim_tiempo ──┐
             ├──► hecho_tb
dim_pais   ──┘
```

### `dim_tiempo`
Dimensión de tiempo con un registro por año.
| Columna | Descripción |
|---------|-------------|
| id_tiempo | Llave primaria |
| año | Año del registro |

### `dim_pais`
Dimensión geográfica con un registro por país.
| Columna | Descripción |
|---------|-------------|
| id_pais | Llave primaria |
| pais | Nombre del país |
| continente | Continente |
| nivel_ingreso | Clasificación del Banco Mundial |
| nivel_pobreza | Clasificado por PIB per cápita |
| poblacion | Población total |
| gdp_per_capita_usd | PIB per cápita en USD |

### `hecho_tb`
Tabla de hechos con métricas por país y año.
| Columna | Descripción |
|---------|-------------|
| id_registro | Llave primaria |
| id_tiempo | FK → dim_tiempo |
| id_pais | FK → dim_pais |
| casos | Casos de TB registrados |
| muertes | Muertes por TB |
| incidencia_100k | Tasa de incidencia por 100,000 habitantes |
| tasa_letalidad_pct | % de casos que resultaron en muerte |
| perdida_economica_millones | Estimado en millones USD (90 días × $8/día) |
| costo_tratamiento_millones | Estimado en millones USD (~$350 por caso) |
| roi_potencial | Pérdida evitada ÷ costo de tratamiento |

---

## 📊 Resultados del dashboard

### Hallazgos principales (datos históricos 2000–2024)

- **60.3 millones** de casos de TB registrados en el período analizado
- **$43,419 millones USD** en pérdida económica estimada
- **ROI promedio de 2.1x** — por cada dólar invertido en tratamiento se evitan ~2.1 dólares en pérdidas económicas

### Top países por ROI potencial
Nigeria, Brasil, Sudáfrica, Indonesia y Bangladesh lideran el ranking. Todos presentan un ROI ~2x, lo que indica que invertir en tratamiento de TB en estos países es económicamente eficiente para los sistemas de salud.

### Pérdida económica por continente
África lidera con ~$18,000M USD en pérdidas, seguida de cerca por América del Norte (~$17,000M USD). Sudamérica y Asia muestran pérdidas menores (~$4,000M USD cada una), aunque con alta densidad de casos.

### Tendencia de casos por año (2000–2024)
Los casos de TB muestran variación entre 2M y 3M anuales, sin una tendencia de reducción clara. Los picos visibles en ciertos años pueden estar asociados a crisis sanitarias o cambios en los sistemas de reporte.

### Pérdida económica por año
La pérdida económica se mantiene relativamente estable entre $1,500M y $2,000M USD anuales, lo que refleja que el impacto de la TB es un problema crónico y persistente, no estacional.

---

## ⚙️ Configuración

### Requisitos
```bash
pip install pandas numpy sqlalchemy psycopg2-binary openpyxl plotly kagglehub
```

### Base de datos
El notebook soporta dos modos:
- **SQLite** (pruebas locales): `USE_SQLITE = True` → genera `tb_etl.db`
- **AWS RDS PostgreSQL** (producción): `USE_SQLITE = False` + completar `AWS_CONFIG`

### Conexión desde DBeaver
- Host: tu endpoint de AWS RDS
- Puerto: `5432`
- Base de datos: `db-tuberculosis`
- Schema: `public`

---

## 📁 Archivos generados

| Archivo | Descripción |
|---------|-------------|
| `reporte_tuberculosis.xlsx` | Reporte con 4 hojas: resumen, top países, por continente, tendencia anual |
| `dashboard_tuberculosis.html` | Dashboard interactivo, se abre en cualquier navegador |

---

## 🛠️ Tecnologías utilizadas

- **Python** (pandas, numpy, sqlalchemy, plotly)
- **PostgreSQL** en AWS Aurora/RDS
- **Jupyter Notebook** / VS Code
- **DBeaver** para exploración de la base de datos
- **GitHub** para control de versiones

---


