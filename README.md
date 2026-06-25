# Análisis de Datos de Uber | Proyecto de Ingeniería de Datos End-to-End

> Título original: **Uber Data Analytics | End-To-End Data Engineering Project**  
> Traducción: **Análisis de Datos de Uber | Proyecto de Ingeniería de Datos de Principio a Fin**

Este proyecto implementa un flujo de ingeniería de datos usando un dataset de viajes tipo Uber/taxi. El objetivo es tomar un archivo CSV crudo, transformarlo con Python, organizarlo en un modelo dimensional con tabla de hechos y tablas de dimensiones, y generar una tabla final lista para análisis o dashboard.

El proyecto original trabaja con Google Cloud Platform, Mage, BigQuery y Looker Studio. Esta versión también puede ejecutarse de forma local con Jupyter Notebook para probar y entender todo el pipeline sin necesidad de usar la nube.

---

## 1. ¿Qué es este proyecto?

Este proyecto muestra un proceso completo de ingeniería de datos aplicado a datos de viajes. A partir de un archivo `uber_data.csv`, se realiza lo siguiente:

1. Se carga el dataset.
2. Se limpian y preparan los datos.
3. Se convierten columnas de fecha a formato correcto.
4. Se crea un identificador único para cada viaje (`trip_id`).
5. Se construyen tablas dimensionales.
6. Se construye una tabla de hechos (`fact_table`).
7. Se crea una tabla analítica final (`tbl_analytics`).
8. Se generan archivos CSV finales en la carpeta `output/`.

En términos simples, el proyecto convierte un archivo plano en una estructura más organizada para análisis de datos.

---

## 2. Arquitectura del proyecto

La arquitectura original del proyecto es la siguiente:

![Architecture](architecture.jpg)

Flujo original propuesto:

```text
CSV / Raw Data
     ↓
Google Cloud Storage
     ↓
Mage Data Pipeline en Compute Engine
     ↓
BigQuery
     ↓
Looker Studio
```

Flujo local implementado para pruebas:

```text
data/uber_data.csv
     ↓
Jupyter Notebook + Python + pandas
     ↓
Tablas dimensionales
     ↓
fact_table
     ↓
tbl_analytics
     ↓
Archivos CSV en output/
```

La parte local permite probar la lógica principal del proyecto sin depender de Google Cloud.

---

## 3. Tecnologías utilizadas

### Ejecución local

- Python
- pandas
- Jupyter Notebook
- CSV
- PowerShell / Windows 10

### Versión en la nube, opcional

- Google Cloud Storage
- Google Compute Engine
- Mage AI
- BigQuery
- Looker Studio

La versión en la nube replica el flujo completo del video original. Sin embargo, para comprender y probar la lógica del proyecto, la ejecución local es suficiente.

---

## 4. Estructura del proyecto

```text
uber-etl-pipeline-data-engineering-project-main/
│
├── data/
│   └── uber_data.csv
│
├── mage-files/
│   ├── extract.py
│   ├── transform.py
│   └── load.py
│
├── output/
│   ├── datetime_dim.csv
│   ├── passenger_count_dim.csv
│   ├── trip_distance_dim.csv
│   ├── rate_code_dim.csv
│   ├── pickup_location_dim.csv
│   ├── dropoff_location_dim.csv
│   ├── payment_type_dim.csv
│   ├── fact_table.csv
│   └── tbl_analytics.csv
│
├── Uber Data Pipeline (Fixed Version).ipynb
├── Uber Data Pipeline (Video Version).ipynb
├── analytics_query.sql
├── architecture.jpg
├── data_model.jpeg
├── commands.txt
├── requirements.txt
└── README.md
```

Nota: la carpeta `output/` se genera al ejecutar el notebook. No es obligatorio subirla al repositorio, porque sus archivos pueden volver a generarse.

---

## 5. Dataset utilizado

El dataset usado se encuentra en:

```text
data/uber_data.csv
```

Contiene registros de viajes con columnas como:

- `VendorID`
- `tpep_pickup_datetime`
- `tpep_dropoff_datetime`
- `passenger_count`
- `trip_distance`
- `pickup_longitude`
- `pickup_latitude`
- `RatecodeID`
- `payment_type`
- `fare_amount`
- `tip_amount`
- `total_amount`

Este dataset permite analizar viajes, distancias, tipos de pago, tarifas, propinas e ingresos.

