# Investigación de datasets ambientales disponibles en Zenodo

**Fecha de revisión:** 16 de noviembre de 2026  
**Criterio:** solo se consideran registros y archivos alojados en Zenodo.

> **Actualización de decisión:** el dataset definitivo del proyecto será **CAMELS-PE v2.0**, registro [10.5281/zenodo.23890227](https://doi.org/10.5281/zenodo.23890227). El objetivo cambia de calidad de aire a **pronóstico probabilístico de caudal diario en una cuenca peruana**. El planteamiento detallado se encuentra en [`docs/planteamiento_problema_objetivos_forecasting_caudal_camels.md`](planteamiento_problema_objetivos_forecasting_caudal_camels.md). La evaluación de calidad de aire de este documento se conserva como investigación exploratoria y no como decisión final.

## 1. Conclusión ejecutiva

La mejor opción de Zenodo para mantener el tema de calidad de aire en Perú es:

> **Dataset: Air Quality Dataset for Lima (2022-08-01 to 2026-02-18)**  
> DOI: [10.5281/zenodo.18673925](https://doi.org/10.5281/zenodo.18673925)

Es una serie diaria para Lima con PM10, PM2.5, ozono, NO₂, SO₂, CO, polvo, aerosol, UV y dos índices AQI. Tiene 1,298 días consecutivos, 12 variables y licencia CC0.

La principal advertencia es importante: los valores fueron recuperados desde el servicio **Open-Meteo Air Quality, dominio `cams_global`**, y no son una descarga de mediciones horarias de una estación peruana. Por lo tanto, en el proyecto debe describirse como una serie histórica/modelada de calidad de aire para Lima, no como una red de sensores terrestres.

Si el profesor exige una base observacional de estación meteorológica, la mejor alternativa de Zenodo es:

> **Climate Variables from SENAMHI Augusto Weberbauer Station (Cajamarca, Peru), 1994–2024**  
> DOI: [10.5281/zenodo.15810844](https://doi.org/10.5281/zenodo.15810844)

Esta segunda opción contiene 31 años de variables climáticas diarias y es probablemente la alternativa más defendible para forecasting ambiental cuando se priorizan longitud temporal, trazabilidad y cobertura.

El registro que compartiste también es válido, pero corresponde a hidrología:

> **CAMELS-PE: Catchment Attributes and Meteorology for Large-sample Studies in Peru**, versión 2.0  
> DOI: [10.5281/zenodo.23890227](https://doi.org/10.5281/zenodo.23890227)

No contiene calidad de aire. Su mejor aplicación sería pronosticar caudal, precipitación o disponibilidad hídrica.

## 2. Resultado de la búsqueda en Zenodo

| Registro | Variable/tema | Cobertura | Evaluación para el proyecto |
|---|---|---|---|
| [Air Quality Dataset for Lima](https://zenodo.org/records/18673925) | PM10, PM2.5, gases, AQI | Lima; 2022-08 a 2026-02; diaria | **Primera opción para calidad de aire**. Directamente alineada, pero de origen CAMS/Open-Meteo y corta. |
| [Climate Variables from SENAMHI Augusto Weberbauer Station](https://zenodo.org/records/15810844) | Precipitación, temperatura, humedad, presión, viento, horas de sol | Cajamarca; 1994-2024; diaria | **Mejor alternativa ambiental**. Larga, multivariable y con estación identificada. |
| [CAMELS-PE](https://zenodo.org/records/23890227) | Caudal, precipitación, evapotranspiración y atributos de cuenca | 136 cuencas del Perú; 1981-2025; diaria | **Mejor alternativa hidrológica**. Muy completa, pero cambia el problema de aire a agua. |
| [Iron Trace Elements Concentration in PM10 and Alzheimer’s Disease in Lima](https://zenodo.org/records/11640086) | Metales en PM10 y casos de Alzheimer | Distritos de Lima; estudio ecológico | No recomendable: es una base de asociación/corte transversal, no una serie temporal suficientemente regular. |

La búsqueda no identificó en Zenodo una alternativa peruana de calidad de aire observada, extensa y multies­tación comparable con la opción de Lima basada en CAMS. Por eso esta última es la recomendación de Zenodo para conservar el tema de aire, siempre declarando su naturaleza.

## 3. Opción principal: Air Quality Dataset for Lima

### 3.1 Ficha técnica

El registro fue creado por Nitiraj Kulkarni y Tawade Jagadish. Su archivo ZIP contiene:

```text
air_quality_historical.csv
city_info.csv
data_dictionary.csv
dataset-metadata.json
README.md
```

Características verificadas descargando el archivo desde Zenodo:

| Característica | Resultado |
|---|---:|
| Filas | 1,298 |
| Frecuencia | Diaria |
| Fecha inicial | 2022-08-01 |
| Fecha final | 2026-02-18 |
| Días esperados en el intervalo | 1,298 |
| Duplicados de fecha | 0 |
| Fechas faltantes | 0 |
| Ciudad | Lima, Perú |
| Identificador GeoNames | 3936456 |
| Coordenadas | -12.04318, -77.02824 |
| Licencia | CC0 |

Variables disponibles:

- `pm10`: concentración de PM10, µg/m³;
- `pm2_5`: concentración de PM2.5, µg/m³;
- `carbon_monoxide`: CO, µg/m³;
- `nitrogen_dioxide`: NO₂, µg/m³;
- `sulphur_dioxide`: SO₂, µg/m³;
- `ozone`: ozono, µg/m³;
- `aerosol_optical_depth`: profundidad óptica de aerosol;
- `dust`: concentración de polvo, µg/m³;
- `uv_index`: índice UV;
- `us_aqi` y `european_aqi`: índices de calidad de aire.

### 3.2 Calidad observada en el archivo

El archivo está muy regularizado y presenta una sola fila por día. La proporción de faltantes es baja en los contaminantes principales:

| Variable | Faltantes aproximados | Rango observado |
|---|---:|---:|
| PM10 | 0.15% | 0.98–62.38 µg/m³ |
| PM2.5 | 0.15% | 0.69–33.59 µg/m³ |
| CO | 0.15% | 59.50–1,185.13 µg/m³ |
| NO₂ | 0.15% | 0–30.61 µg/m³ |
| SO₂ | 0.15% | 0.70–25.67 µg/m³ |
| O₃ | 0.15% | 17.21–73.25 µg/m³ |
| AQI de Estados Unidos | 0.23% | 12.96–91.29 |
| AQI europeo | 0.23% | 11.08–65.08 |

Los dos primeros días no tienen valores de contaminantes. Las fechas, sin embargo, forman una secuencia diaria completa y no hay duplicados. Esto facilita una preparación limpia, pero reduce la posibilidad de estudiar fallas de sensores, outliers de estaciones o cambios de régimen observacional.

### 3.3 Limitaciones que deben aparecer en la model card

1. **No es una estación de monitoreo identificada.** El archivo representa a Lima mediante una serie obtenida de `cams_global`.
2. **Los datos pueden ser modelados/reanalizados.** La relación entre el valor y una medición terrestre debe tratarse con cautela.
3. **La cobertura temporal es moderada.** Hay aproximadamente 3.5 años: suficiente para estacionalidad diaria/semanal y algunos patrones anuales, pero no para conclusiones climáticas de largo plazo.
4. **No se deben interpretar automáticamente los AQI como norma peruana.** Son índices US y europeo documentados por el archivo.
5. **No usar el AQI como predictor del mismo contaminante** si el AQI fue calculado a partir de ese contaminante; eso produciría una relación casi tautológica.
6. El periodo final debe fijarse según la versión descargada y conservar el DOI, porque Zenodo puede publicar versiones posteriores.

## 4. Problema real recomendado con la opción de Lima

### Título

**Pronóstico probabilístico de PM2.5 y riesgo de mala calidad del aire en Lima.**

### Pregunta de investigación

> ¿Qué tan bien se puede pronosticar la concentración diaria de PM2.5 en Lima para los próximos 1 a 7 días usando únicamente el historial disponible y variables ambientales rezagadas, y qué probabilidad existe de superar un umbral operativo de exposición?

### Variable objetivo

Se recomienda usar `pm2_5` como objetivo principal, por su relevancia sanitaria. `pm10` puede ser un segundo experimento o análisis de sensibilidad.

No recomiendo usar `us_aqi` como objetivo principal porque es un índice derivado. Si se quiere una salida para decisión, se puede calcular después una categoría o evento a partir de la predicción del contaminante, siempre documentando la regla.

### Horizonte

- horizonte primario: 1 día;
- extensión: pronóstico simultáneo de 1, 3 y 7 días;
- frecuencia: diaria;
- unidad geográfica: Lima como una única serie.

### Utilidad de negocio/política pública

El resultado podría apoyar:

- comunicación anticipada a personas sensibles;
- programación de actividad física, escolar o laboral al aire libre;
- priorización de campañas de prevención ambiental;
- seguimiento de episodios de contaminación;
- comunicación de riesgo mediante intervalos, no solamente un valor puntual.

La decisión debe basarse en cuantiles e incertidumbre. Un ejemplo de salida es:

```text
Fecha t+1 | mediana PM2.5 | P10 | P90 | probabilidad de superar el umbral
```

El umbral debe definirse como una decisión del estudio o sustentarse en una norma oficial externa. No se debe llamar “límite legal peruano” sin citar la regulación correspondiente.

## 5. Diseño metodológico alineado con la rúbrica

### Partición temporal

No hacer una partición aleatoria. Una división inicial razonable es:

- entrenamiento: 2022-08 a aproximadamente 2025-05;
- validación: aproximadamente 2025-06 a 2025-10;
- prueba final: aproximadamente 2025-11 a 2026-02.

Las fechas exactas deben calcularse desde el archivo descargado y quedar registradas en configuración. El conjunto de prueba final solo se utiliza una vez para reportar el resultado final.

### Walk-forward validation

Usar varios cortes temporales. En cada corte:

1. entrenar con el pasado disponible;
2. pronosticar el siguiente bloque de días;
3. avanzar la fecha de corte;
4. guardar predicción puntual, cuantiles y valor real;
5. calcular métricas por horizonte.

### Features sin fuga

Para pronosticar `pm2_5` en el día `t`, usar solamente información hasta `t-1`:

- `pm2_5_lag_1`, `pm2_5_lag_2`, `pm2_5_lag_7`;
- `pm10`, O₃, NO₂, CO, SO₂ y polvo rezagados;
- medias móviles de 3, 7 y 14 días aplicadas después de `shift(1)`;
- día de semana, mes y día del año;
- variables de tendencia y estacionalidad;
- `uv_index` y aerosol rezagados, si se justifican físicamente.

No usar el valor contemporáneo de otro contaminante si, en un escenario real, ese valor todavía no estaría disponible al momento de producir el pronóstico.

### Tres familias de modelos

1. **Baseline:** persistencia (`y_t = y_{t-1}`) y baseline estacional (`y_t = y_{t-7}`).
2. **Estadístico:** ETS o SARIMA con estacionalidad semanal.
3. **Machine Learning:** LightGBM/XGBoost o Random Forest con rezagos y variables de calendario.

La comparación debe demostrar si el modelo complejo supera de forma consistente al baseline. Si no lo supera, ese hallazgo también es válido y debe discutirse.

### Salida probabilística

Alternativas apropiadas:

- cuantiles 0.10, 0.50 y 0.90 con regresión cuantílica;
- intervalos de predicción del modelo estadístico;
- conformalización de residuos usando ventanas temporales y calibración separada.

Reportar:

- MAE y RMSE;
- pinball loss por cuantil;
- cobertura empírica del intervalo 80% o 90%;
- ancho medio del intervalo;
- métricas separadas para horizontes 1, 3 y 7 días.

## 6. Alternativa recomendada: estación climática de Cajamarca

### Ficha técnica

El registro de Valencia-Castillo y Rodriguez-Avila contiene datos diarios de la estación SENAMHI Augusto Weberbauer, Cajamarca, para 1994-2024. El ZIP incluye:

- `dataset_raw_senamhi30years.xlsx`;
- `dataset_preprocessed_senamhi30Year.xlsx`;
- notebook de preprocesamiento;
- README y licencia.

La versión preprocesada verificada tiene:

| Característica | Resultado |
|---|---:|
| Filas | 11,323 |
| Periodo | 1994-01-01 a 2024-12-31 |
| Frecuencia | Diaria |
| Días faltantes | 0 |
| Duplicados de fecha | 0 |
| Variables ambientales | 6 |

Variables:

- precipitación diaria, mm;
- temperatura media, °C;
- humedad relativa, %;
- presión atmosférica, hPa;
- velocidad del viento, m/s;
- horas de sol.

Faltantes en la versión preprocesada:

- precipitación: 1.21%;
- temperatura: 3.50%;
- humedad relativa: 4.49%;
- presión: 2.89%;
- viento: 11.38%;
- horas de sol: 1.44%.

### Problema real alternativo

> ¿Puede pronosticarse la precipitación diaria de Cajamarca para los próximos 1 a 7 días utilizando sus propios rezagos y las variables meteorológicas históricas, con intervalos de predicción útiles para planificación agrícola y gestión de lluvias?

Esta opción es más sólida que la de Lima para evaluar estacionalidad anual, porque tiene 31 años de datos. La precipitación es intermitente, por lo que conviene comparar un modelo directo de precipitación con una estrategia de dos etapas: primero probabilidad de lluvia y luego cantidad condicional.

### Advertencia de reproducibilidad

El README incluido en el ZIP cita otro identificador DOI (`10.5281/zenodo.15803716`), mientras que el registro revisado es `10.5281/zenodo.15810844`. Para el proyecto se debe citar el DOI del registro descargado y guardar la versión exacta del archivo. La discrepancia debe mencionarse como observación de trazabilidad.

## 7. Alternativa hidrológica: CAMELS-PE

CAMELS-PE v2.0 contiene 136 cuencas peruanas con series diarias 1981-2025. El registro declara:

- caudal observado y banderas de control de calidad;
- precipitación PISCOp, CHIRPS y ERA5-Land;
- evapotranspiración potencial;
- atributos de cuenca, suelo, topografía y cobertura de suelo;
- archivos por cuenca y documentación técnica;
- licencia CC BY 4.0.

### Problema real posible

> Pronosticar el caudal diario de una cuenca peruana a 1-7 días para apoyar alertas de crecida, sequía y operación de recursos hídricos.

Es una opción excelente si se desea un proyecto de hidrología, pero no se debe presentar como calidad de aire. Tampoco conviene usar las 136 cuencas en la primera versión: se debe elegir una cuenca con buena cobertura, verificar las banderas de calidad y justificar la selección.

## 8. Comparación final y decisión

| Criterio | Lima aire | Cajamarca clima | CAMELS-PE |
|---|---:|---:|---:|
| Mantiene calidad de aire | **Sí** | No | No |
| Serie observada en una estación | No claramente; CAMS/Open-Meteo | **Sí, estación identificada** | Sí, con control de calidad hidrológico |
| Longitud temporal | 3.5 años | **31 años** | **45 años** |
| Regularidad | **Muy alta** | Alta | Depende de cuenca/variable |
| Faltantes | Muy bajos | Moderados | Deben revisarse por cuenca |
| Problema social directo | **Exposición a contaminación** | Lluvias y agricultura | Inundación/sequía |
| Dificultad de descarga | Baja | Baja | Media/alta |
| Mejor uso | Aire y PM2.5 | Clima/precipitación | Hidrología/caudal |

### Recomendación definitiva

Elegir **Air Quality Dataset for Lima** si el proyecto debe ser de calidad de aire. La formulación debe ser explícita:

> “Pronóstico probabilístico diario de PM2.5 en Lima usando la serie de calidad de aire de Zenodo 10.5281/zenodo.18673925, derivada del servicio CAMS/Open-Meteo”.

Elegir **Climate Variables from SENAMHI Augusto Weberbauer Station** si el profesor prioriza una serie ambiental larga y más cercana a una estación observacional:

> “Pronóstico probabilístico de precipitación diaria en Cajamarca usando el registro Zenodo 10.5281/zenodo.15810844”.

Elegir **CAMELS-PE** solamente si se desea cambiar el proyecto hacia recursos hídricos:

> “Pronóstico probabilístico de caudal diario en una cuenca peruana usando el registro Zenodo 10.5281/zenodo.23890227”.

## 9. Estructura sugerida para la entrega

```text
data/
├── raw/          # ZIP o archivos descargados desde Zenodo, sin modificar
├── interim/      # fechas y tipos normalizados
└── processed/    # serie analítica para entrenamiento

src/
├── data.py
├── quality.py
├── features.py
├── backtesting.py
├── models.py
└── metrics.py

docs/
├── investigacion_dataset_forecasting_ambiental.md
└── model_card.md
```

Para preservar la reproducibilidad, registrar en un archivo de metadatos:

- título y DOI de Zenodo;
- versión y fecha de descarga;
- nombre y hash del archivo;
- URL de cada archivo usado;
- reglas de imputación;
- fechas de entrenamiento, validación y prueba;
- semillas aleatorias;
- métricas por horizonte.

## 10. Referencias Zenodo

1. Kulkarni, N., & Jagadish, T. (2026). *Dataset: Air Quality Dataset for Lima (2022-08-01 to 2026-02-18)*. Zenodo. [https://doi.org/10.5281/zenodo.18673925](https://doi.org/10.5281/zenodo.18673925).
2. Valencia-Castillo, E., & Rodriguez-Avila, S. (2025). *Climate Variables from SENAMHI Augusto Weberbauer Station (Cajamarca, Peru), 1994–2024*. Zenodo. [https://doi.org/10.5281/zenodo.15810844](https://doi.org/10.5281/zenodo.15810844).
3. Llauca, H., Montesinos-Caceres, C., Gutierrez-Reynaga, M., & Lavado-Casimiro, W. (2026). *CAMELS-PE: Catchment Attributes and Meteorology for Large-sample Studies in Peru*, version 2.0. Zenodo. [https://doi.org/10.5281/zenodo.23890227](https://doi.org/10.5281/zenodo.23890227).
4. Vásquez-Velásquez, C., & Fano Sizgorich, D. (2024). *Iron Trace Elements Concentration in PM10 and Alzheimer's Disease in Lima, Peru: Ecological Study - dataset*. Zenodo. [https://doi.org/10.5281/zenodo.11640086](https://doi.org/10.5281/zenodo.11640086).

## 11. Validez del dataset de Lima y del dominio `cams_global`

### Veredicto corto

El dataset es **válido con reservas** para un proyecto académico de series de tiempo, pero no debe presentarse como una base de mediciones observacionales de estaciones de calidad de aire.

La descripción de Zenodo dice que los valores fueron recuperados desde Open-Meteo usando `cams_global`. La documentación de Open-Meteo indica que su dominio global se basa en los pronósticos de composición atmosférica global de CAMS, con aproximadamente 45 km de resolución espacial y datos cada 3 horas. El archivo de Zenodo contiene una serie diaria para las coordenadas de Lima.

En términos simples, el dato representa la estimación de un modelo atmosférico para una celda espacial cercana a Lima; no representa necesariamente una medición tomada por un sensor en un punto de la ciudad.

### Qué significa para la validez académica

#### Es válido para

- demostrar un pipeline de forecasting reproducible;
- estudiar estacionalidad, tendencia y dependencia temporal de PM2.5 o PM10;
- comparar modelos baseline, estadísticos y de Machine Learning;
- construir intervalos y cuantiles de predicción;
- formular un sistema de pronóstico de un indicador modelado de calidad de aire;
- realizar un proyecto basado en datos abiertos de Zenodo con licencia CC0.

#### No es suficiente para afirmar que

- el modelo pronostica con precisión la concentración real medida en toda Lima;
- el resultado representa una estación específica o una red de monitoreo;
- el valor puede validarse como exposición individual de la población;
- la serie constituye por sí sola evidencia de cumplimiento o incumplimiento de una norma peruana;
- un buen desempeño contra esta serie equivale a buen desempeño contra observaciones terrestres.

El riesgo metodológico central es evaluar un modelo contra otra salida del mismo sistema de modelación. El forecasting podría aprender la dinámica y los sesgos del producto CAMS, sin demostrar que predice correctamente la contaminación real en superficie.

### Cómo debe formularse el proyecto

Evitar este título:

> Pronóstico de la contaminación real de Lima.

Usar una formulación más precisa:

> Pronóstico probabilístico diario del PM2.5 estimado por CAMS/Open-Meteo para la celda espacial correspondiente a Lima.

Otra formulación válida es:

> Evaluación de modelos de forecasting para una serie modelada de calidad de aire en Lima, con horizonte de 1 a 7 días.

Esta precisión protege la interpretación de los resultados y muestra que se entiende la procedencia del dato.

### Limitaciones de trazabilidad que deben declararse

El registro de Zenodo no conserva, según la descripción disponible, todos los parámetros de la consulta original a Open-Meteo. En particular, conviene verificar o declarar como limitaciones:

1. coordenadas exactas y celda CAMS seleccionada;
2. versión y fecha de consulta del modelo;
3. zona horaria usada para formar los días;
4. si el valor diario es media, máximo o agregado de valores cada 3 horas;
5. si se descargó una predicción histórica, una corrida archivada o un producto reprocesado;
6. tratamiento aplicado a los dos primeros días faltantes;
7. disponibilidad de los datos al momento en que se habría emitido cada pronóstico.

Por este motivo, el proyecto debe citar tanto el registro de Zenodo como la documentación de Open-Meteo/CAMS, y conservar el ZIP original junto con un archivo de metadatos de la descarga.

### Diseño correcto de validación

Si el objetivo es evaluar un pronóstico operativo, no se debe usar información que solo habría estado disponible después de la fecha de predicción. La validación recomendada es:

- separar los datos cronológicamente;
- usar walk-forward validation;
- simular la fecha real de emisión del pronóstico;
- comparar contra persistencia y persistencia semanal;
- reportar métricas por horizonte;
- presentar los resultados como desempeño frente al producto CAMS/Open-Meteo.

Si se dispone de una segunda fuente observacional, puede utilizarse únicamente como validación externa. En ese caso, debe quedar separada de la serie de entrenamiento y debe documentarse la diferencia de escala espacial, frecuencia, ubicación y definición del contaminante.

### Decisión práctica

La base **sí puede usarse**, siempre que el profesor acepte un dataset público de Zenodo que no pertenece a los ocho datasets de clase. La propuesta es metodológicamente defendible para la asignatura si:

1. se presenta como serie modelada de CAMS/Open-Meteo;
2. no se afirma que sea medición de sensor;
3. se cita Zenodo, Open-Meteo y CAMS;
4. se analiza la limitación de validación contra un producto modelado;
5. se usa backtesting temporal y salida probabilística;
6. se solicita al profesor una aprobación explícita de la modalidad del dataset.

Si el profesor exige observaciones terrestres o un dataset crudo con problemas de medición, esta opción deja de ser la más conveniente. En ese caso, dentro de Zenodo, el registro de Cajamarca es una alternativa más defendible para forecasting meteorológico, aunque cambia la variable objetivo de calidad de aire a precipitación o temperatura.

### Fuentes técnicas

- Zenodo: [Air Quality Dataset for Lima](https://doi.org/10.5281/zenodo.18673925).
- Open-Meteo: [Air Quality API, sección Data Sources](https://open-meteo.com/en/docs/air-quality-api).
- Copernicus Atmosphere Data Store: [CAMS Global Atmospheric Composition Forecasts](https://ads.atmosphere.copernicus.eu/datasets/cams-global-atmospheric-composition-forecasts).
