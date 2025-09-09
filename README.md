# 📊 Proyecto Académico – Análisis y Preparación de Datos Abiertos de Colombia

Este proyecto forma parte del proceso académico de análisis de datos, en el cual se trabajó con un dataset proveniente del portal **Datos Abiertos Colombia (datos.gov.co)**.  
El enfoque principal consistió en aplicar la metodología **CRISP-DM**, abarcando las fases de **comprensión y preparación de datos**.  

---

## 🎯 Objetivos  

- Recopilar datos públicos de **activos de la información** desde datos.gov.co.  
- Realizar un **análisis exploratorio** para conocer la estructura y calidad del dataset.  
- Identificar y manejar **valores nulos** y tipos de datos inconsistentes.  
- Generar un dataset preparado para futuros procesos de modelado y visualización.  

---

## 📂 Dataset  

- **Fuente:** Portal Datos Abiertos Colombia.  
- **URL:** [Activos de la Información](https://www.datos.gov.co/api/views/kekd-7v7h/rows.csv?accessType=DOWNLOAD)  
- **Características:**  
  - Datos categóricos, numéricos y de texto.  
  - Contiene información relacionada con activos de información de entidades públicas.  

---

## ⚙️ Proceso  

### 1️⃣ Recopilación de Datos Iniciales  

Se importó el dataset en Python mediante Pandas:  

```python
import pandas as pd

url = "https://www.datos.gov.co/api/views/kekd-7v7h/rows.csv?accessType=DOWNLOAD"
df = pd.read_csv(url)
df.head()
2️⃣ Análisis inicial del DataFrame
Se revisaron las características del dataset:

python
Copiar código
df.info()
📌 Explicación:

Se identificaron los tipos de datos (numéricos, categóricos y texto).

Se detectaron valores faltantes en algunas columnas.

3️⃣ Descripción de los datos
Se aplicaron métodos estadísticos y exploratorios para conocer mejor las variables disponibles, lo cual permitió preparar el dataset para fases posteriores.

📈 Resultados
Se obtuvo un dataset estructurado y depurado como base para análisis más profundos.

Se generaron estadísticas descriptivas que facilitaron la comprensión inicial de los datos.

Se sentaron las bases para aplicar técnicas de modelado y visualización en etapas posteriores.

🚀 Tecnologías utilizadas
Lenguaje: Python

Librerías: Pandas

Metodología: CRISP-DM