---

## 6. Modelo de datos

El proyecto convierte el archivo CSV original en un modelo dimensional.

![Data Model](data_model.jpeg)

El modelo se compone de:

```text
fact_table
     ↓
datetime_dim
passenger_count_dim
trip_distance_dim
rate_code_dim
pickup_location_dim
dropoff_location_dim
payment_type_dim
```

La tabla central es `fact_table`, y alrededor se encuentran las tablas de dimensiones.

---

## 7. ¿Qué significa cada tabla?

### `datetime_dim`

Tabla de dimensión de fechas y horas.

Contiene información derivada de:

- `tpep_pickup_datetime`
- `tpep_dropoff_datetime`

Campos generados:

- hora de recojo
- día de recojo
- mes de recojo
- año de recojo
- día de la semana
- hora de llegada
- día de llegada
- mes de llegada
- año de llegada

Sirve para analizar los viajes por tiempo.

---

### `passenger_count_dim`

Tabla de dimensión de pasajeros.

Contiene:

- `passenger_count_id`
- `passenger_count`

Sirve para analizar viajes según la cantidad de pasajeros.

---

### `trip_distance_dim`

Tabla de dimensión de distancia.

Contiene:

- `trip_distance_id`
- `trip_distance`

Sirve para analizar la distancia recorrida en los viajes.

---

### `rate_code_dim`

Tabla de dimensión de tipo de tarifa.

Contiene:

- `rate_code_id`
- `RatecodeID`
- `rate_code_name`

Ejemplos de valores:

- Standard rate
- JFK
- Newark
- Negotiated fare
- Group ride

Sirve para analizar los viajes según el tipo de tarifa aplicada.

---

### `pickup_location_dim`

Tabla de dimensión de ubicación de recojo.

Contiene:

- `pickup_location_id`
- `pickup_latitude`
- `pickup_longitude`

Sirve para analizar desde dónde inician los viajes.

---

### `dropoff_location_dim`

Tabla de dimensión de ubicación de destino.

Contiene:

- `dropoff_location_id`
- `dropoff_latitude`
- `dropoff_longitude`

Sirve para analizar dónde terminan los viajes.

---

### `payment_type_dim`

Tabla de dimensión de tipo de pago.

Contiene:

- `payment_type_id`
- `payment_type`
- `payment_type_name`

Ejemplos:

- Credit card
- Cash
- No charge
- Dispute

Sirve para analizar ingresos, propinas y viajes según el método de pago.

---

### `fact_table`

Tabla de hechos.

Contiene las métricas principales del viaje y las llaves que conectan con las dimensiones.

Campos principales:

- `trip_id`
- `VendorID`
- `datetime_id`
- `passenger_count_id`
- `trip_distance_id`
- `rate_code_id`
- `pickup_location_id`
- `dropoff_location_id`
- `payment_type_id`
- `fare_amount`
- `extra`
- `mta_tax`
- `tip_amount`
- `tolls_amount`
- `improvement_surcharge`
- `total_amount`

Sirve como tabla central del modelo dimensional.

---

### `tbl_analytics`

Tabla analítica final.

Esta tabla une `fact_table` con todas las dimensiones para obtener una tabla lista para análisis.

Es el archivo más importante para analizar los datos, crear gráficos o construir dashboards.

Ruta generada:

```text
output/tbl_analytics.csv
```

---

## 8. Instalación y ejecución local

### Paso 1: abrir PowerShell en la carpeta del proyecto

```powershell
cd "F:\Upeu-2026\Mineria de datos\Focus On Analytics With StackOverflow Data\uber-etl-pipeline-data-engineering-project-main"
```

Si estás usando otra ruta, reemplaza el comando por la ubicación real del proyecto.

---

### Paso 2: crear el entorno virtual

```powershell
py -m venv .venv
```

---

### Paso 3: activar el entorno virtual

```powershell
.\.venv\Scripts\activate
```

