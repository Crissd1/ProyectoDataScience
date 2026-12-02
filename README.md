# Análisis de egresos hospitalarios por patologías mamarias en Chile

**Proyecto semestral de Data Science · Grupo 6**  
Universidad Diego Portales (UDP) · Segundo semestre de 2026

## 1. Descripción del proyecto

Este proyecto estudia la relación entre las características sociodemográficas, territoriales y administrativas de los egresos hospitalarios de mujeres por patologías mamarias en Chile durante 2025 y su clasificación como oncológicos o no oncológicos.

Utilizamos los registros de egresos hospitalarios del Departamento de Estadísticas e Información de Salud (DEIS) y tres fuentes demográficas del Instituto Nacional de Estadísticas (INE). El trabajo combina análisis estadístico, modelos de clasificación supervisada y un dashboard interactivo para presentar los resultados.

### Pregunta de investigación

¿Se asocian la edad, el territorio, la previsión de salud y otras características sociodemográficas con que un egreso por las patologías mamarias seleccionadas sea oncológico en lugar de no oncológico? ¿Se mantienen estas asociaciones después de controlar la edad?

### Objetivo general

Determinar y cuantificar la asociación entre las características de los egresos hospitalarios y su carácter oncológico, evaluando cuánto aporta cada grupo de variables al modelo y considerando la composición demográfica de las regiones.

### Objetivos específicos

- Analizar la relación entre la edad y la clasificación del egreso.
- Evaluar el aporte de la previsión, la pertenencia al SNSS, la región, la etnia y la nacionalidad, controlando las demás variables.
- Comparar modelos de clasificación y seleccionar uno que combine un buen rendimiento con facilidad de interpretación.
- Incorporar información del INE para calcular tasas regionales por población femenina y comparar las regiones considerando su estructura etaria.
- Comunicar los resultados y las limitaciones del estudio mediante visualizaciones y un dashboard interactivo.

**Alcance:** la unidad de análisis es un egreso hospitalario, no una paciente única. El modelo distingue las dos clases dentro del conjunto de diagnósticos seleccionados; no estima el riesgo individual de desarrollar cáncer de mama ni realiza diagnósticos clínicos.

## 2. Fuentes de datos

