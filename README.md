# connectatel-customer-analysis
Análisis exploratorio, estadístico y segmentación de clientes de una empresa de telecomunicaciones utilizando Python.
ConnectaTel | Customer Behavior & Segmentation Analysis

# Descripción del proyecto

Análisis exploratorio y estadístico del comportamiento de los clientes de ConnectaTel, empresa de telecomunicaciones en Latinoamérica, utilizando información registrada hasta 2024.

Proyecto desarrollado durante el Sprint 7 del programa Data Analyst de TripleTen.

# Objetivos

Evaluar la calidad y consistencia de los datos.

Identificar patrones de consumo de llamadas y mensajes.

Detectar valores atípicos mediante métodos estadísticos.

Segmentar a los clientes por edad y nivel de uso.

Generar insights y recomendaciones comerciales para la toma de decisiones.

# Herramientas utilizadas

Python

Pandas

NumPy

Matplotlib

Seaborn

Jupyter Notebook

# Datasets

Archivo                             Descripción                                Registros originales

plans.csv           Características, precios y beneficios de los planes                  2

users_latam.csv    Información demográfica y comercial de clientes                     4,000

usage.csv                Registros de llamadas y mensajes                              40,000

# Metodología

Carga y exploración de datos.

Identificación de valores nulos, sentinels e inconsistencias.

Limpieza y estandarización de datos.

Agregación de métricas de consumo por usuario.

Análisis estadístico descriptivo.

Visualización mediante histogramas y boxplots.

Identificación de outliers mediante el método IQR.

Segmentación de clientes por edad y nivel de uso.

Elaboración de insights ejecutivos y recomendaciones comerciales.

# Principales hallazgos

El 73.53% de los clientes pertenece al segmento de uso medio.

El 50.45% de los clientes pertenece al segmento adulto.

El plan Básico representa el 64.875% de la cartera.

Los planes Básico y Premium presentan patrones similares de consumo registrado de llamadas y mensajes.

Se identificaron 185 clientes Básico de alto uso como posibles candidatos para evaluar estrategias de venta incremental.

Se identificaron 266 clientes Premium de bajo uso como segmento de interés para investigar su percepción de valor.

# Recomendaciones comerciales

Evaluar la viabilidad de un plan intermedio denominado Internauta, orientado al consumo de internet.

Diseñar estrategias de retención y migración basadas en segmentos de consumo.

Complementar el análisis con información de consumo de internet, ingresos, costos y motivos de cancelación.

# Cómo ejecutar el proyecto

Descargar el archivo connectatel_analysis.ipynb.

Abrirlo mediante Jupyter Notebook o Google Colab.

Obtener los tres datasets originales proporcionados por TripleTen.

Verificar la disponibilidad de las librerías utilizadas.

Ajustar las rutas de acceso a los archivos CSV según el entorno de ejecución.

Ejecutar las celdas secuencialmente, desde la carga de datos hasta el análisis ejecutivo.

# Limitaciones

El análisis no incluye información de consumo de internet ni ingresos y costos reales por cliente. Por ello, las propuestas comerciales representan oportunidades que requieren validación adicional.

Los datasets originales son materiales proporcionados para fines educativos.

Eduardo — Licenciado en Administración de Empresas | Data Analyst en formación.

Proyecto académico enfocado en conectar el análisis de datos con la estrategia comercial y la toma de decisiones empresariales.
