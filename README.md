# TFM · IA para el análisis y la predicción de partes de conservación de carreteras en Álava

Código experimental asociado al Trabajo Fin de Máster **«Aplicación de técnicas de Inteligencia Artificial para el análisis y predicción en la conservación de carreteras de Álava»** (Máster Universitario en Inteligencia Artificial, UNIR).

El proyecto estudia la aparición mensual de partes de conservación en 341 unidades de carretera y cuatro categorías: señalización vertical, barreras de seguridad, reparación de pavimentos y balizamiento. Compara métodos de referencia históricos con Random Forest, XGBoost, MLP y redes recurrentes GRU y LSTM. Incluye ingeniería de características, experimentos de selección de variables, evaluación temporal y una simulación de priorización.

## Contenido

| Cuaderno | Etapa del estudio |
| --- | --- |
| `EDA-TFM.ipynb` | Análisis exploratorio de los partes y del catálogo de carreteras. |
| `02_Preparacion_Dataset.ipynb` | Preparación de observaciones carretera-mes, objetivos binarios y variables predictoras. |
| `03_Modelos_IA.ipynb` | Baselines, Random Forest, XGBoost, MLP y exploración con K-Means/PCA. |
| `04_Ampliacion_Balanceo.ipynb` | Histórico ampliado, submuestreo y redes GRU/LSTM. |
| `05_Seleccion_Variables.ipynb` | Información mutua y estudios de ablación de características. |
| `06_Evaluacion_Final_Priorizacion.ipynb` | Selección final, evaluación de 2025, rankings y cartografía orientativa. |

## Datos y confidencialidad

**Este repositorio no incluye archivos con registros reales ni conjuntos de datos procesados de Alcón.** Los archivos originales y los datasets de entrenamiento y evaluación no se distribuyen públicamente. El código y su documentación pueden contener referencias a variables y resultados estadísticos agregados ya descritos en la memoria del TFM. Asimismo, esta versión de los cuadernos se ha preparado **sin salidas de ejecución**, por lo que tampoco incluye tablas, muestras de registros, mapas ni visualizaciones generadas a partir de esos datos.

El código se ofrece para inspeccionar la metodología. **No es ejecutable de principio a fin sin las fuentes privadas correspondientes.** No se incluye un dataset ficticio ni se atribuyen a datos públicos los resultados de la memoria.

## Organización de los datos (entorno autorizado)

Los cuadernos están preparados para ejecutarse en **Google Colab**, montando Google Drive. La ruta base del proyecto en esta edición pública es:

```text
/content/drive/MyDrive/TFM_Alava/
```

La estructura de entrada que esperan los cuadernos es, entre otros archivos generados durante el procesamiento:

```text
TFM_Alava/
├── EDA-TFM.ipynb
├── 02_Preparacion_Dataset.ipynb
├── 03_Modelos_IA.ipynb
├── 04_Ampliacion_Balanceo.ipynb
├── 05_Seleccion_Variables.ipynb
├── 06_Evaluacion_Final_Priorizacion.ipynb
├── Partes Alcon.csv                  # Privado: NO incluir en GitHub
├── Carreteras alcon.csv              # Privado: NO incluir en GitHub
├── Partes Alcon 2019-2021.csv        # Privado: NO incluir en GitHub
├── datos_procesados/                 # Privado: creado en las fases iniciales
├── resultados_tfm/                  # Privado: generado por los experimentos
└── cartografia/                     # Material geográfico, no incluido en este repositorio
```

La fase final de cartografía también puede requerir un archivo geográfico del CNIG en la carpeta de trabajo, según el procedimiento mostrado en el cuaderno 06. El orden de ejecución previsto es EDA → 02 → 03 → 04 → 05 → 06, teniendo en cuenta las dependencias entre resultados intermedios.

Para trabajar con una copia del código debe utilizarse un entorno con los permisos adecuados y proporcionar los archivos originales o una adaptación propia **con el mismo esquema esperado**.

## Dependencias principales

Se utiliza Python 3 con las bibliotecas de `requirements.txt`. En Google Colab, varias ya están instaladas; ciertas dependencias pueden requerir instalación adicional. La ejecución y los resultados pueden depender de las versiones de las bibliotecas. No se aporta un entorno de versiones cerrado.

```bash
pip install -r requirements.txt
```

## Alcance del piloto

- La variable objetivo refleja **la aparición registrada de al menos un parte** por categoría y unidad de carretera durante el mes objetivo; no el estado físico de la vía ni el número exacto de daños.
- La selección de configuraciones se realizó con validación temporal en 2024 y la evaluación final con un conjunto independiente de 2025.
- La representación cartográfica es **orientativa**: el enlace con la red vial se efectúa por código general de carretera, no por punto kilométrico exacto.

## Autoría

Trabajo Fin de Máster de David Franco Cid (UNIR).

## Publicación

Esta versión se ha preparado para revisar y compartir el **código sin resultados ni datos históricos**. Antes de activar la visibilidad pública de este repositorio, corresponde verificar la autorización de difusión del código y revisar que ningún archivo adicional contiene información confidencial.