Si PowerShell bloquea la activación, ejecutar:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\activate
```

---

### Paso 4: instalar dependencias

```powershell
pip install -r requirements.txt
```

Si no existe `requirements.txt`, instalar manualmente:

```powershell
pip install pandas requests jupyter notebook ipykernel
```

---

### Paso 5: abrir Jupyter Notebook

```powershell
jupyter notebook
```

Luego abrir en el navegador el archivo:

```text
Uber Data Pipeline (Fixed Version).ipynb
```

---

### Paso 6: ejecutar el notebook

En Jupyter, seleccionar:

```text
Kernel → Restart Kernel and Run All Cells
```

o ejecutar las celdas una por una desde el inicio.

---

## 9. Notebook recomendado

El notebook recomendado es:

```text
Uber Data Pipeline (Fixed Version).ipynb
```

Este notebook contiene la versión corregida del pipeline, incluyendo la creación de `trip_id`, que permite relacionar correctamente las tablas.

El notebook:

1. Lee el archivo local `data/uber_data.csv`.
2. Convierte fechas.
3. Crea dimensiones.
4. Crea la tabla de hechos.
5. Crea la tabla analítica final.
6. Exporta resultados a la carpeta `output/`.

---

## 10. Archivos generados

Al ejecutar correctamente el notebook, se genera la carpeta:

```text
output/
```

Con los siguientes archivos:

```text
datetime_dim.csv
passenger_count_dim.csv
trip_distance_dim.csv
rate_code_dim.csv
pickup_location_dim.csv
dropoff_location_dim.csv
payment_type_dim.csv
fact_table.csv
tbl_analytics.csv
```

El archivo principal para análisis es:

```text
output/tbl_analytics.csv
```

---

## 11. Validación esperada

Al ejecutar el notebook, se espera obtener:

```text
Filas y columnas del dataset original: (100000, 19)
fact_table: 100000 filas
tbl_analytics: 100000 filas
```

Si se generan los archivos en `output/`, entonces el pipeline local fue ejecutado correctamente.

---

## 12. Consultas y análisis realizados

Con la tabla `tbl_analytics`, se pueden responder preguntas como:

- ¿Qué tipo de pago genera más ingresos?
- ¿Qué tipo de pago tiene mayor propina promedio?
- ¿En qué horas se realizan más viajes?
- ¿Qué tipo de tarifa genera más ingresos?
- ¿Cuál es la distancia promedio de los viajes?
- ¿Cuál es el monto promedio por viaje?

Ejemplos de análisis:

```text
Ingresos por tipo de pago
Viajes por hora del día
Ingresos por tipo de tarifa
Métricas generales del dataset
```

---

## 13. Parte de nube

La parte de nube es opcional para esta versión local.

En el video original se utiliza Google Cloud Platform con:

```text
Google Cloud Storage → Compute Engine → Mage → BigQuery → Looker Studio
```

Esta parte permite desplegar el pipeline de una forma más profesional. Sin embargo, no es obligatoria para probar la lógica del proyecto.

Si se desea replicar completamente el video, se deben realizar estos pasos:

1. Crear un proyecto en Google Cloud.
2. Crear un bucket en Cloud Storage.
3. Subir `uber_data.csv`.
4. Crear una instancia en Compute Engine.
5. Instalar Mage.
6. Crear un pipeline con bloques de extracción, transformación y carga.
7. Crear un dataset en BigQuery.
8. Cargar las tablas a BigQuery.
9. Ejecutar `analytics_query.sql`.
10. Crear un dashboard en Looker Studio.

Los comandos base para la VM se encuentran en:

```text
commands.txt
```

Los scripts para Mage se encuentran en:

```text
mage-files/
```

---

## 14. Recomendaciones para GitHub

No se debe subir el entorno virtual `.venv/` al repositorio.

También se recomienda no subir archivos temporales de Jupyter:

```text
.ipynb_checkpoints/
```

El archivo `.gitignore` debería incluir:

```gitignore
.venv/
.ipynb_checkpoints/
__pycache__/
*.pyc
output/
.env
*.json
```

Si se desea conservar evidencia de resultados, se puede subir una muestra pequeña o capturas, pero la carpeta `output/` puede regenerarse ejecutando el notebook.

---

## 15. Conclusión

Este proyecto demuestra un flujo de ingeniería de datos de principio a fin. A partir de un dataset de viajes, se construye un pipeline local que transforma datos crudos en un modelo dimensional y luego en una tabla analítica lista para análisis.

La versión local permite entender y probar el proyecto de forma completa en Jupyter Notebook. La versión en la nube, usando GCP, Mage, BigQuery y Looker Studio, queda como una extensión opcional para replicar el flujo profesional mostrado en el video original.