| Fuente | Período / base | Uso en el proyecto | Nombre del archivo utilizado |
| --- | --- | --- | --- |
| [DEIS – Ministerio de Salud](https://deis.minsal.cl/) | Egresos hospitalarios 2025 | Datos principales y variable objetivo | `egresos_2025.csv` |
| [INE – Estimaciones y proyecciones comunales](https://www.ine.gob.cl/) | 2002–2035, base 2017 | Población comunal, composición etaria y análisis de sensibilidad | `INE_Comunal_Base2017.xlsx` |
| [INE – Estimaciones y proyecciones regionales](https://www.ine.gob.cl/) | 2002–2050, base 2024 | Población femenina regional y tasas por edad | `INE_Regional_Base2024.xlsx` |
| [INE – Tabulados de indicadores demográficos](https://www.ine.gob.cl/) | 2002–2050, base 2024 | Edad media, dependencia demográfica, fecundidad y esperanza de vida femenina | `INE_Tabulados_Base2024.xlsx` |

El archivo original del DEIS contiene 1.705.514 registros. Después de seleccionar los egresos femeninos con los diagnósticos principales de interés, el conjunto analizado contiene **16.127 egresos**.

| Clase (`TARGET`) | Diagnósticos CIE-10 | Egresos |
| --- | --- | ---: |
| 1 – Oncológico | C50, D05 | 10.866 |
| 0 – No oncológico | D24, N60–N64 | 5.261 |
| **Total** | | **16.127** |

Las seis variables originales utilizadas por el modelo final son `EDAD` (grupo etario), `PREV` (previsión de salud), `REGION` (región de residencia), `SNSS` (pertenencia del establecimiento al Sistema Nacional de Servicios de Salud), `ETNIA` y `NACION` (nacionalidad). El diagnóstico principal se utiliza para construir `TARGET`, no como variable de entrada del modelo.

La integración demográfica cubre 15.907 egresos de 297 comunas, equivalentes al 98,64 % del conjunto seleccionado. Las proyecciones regionales base 2024 son la referencia principal de las tasas; la base 2017 se utiliza también para comparar los resultados.

## 3. Metodología

El proyecto se organiza siguiendo el framework OSEMN:

| Etapa | Trabajo realizado |
| --- | --- |
| **Obtain** – Obtención | Descarga de los cuatro archivos de datos desde Google Drive. |
| **Scrub** – Preparación | Revisión de calidad, selección de diagnósticos, tratamiento de categorías, creación de la variable objetivo e integración de datos demográficos. |
| **Explore** – Exploración | Distribuciones, chi-cuadrado, V de Cramér, tasas regionales crudas y ajustadas por edad, y análisis de la composición poblacional. |
| **Model** – Modelamiento | Regresión Logística, Random Forest e Histogram Gradient Boosting; comparación con un clasificador trivial y un modelo que utiliza solo edad. |
| **iNterpret** – Interpretación | Odds ratios ajustados, análisis del aporte de variables, WoE, IV, importancia por permutación, Feature Importance, SHAP, KS y evaluación de las métricas según el umbral. |

Para el modelamiento se utiliza una partición estratificada de 80 % para entrenamiento (12.901 egresos) y 20 % para prueba (3.226 egresos), validación cruzada estratificada de cinco pliegues y semilla aleatoria 42. La selección del modelo y del umbral se realiza utilizando el conjunto de entrenamiento, reservando el conjunto de prueba para la evaluación final.

## 4. Resultados principales

### Comparación de modelos

| Modelo | ROC-AUC en validación cruzada | ROC-AUC en prueba |
| --- | ---: | ---: |
| Clasificador trivial | 0,5000 | 0,5000 |
| Regresión Logística (solo edad) | 0,7912 | 0,7923 |
| **Regresión Logística (C = 0,3)** | **0,8197** | **0,8251** |
| Random Forest | 0,8208 | 0,8311 |
| Histogram Gradient Boosting | 0,8211 | 0,8285 |

Se seleccionó la Regresión Logística por su facilidad de interpretación y porque su ROC-AUC en validación cruzada se encuentra a menos de 0,005 del mejor modelo evaluado. No es el modelo con el mayor ROC-AUC en prueba, pero cumple el criterio de selección establecido antes de dicha evaluación.

### Hallazgos

- **Edad:** es la variable que más información aporta. La previsión de salud ocupa el segundo lugar según IV, importancia por permutación, Feature Importance y SHAP.
- **Previsión:** la asociación se mantiene después de controlar las demás variables. Para ISAPRE respecto de FONASA, el odds ratio ajustado es 0,45 (IC 95 %: 0,39–0,50). Esto representa una asociación, no una relación causal.
- **Territorio:** Biobío presenta la mayor tasa regional ajustada por edad, con 147,89 egresos oncológicos por cada 100.000 mujeres.
- **Datos del INE:** permiten mejorar las comparaciones territoriales. En los siete experimentos realizados sobre una muestra común, las variables externas no produjeron una mejora importante del ROC-AUC.
- **Evaluación:** el modelo final obtiene un Brier Score de 0,1507 y un KS en prueba de 0,4865. Al utilizar el umbral seleccionado en validación cruzada (aproximadamente 0,6945), la Balanced Accuracy en prueba aumenta de 69,9 % a 74,0 %, mientras que el Recall disminuye de 93,0 % a 79,6 %. El rendimiento no es igual en todos los grupos etarios.

## 5. Dashboard interactivo

El dashboard presenta los resultados en cuatro secciones:

1. **Análisis territorial:** filtros de región, edad y previsión; distribución de egresos y tasas poblacionales cuando corresponde.
2. **Interpretación de variables:** V de Cramér, WoE, IV, importancia por permutación, Random Forest y SHAP.
3. **Machine Learning:** comparación de modelos, KS, curvas de métricas, matrices de confusión interactivas y sensibilidad por grupo etario.
4. **Metodología y conclusiones:** pregunta de investigación, etapas OSEMN, principales hallazgos, limitaciones y fuentes.

El notebook genera `Dashboard_Grupo6.html` mediante HTML, CSS y JavaScript, incorporando los gráficos y los datos agregados dentro del mismo archivo. Para utilizarlo localmente, basta con abrir el HTML en un navegador. No necesita un servidor ni una sesión activa de Colab. Los enlaces externos sí requieren internet.

## 6. Instalación y ejecución

### Requisitos

El proyecto fue desarrollado en Google Colab con Python 3. El entorno registrado en la última versión revisada del notebook utilizó Python 3.13.18. Se necesita conexión a internet para instalar bibliotecas y descargar las fuentes cuando no están disponibles localmente.

| Biblioteca | Versión registrada |
| --- | --- |
| numpy | 2.4.6 |
| pandas | 2.2.3 |
| scipy | 1.16.3 |
| statsmodels | 0.15.0 |
| scikit-learn | 1.6.1 |
| matplotlib | 3.10.0 |
| seaborn | 0.13.2 |
| openpyxl | 3.1.5 |
| gdown | 5.2.2 |
| shap | 0.54.1 |

Las versiones quedan registradas en `requirements.txt`, generado por la última celda del notebook. Estas corresponden al entorno registrado, no a una garantía de disponibilidad o compatibilidad en todas las instalaciones de Python.

### Ejecución en Google Colab (recomendada)

1. Descargar o clonar el repositorio:

   ```bash
   git clone https://github.com/Crissd1/ProyectoDataScience.git
   ```

   También se puede utilizar la opción **Code → Download ZIP** de GitHub, si se dispone de acceso al repositorio.

2. Abrir [Google Colab](https://colab.research.google.com/) y cargar el notebook `Proyecto_Data_Science.ipynb` desde el repositorio o desde el equipo.

3. Subir `requirements.txt` al almacenamiento de la sesión de Colab y, antes de la celda de importaciones, ejecutar:

   ```python
   %pip install -r /content/requirements.txt
   ```

   Si el entorno de Colab ya contiene las bibliotecas requeridas, verificar sus versiones antes de modificarlo. Si se solicita reiniciar la sesión después de instalar, hacerlo antes de continuar. El notebook incluye una celda de instalación de SHAP.

4. Ejecutar las celdas en orden. Las primeras secciones descargan automáticamente los cuatro archivos de datos mediante `gdown` si no están presentes. Los enlaces de descarga están definidos en las celdas de obtención de datos.

5. Si una descarga no está disponible, obtener los archivos originales desde las fuentes correspondientes, previa comprobación de sus condiciones de uso, y guardarlos con los nombres indicados en la sección 2 en el directorio de trabajo de Colab (normalmente `/content`). No sustituirlos por archivos de otro año o base censal, pues cambiarían los resultados.

6. Ejecutar la sección 11 para generar y descargar `Dashboard_Grupo6.html`. La descarga utiliza `google.colab.files`, por lo que está diseñada para Colab. En otros entornos Jupyter se puede omitir esa celda y abrir el HTML generado directamente desde el directorio de trabajo.

7. Ejecutar la sección 12 para registrar las dependencias del entorno y generar `requirements.txt`.

Como referencia para comprobar la ejecución, se deberían obtener 16.127 egresos seleccionados, una Regresión Logística con ROC-AUC de prueba cercano a 0,8251 y un HTML con las cuatro secciones descritas. Los resultados pueden variar si se modifican los datos o el entorno.

## 7. Organización del repositorio

Estructura prevista para la entrega final (los nombres indicados se deben utilizar al subir los archivos):

```text
ProyectoDataScience/
├── README.md
├── Proyecto_Data_Science.ipynb
├── requirements.txt
├── Dashboard_Grupo6.html
├── Poster_Grupo6.pdf
└── Video_Resumen.mp4
```

El notebook contiene el código de procesamiento, análisis, modelamiento y generación del dashboard. El póster y el video resumen de 1 a 2 minutos complementan la presentación del proyecto en la Feria de Proyectos. Si el video se aloja externamente, se puede añadir su enlace en esta sección en lugar de incluir el MP4.

## 8. Limitaciones y uso responsable de los datos

- El estudio considera únicamente egresos de 2025 y diagnósticos seleccionados. No se ha realizado una validación temporal ni externa.
- No se cuenta con un identificador individual que permita reconocer hospitalizaciones repetidas de una misma paciente ni con antecedentes clínicos detallados.
- Las características territoriales describen la población agregada de cada territorio, no a las pacientes individualmente.
- Las tasas de egresos hospitalarios no representan incidencia ni prevalencia de cáncer de mama.
- Las asociaciones estadísticas y la importancia de las variables no permiten establecer causalidad.

Por tratarse de información de salud, los archivos originales y los resultados detallados solo deben distribuirse cuando sus condiciones de uso lo permitan. Antes de hacer público el repositorio, se debe revisar la presencia de registros individuales en las salidas del notebook y de combinaciones con conteos pequeños en los datos internos del HTML, además de aplicar las medidas de agregación que correspondan. No basta con ocultar estos conteos visualmente si permanecen en el código fuente del dashboard.

El proyecto es académico y no debe utilizarse para tomar decisiones clínicas. Durante el semestre, el repositorio debe mantenerse privado y compartirse con el profesor y los ayudantes, de acuerdo con las indicaciones de la asignatura. Su publicación posterior está sujeta a las restricciones de los datos utilizados.

## 9. Integrantes

Grupo 6 – Data Science, sección 01, Universidad Diego Portales.

- Luciano Bosio
- Juan Pablo Caro
- Nicolas Vergara
- Cristofer Pérez
- Ariel Cáceres

## 10. Profesor

- Andrés Jiménez