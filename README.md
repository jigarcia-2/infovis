# ¿Qué dicen mis datos sobre mí? — Proyecto de visualización de datos personales

Repositorio de la materia **Visualización de Datos** (Prof. Ariel Aizemberg), Maestría en Ciencia de Datos, ITBA.

Reúne dos cosas:

1. **Proyecto principal:** un año de mis propios datos digitales (2025), integrados en un pipeline reproducible y contados en cuatro visualizaciones.
2. **Exploraciones:** ejercicios del curso con distintas herramientas de visualización.

---

## Proyecto principal: un año de rutina, movilidad y consumo digital

👉 **Ver el proyecto online:** https://jigarcia-2.github.io/infovis/visualizacion_datos_personales/

Integré rastros digitales cotidianos de **Apple Health, Spotify (música y podcasts), Netflix y Mercado Libre** para explorar patrones de rutina, movilidad y consumo a lo largo de 2025. Todos los datos se agregan a nivel diario.

**En pocas palabras:**

- Vi Netflix 257 de los 365 días del año; el thriller fue el género más frecuente.
- El fin de semana concentra el consumo digital, y los días hábiles, las compras online.
- La música y Netflix casi no se relacionan: la tendencia negativa es débil y no alcanza para predecir.

**Pipeline:** ingestión → procesamiento → selección → feature engineering → integración → visualización.

El enfoque es **exploratorio, narrativo y reproducible**.

### Visualizaciones

| # | Herramienta | Tipo | Pregunta |
|---|---|---|---|
| 1 | Tableau | Bubble heatmap | ¿Qué géneros de Netflix dominaron cada día de mi semana? |
| 2 | Flourish | Line chart | ¿Cómo se relacionan mi movilidad y mi consumo digital a lo largo del año? |
| 3 | RAWGraphs | Parallel coordinates | ¿Qué días combinan más compras, más música y más Netflix? |
| 4 | Datawrapper | Scatter plot | ¿Cuando aumenta el consumo de música, disminuye el de Netflix? |

### Privacidad

Los datos originales no se publican porque contienen información personal. El repositorio incluye el pipeline reproducible, los datasets agregados y las visualizaciones finales.

---

## Exploraciones

👉 **Ver online:** https://jigarcia-2.github.io/infovis/

Ejercicios realizados con **RAWGraphs** (horizon chart), **Flourish** y **Datawrapper** (range bars) durante el curso.

---

## Estructura del repositorio

```text
infovis/
│
├── index.html                      # página de exploraciones
├── README.md
│
├── exploraciones/
│   ├── datawrapper.html
│   ├── flourish.html
│   └── horizon_chart.svg
│
└── visualizacion_datos_personales/
    │
    ├── index.html                  # página del proyecto principal
    │
    ├── data/
    │   ├── README.md               # detalle del pipeline y de las variables
    │   └── final/                  # dataset integrado (agregado por día)
    │
    ├── scripts/
    │   ├── 01_ingestion/
    │   ├── 02_processing/
    │   ├── 03_selection/
    │   ├── 04_feature_engineering/
    │   ├── 05_integration/
    │   ├── 06_visualization/
    │   ├── utils_checks/
    │   └── run_pipeline.py         # corre todo el pipeline
    │
    └── visualizations/
        ├── charts/                 # gráficos exportados (Tableau, Flourish, Datawrapper, RAWGraphs)
        └── derived_data/           # datasets de cada visualización + script en R que los genera
```

---

**Jimena Taciana García**
Médica · Maestría en Ciencia de Datos (ITBA)
