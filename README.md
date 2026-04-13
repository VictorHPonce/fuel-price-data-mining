# ⛽ Proyecto Minería de Datos: Predicción de Precios de Combustible

Este proyecto realiza un análisis exploratorio avanzado (EDA) y preprocesamiento de datos sobre el mercado de combustibles en España. Utiliza una arquitectura basada en microservicios y contenedores para garantizar la reproducibilidad científica del estudio.

## 🚀 Arquitectura y Entorno
Para asegurar que el proyecto funcione en cualquier máquina sin conflictos de dependencias, se ha contenedorizado el entorno de trabajo:

- **Entorno:** Docker (scipy-notebook stack)
- **IDE:** VS Code mediante Remote Development (Containers)
- **Dataset:** Datos oficiales del Ministerio para la Transición Ecológica (11,865 registros).

## 🛠️ Stack Tecnológico
- **Lenguaje:** Python 3.11
- **Análisis de Datos:** Pandas, Numpy
- **Visualización:** Matplotlib, Seaborn, AutoViz (Análisis automático)
- **Preprocesamiento:** Scikit-Learn (SimpleImputer, MinMaxScaler)

## 📊 Pipeline de Datos
El flujo de trabajo sigue las siguientes etapas:
1. **Ingesta y Limpieza:** Carga con manejo de encoding y conversión de tipos string a numéricos.
2. **Filtrado:** Segmentación por provincia (Albacete) para análisis local.
3. **Imputación:** Tratamiento de valores nulos mediante la mediana para evitar sesgos por outliers.
4. **Normalización:** Escalado Min-Max para preparar las features de cara a modelos de ML.
5. **EDA Automático:** Generación de informes de correlación (Pearson) y distribuciones (Violin Plots).

## 🔮 Propuesta de Machine Learning
El proyecto culmina con una propuesta de microservicio de **Detección de Anomalías**:
- **Algoritmo:** Random Forest / XGBoost.
- **Lógica:** Comparar el precio real vs. la predicción del modelo basada en ubicación (Lat/Lon) y marca (Rótulo).
- **Integración:** El sistema está diseñado para integrarse con **PostGIS** y enviar alertas de ahorro en tiempo real.

## 📂 Estructura del Proyecto
```text
├── data/               # Dataset original (gasolineras.csv)
├── notebooks/          # Jupyter Notebook principal (.ipynb)
├── output/             # Gráficas generadas y datasets limpios
│   └── autoviz_plots/  # Informes automáticos de AutoViz
├── Dockerfile          # Configuración del entorno
└── README.md
```

### con ❤️ por Victor Hugo Ponce