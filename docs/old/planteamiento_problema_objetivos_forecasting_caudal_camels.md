# Planteamiento del problema y objetivos del proyecto de forecasting de caudal

## 1. Dataset definitivo

El proyecto utilizará **CAMELS-PE: Catchment Attributes and Meteorology for Large-sample Studies in Peru**, versión 2.0:

- **Registro Zenodo:** [https://zenodo.org/records/23890227](https://zenodo.org/records/23890227)
- **DOI de la versión utilizada:** [10.5281/zenodo.23890227](https://doi.org/10.5281/zenodo.23890227)
- **DOI conceptual:** [10.5281/zenodo.20058778](https://doi.org/10.5281/zenodo.20058778)
- **Autores:** Llauca, Montesinos-Caceres, Gutierrez-Reynaga y Lavado-Casimiro
- **Cobertura:** 136 cuencas y estaciones de aforo en Perú
- **Regiones hidrográficas:** Pacífico, Atlántico y Titicaca, incluyendo cuencas transfronterizas
- **Periodo de las series:** 1981-01-01 a 2025-12-31
- **Frecuencia:** diaria
- **Licencia:** CC BY 4.0

Este cambio reemplaza al registro CAMELS de Estados Unidos (`15529996`), que fue un error de selección. El dataset definitivo es peruano y está directamente alineado con el enfoque ambiental del proyecto.

## 2. Contenido relevante de CAMELS-PE

La versión 2.0 incluye:

- caudal observado con revisión de calidad y banderas diarias;
- caudal en `mm/día` y `m³/s`;
- precipitación PISCOp v3.0;
- temperatura PISCOt v1.2;
- productos alternativos de precipitación CHIRPS v3 y ERA5-Land;
- evapotranspiración potencial con métodos Priestley-Taylor y Oudin;
- atributos topográficos, climáticos, geológicos y de suelo;
- uso de suelo anual entre 1985 y 2024;
- intervenciones humanas, regulación y almacenamiento de reservorios;
- metadatos de estaciones, cuencas y anidamiento hidrológico;
- archivos geoespaciales de estaciones y límites de cuencas.

La estructura recomendada por el proyecto es:

```text
CAMELS-PE/
├── 01_metadata/
├── 02_attributes/
├── 03_timeseries/
│   ├── timeseries.csv
│   └── by_catchment/
└── 04_geospatial/
```

El archivo `03_timeseries/by_catchment/PE_XXXX.csv` permite trabajar con una cuenca sin cargar todo el dataset. El paquete `RCamelsPE` documenta la lectura de variables como `flow_obs` y `prec_pisco`.

## 3. Contexto del problema

El caudal de los ríos peruanos cambia diariamente por efecto de la precipitación, la temperatura, la evapotranspiración, la topografía y las condiciones antecedentes de la cuenca. En Perú, esta variabilidad tiene consecuencias directas para:

- alertas tempranas de crecidas;
- prevención de inundaciones y huaicos asociados a lluvias intensas;
- disponibilidad de agua para consumo, agricultura y energía;
- operación de reservorios;
- planificación de actividades productivas y de infraestructura;
- gestión de periodos secos y posibles sequías.

Un pronóstico puntual no es suficiente para estas decisiones. El proyecto se centrará en la planificación del comportamiento del caudal durante los siguientes tres meses, comunicando la incertidumbre a lo largo del horizonte. La agregación semanal reduce la granularidad y no debe interpretarse como una alerta diaria de crecidas.

CAMELS-PE permite estudiar este problema con una perspectiva peruana y reproducible, ya que reúne series diarias de caudal, precipitación y otras variables hidroclimáticas para numerosas cuencas bajo una estructura común.

## 4. Planteamiento del problema

### 4.1 Problema general

Las entidades responsables de la gestión del agua necesitan anticipar el comportamiento del caudal para prepararse ante crecidas, periodos de bajo flujo y cambios en la disponibilidad hídrica. Sin embargo, el caudal presenta autocorrelación, estacionalidad, asimetría, valores extremos y respuestas no lineales a la precipitación y a las condiciones de la cuenca.

Además, un modelo puede mostrar un error artificialmente bajo si utiliza precipitación o variables hidrológicas posteriores a la fecha de predicción, si calcula ventanas móviles incluyendo el futuro o si separa aleatoriamente la serie temporal. Por ello, el proyecto debe simular el proceso real de pronóstico: entrenar con el pasado, avanzar en el tiempo y evaluar contra observaciones futuras.

El problema consiste en desarrollar un pipeline de forecasting probabilístico que prediga el caudal diario de una cuenca peruana seleccionada de CAMELS-PE, utilizando únicamente información disponible hasta la fecha de emisión y evaluando su desempeño con validación temporal walk-forward.

### 4.2 Pregunta de investigación

> ¿Qué tan bien puede pronosticarse el caudal semanal de una cuenca peruana durante las próximas 13 semanas (aproximadamente tres meses), usando el historial de caudal y los forzantes hidroclimáticos disponibles hasta el origen, mediante modelos baseline, estadísticos y de Machine Learning?

### 4.3 Preguntas específicas

1. ¿Un modelo estadístico mejora la persistencia y la persistencia semanal?
2. ¿La precipitación acumulada y rezagada mejora el pronóstico frente a un modelo basado solamente en caudal histórico?
3. ¿Un modelo de Machine Learning captura relaciones no lineales entre caudal, precipitación y condiciones antecedentes?
4. ¿Cómo cambia el error a medida que aumenta la semana de adelanto, desde la semana 1 hasta la 13?
5. ¿Los intervalos de predicción alcanzan la cobertura nominal de 80% o 90%?
6. ¿El sistema identifica semanas de caudal alto definidas a partir del periodo de entrenamiento, sin afirmar que predice el día o el pico diario?
7. ¿La calidad de las predicciones depende de la región hidrográfica o de las características de la cuenca?

## 5. Objetivo general

Desarrollar y evaluar un sistema reproducible de forecasting probabilístico para predecir el caudal semanal de una cuenca peruana del dataset CAMELS-PE durante las próximas 13 semanas, comparando modelos baseline, estadísticos y de Machine Learning mediante validación walk-forward y evitando fugas de información.

## 6. Objetivos específicos

1. **Caracterizar CAMELS-PE**, documentando sus cuencas, estaciones, periodo, frecuencia, variables hidroclimáticas, unidades y banderas de calidad.
2. **Seleccionar una cuenca de estudio** mediante un criterio definido antes del modelado, considerando cobertura, porcentaje de faltantes, continuidad del caudal y disponibilidad de precipitación.
3. **Construir la serie analítica semanal** a partir del archivo diario de la cuenca, verificando fechas, unidades, duplicados, faltantes y valores extremos; conservar el origen diario para auditar la agregación.
4. **Definir `flow_obs` como variable objetivo**, conservando por separado las banderas de control de calidad y evitando mezclarla con caudales simulados.
5. **Diseñar features temporales sin fuga**, incluyendo rezagos, acumulados de precipitación, medias móviles desplazadas, estacionalidad y condiciones antecedentes.
6. **Implementar baselines semanales** de persistencia, naive estacional anual (aproximadamente 52 semanas) y climatología estacional, todos estimados/alineados sin información futura.
7. **Entrenar y evaluar un modelo estadístico**, como ETS, SARIMA o regresión dinámica con rezagos.
8. **Entrenar y evaluar un modelo de Machine Learning**, como LightGBM, XGBoost o Random Forest.
9. **Generar predicciones probabilísticas** mediante cuantiles, intervalos de predicción o conformal prediction.
10. **Aplicar backtesting walk-forward** con varios cortes temporales; en cada origen pronosticar 13 semanas completas y reportar resultados por semana de adelanto.
11. **Comparar el desempeño** con MAE, RMSE, WAPE o MdAE, NSE, pinball loss, cobertura y amplitud de intervalos.
12. **Evaluar eventos de caudal alto**, definiendo el umbral únicamente con información del entrenamiento.
13. **Elaborar una model card** con supuestos, limitaciones, métricas, riesgos y plan de monitoreo.
14. **Traducir los resultados a una decisión**, explicando cómo los pronósticos pueden apoyar alertas de crecida y gestión de recursos hídricos en una cuenca peruana.

## 7. Unidad de análisis y selección de cuenca

### 7.1 Unidad de análisis

La unidad principal será:

```text
una cuenca – una semana – un valor de caudal semanal
```

La primera versión trabajará con **una sola cuenca**. Un modelo con las 136 cuencas puede plantearse como extensión, pero no debe ser el punto de partida: aumenta la complejidad, el volumen de datos y el riesgo de mezclar estructuras hidrológicas distintas.

### 7.2 Criterio de selección

La cuenca se seleccionará después de ejecutar un perfil reproducible de todas las series. El criterio debe considerar:

- porcentaje de fechas con `flow_obs` válido;
- porcentaje de fechas con precipitación válida;
- longitud continua de la serie;
- cantidad y duración de bloques faltantes;
- existencia de banderas de calidad;
- presencia de variabilidad suficiente para evaluar caudal bajo y alto;
- facilidad para interpretar su ubicación y características.

No se seleccionará la cuenca porque produzca el mejor resultado de un modelo. La decisión debe quedar documentada antes del entrenamiento definitivo.

### 7.3 Variable objetivo

La variable fuente será `flow_obs`, es decir, el caudal observado documentado en la serie temporal diaria de la cuenca. La variable modelada será una agregación semanal definida antes del backtesting. CAMELS-PE ofrece el caudal en `mm/día` y `m³/s`; se elegirá una unidad principal y se mantendrá durante todo el experimento.

Se debe verificar en `01_metadata/data_dictionary.csv`:

- nombre exacto de la variable;
- unidad;
- significado de la bandera diaria de calidad;
- diferencia entre serie observada, serie antes del control de calidad y serie simulada;
- reglas para tratar valores faltantes y registros marcados.

La serie simulada `hydrological_signatures_sim` o cualquier salida de simulación no debe reemplazar al caudal observado como objetivo principal.

## 8. Horizonte y escenario de pronóstico

El horizonte será el conjunto de **13 semanas posteriores al origen**, como aproximación fija a tres meses. Cada origen produce el recorrido completo de 13 valores semanales (y sus cuantiles), sin actualizar con observaciones reales del bloque pronosticado.

El escenario base será conservador: al final de la última semana observada hasta el origen `t`, el modelo utiliza información con fecha menor o igual que `t`. No se usarán valores observados de precipitación o caudal de las semanas futuras. Si se requiere exactamente tres meses calendario, documentar el rango de fechas y aceptar que el número de semanas puede variar.

La precipitación futura solo podría utilizarse en un experimento separado si se incorpora un pronóstico meteorológico que realmente habría estado disponible en la fecha de emisión. Usar `prec_pisco` del futuro observado directamente sería una forma de fuga de información.

## 9. Variables predictoras

### 9.1 Historial de caudal

- caudal semanal rezagado 1, 2, 4, 13, 26 y 52 semanas;
- promedio y desviación móvil de 4, 13 y 26 semanas, siempre calculadas sobre semanas previas al origen;
- máximo y mínimo móvil;
- cambio porcentual o diferencia respecto a la semana anterior;
- caudal promedio de las últimas 13 y 52 semanas;
- indicadores de estacionalidad y calendario.

Todas las ventanas móviles deben utilizar exclusivamente el pasado. La implementación debe comprobar explícitamente que no incluya el valor futuro que se está intentando predecir.

### 9.2 Forzantes hidroclimáticos

- precipitación `prec_pisco` rezagada;
- precipitación acumulada de 1, 2, 4 y 13 semanas;
- temperatura `temp_pisco` rezagada, si está disponible en el diccionario;
- evapotranspiración potencial rezagada;
- alternativas CHIRPS o ERA5-Land como análisis de sensibilidad;
- variables derivadas de humedad o condición antecedente, siempre calculadas con el pasado.

No se deben combinar indiscriminadamente todos los productos de precipitación. La primera versión puede utilizar PISCO como producto principal y dejar CHIRPS/ERA5-Land para una comparación adicional.

### 9.3 Atributos estáticos

Como extensión, se pueden incorporar:

- área de la cuenca;
- elevación;
- pendiente;
- aridez;
- cobertura de suelo;
- propiedades del suelo;
- grado de regulación;
- atributos geológicos.

Estos atributos pueden utilizarse para un modelo global de varias cuencas. Las firmas hidrológicas calculadas con toda la serie deben tratarse con precaución, porque podrían incluir información posterior al corte temporal. Para el modelo de una sola cuenca se priorizarán atributos físicos que no dependan de observaciones futuras.

## 10. Diseño de evaluación

### 10.1 División temporal

No se realizará una división aleatoria. Se reservará el tramo final como prueba fuera de muestra. La configuración inicial puede ser:

- entrenamiento: primeros 60–70% de las fechas;
- validación walk-forward: siguiente 15–20%;
- prueba final: último 15–20%.

Las fechas definitivas dependerán de la cuenca seleccionada y deben registrarse en el README y en la configuración del experimento.

### 10.2 Walk-forward validation

Para cada corte temporal:

1. entrenar usando únicamente las fechas anteriores al corte;
2. recalcular las features usando la información disponible en ese corte;
3. generar el pronóstico semanal de las siguientes 13 semanas desde ese origen;
4. guardar predicciones puntuales, cuantiles y observaciones reales;
5. avanzar el corte;
6. calcular las métricas por horizonte y por tipo de evento.

### 10.3 Familias de modelos

| Familia | Modelo inicial | Función |
|---|---|---|
| Baseline | Último valor semanal observado | Referencia de persistencia. |
| Baseline estacional | Valor de aproximadamente 52 semanas antes | Referencia de estacionalidad anual, alineada por fecha. |
| Estadístico | ETS o SARIMA semanal | Autocorrelación y estacionalidad anual. |
| Machine Learning | LightGBM, XGBoost o Random Forest | Relaciones no lineales y múltiples rezagos. |
| Probabilístico | Cuantiles o conformal prediction | Incertidumbre y riesgo de excedencia. |

## 11. Métricas

### Pronóstico continuo

- MAE;
- RMSE;
- WAPE o MdAE;
- NSE como métrica hidrológica complementaria;
- error por semana de adelanto (1–13) y resumen del horizonte completo.

### Pronóstico probabilístico

- pinball loss para cuantiles 0.10, 0.50 y 0.90;
- cobertura empírica de intervalos 80% y 90%;
- ancho medio de los intervalos;
- cobertura condicional durante periodos de caudal alto.

### Eventos de caudal alto

Se definirá un evento mediante un umbral calculado únicamente con el entrenamiento, por ejemplo el percentil 95 del `flow_obs` de entrenamiento. Se reportarán:

- precisión;
- recall;
- F1;
- tasa de falsas alarmas;
- anticipación promedio del evento.

El percentil 95 es un umbral analítico para el proyecto, no necesariamente un nivel oficial de alerta. Si se encuentra información oficial para la cuenca seleccionada, se podrá añadir como análisis contextual separado.

## 12. Problema de decisión

El producto final será un pronóstico diario con incertidumbre que podría apoyar:

1. **Planificación de agua:** cuantiles de caudal o volumen semanal para identificar escenarios de disponibilidad.
2. **Gestión de recursos:** probabilidades de semanas de caudal alto o bajo, con umbrales definidos usando solo train.
3. **Planificación trimestral:** pronósticos semanales para apoyar decisiones de mediano plazo.
4. **Comunicación del riesgo:** intervalos de predicción para distinguir escenarios de mayor y menor incertidumbre.

El proyecto no reemplazará un sistema oficial de alerta y la agregación semanal no permite emitir alertas sobre el día de una crecida. Será un prototipo académico retrospectivo de planificación trimestral, evaluado con información histórica de CAMELS-PE.

## 13. Supuestos y limitaciones

### Supuestos

- La estación y la cuenca mantienen una definición coherente durante el periodo utilizado.
- Las banderas de calidad permiten distinguir observaciones aceptables de observaciones cuestionables.
- Los forzantes meteorológicos históricos pueden utilizarse como información pasada una vez ocurrida la fecha.
- Los patrones temporales del pasado contienen información útil para el horizonte de hasta 13 semanas, aunque el error puede crecer con la semana de adelanto.
- La selección de cuenca se define antes del entrenamiento final.

### Limitaciones

- El dataset es retrospectivo y no garantiza que todos los forzantes estén disponibles en tiempo real.
- La calidad y cobertura pueden variar entre las 136 cuencas.
- Los eventos extremos son poco frecuentes y pueden producir intervalos mal calibrados.
- El caudal observado puede contener faltantes, revisiones o banderas de control.
- Un buen desempeño en una cuenca no garantiza generalización a las demás.
- El archivo ZIP principal de CAMELS-PE ocupa aproximadamente 386 MB; debe evitarse cargar todo innecesariamente.
- Los atributos o firmas calculados con todo el periodo no deben usarse sin revisar el riesgo de fuga temporal.

## 14. Alcance de la primera entrega

La primera versión del proyecto debe contener:

1. descarga y citación del registro Zenodo;
2. exploración del catálogo de 136 cuencas;
3. criterio reproducible y selección de una cuenca;
4. perfil de calidad de `flow_obs` y `prec_pisco`;
5. baselines de persistencia semanal y naive estacional anual;
6. un modelo estadístico;
7. un modelo de Machine Learning;
8. backtesting walk-forward;
9. cuantiles o intervalos de predicción;
10. análisis de eventos de caudal alto;
11. model card y presentación ejecutiva.

La comparación de las 136 cuencas, los modelos globales y la evaluación de varios productos de precipitación quedarán como extensiones. El objetivo principal es demostrar validación correcta, robustez, reproducibilidad y utilidad para la decisión.

## 15. Formulación resumida para la presentación

### Planteamiento breve

Las variaciones de caudal en las cuencas peruanas pueden generar crecidas, periodos de bajo flujo y problemas de disponibilidad de agua. Este proyecto desarrollará un sistema de forecasting probabilístico para una cuenca de CAMELS-PE, utilizando el historial de caudal y variables hidroclimáticas disponibles hasta el momento de predicción. El sistema se evaluará mediante walk-forward validation y comparará modelos baseline, estadísticos y de Machine Learning.

### Objetivo general breve

Pronosticar el caudal semanal de una cuenca peruana de CAMELS-PE durante las próximas 13 semanas, generando predicciones puntuales y probabilísticas para apoyar la planificación de recursos hídricos a tres meses.

## 16. Referencias

1. Llauca, H., Montesinos-Caceres, C., Gutierrez-Reynaga, M., & Lavado-Casimiro, W. (2026). *CAMELS-PE: Catchment Attributes and Meteorology for Large-sample Studies in Peru*, versión 2.0. Zenodo. [https://doi.org/10.5281/zenodo.23890227](https://doi.org/10.5281/zenodo.23890227).
2. [RCamelsPE: herramientas R para leer, procesar y visualizar CAMELS-PE](https://github.com/hllauca/RCamelsPE).
3. Llauca, H., Montesinos-Caceres, C., Gutierrez-Reynaga, M., & Lavado-Casimiro, W. (2026). *CAMELS-PE: Hydrometeorological time series and catchment attributes for 136 catchments in Peru*. [https://doi.org/10.5194/essd-2026-386](https://doi.org/10.5194/essd-2026-386).
