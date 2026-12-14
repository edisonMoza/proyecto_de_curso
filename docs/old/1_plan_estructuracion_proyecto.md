# 1. Plan de estructuración del proyecto de forecasting de caudal (CAMELS-PE v2.0)

> **Estado actual del proyecto:** Etapa de delimitación y selección final de muestra en [01_pipeline.ipynb](../notebooks/01_pipeline.ipynb).  
> **Ponderación y entrega:** 70% de la nota final — cierre de Semana 8 (Clase 8).  
> **Documentos base vinculados:** [planteamiento_metodologico.md](planteamiento_metodologico.md), [diccionario_variables_forecasting_caudal.md](diccionario_variables_forecasting_caudal.md), [planteamiento_problema_objetivos_forecasting_caudal_camels.md](planteamiento_problema_objetivos_forecasting_caudal_camels.md) y [silabo.pdf](../../silabo/silabo.pdf).

---

## 1. Propósito del plan y criterios de aprobación

Este plan define la arquitectura técnica, el paso a paso del notebook [01_pipeline.ipynb](../notebooks/01_pipeline.ipynb), los módulos de código a crear en `proyecto_de_curso/src/` y el mapeo exacto del código de referencia de los 8 notebooks del curso (`notebooks_12122026/course/notebooks/`) que reutilizaremos y adaptaremos para **pronóstico probabilístico de caudal semanal a 13 semanas (~3 meses) en CAMELS-PE v2.0**.

De acuerdo con el sílabo, el criterio profesional de aprobación **no premia la complejidad innecesaria**, sino demostrar:

1. **Validación temporal correcta** (walk-forward sin `random_split` y con bloque de test final sellado consultado una sola vez).
2. **Ausencia demostrada de fuga de información (*data leakage*)** en rezagos, ventanas móviles, escaladores, imputación y covariables hidroclimáticas.
3. **Comparación justa bajo un protocolo común** entre al menos tres familias: *baselines*, modelo estadístico y Machine Learning (opcionalmente Deep Learning solo si una hipótesis y el costo/beneficio lo justifican).
4. **Salida probabilística calibrada**: no basta la predicción puntual (media o mediana); se deben reportar **intervalos de predicción y cuantiles** verificando si realmente contienen los datos observados (cobertura empírica, amplitud, *pinball loss*, *Winkler/Interval Score* y calibración).
5. **Reproducibilidad y modularidad** (código limpio en `src/`, configuración congelada, semillas fijas, pruebas de contrato y trazabilidad de corridas).
6. **Utilidad para la decisión y comunicación ejecutiva** (traducción del error técnico a gestión hídrica, *Model Card*, plan de monitoreo con umbrales/propietario/acciones y presentación ejecutiva).

---

## 2. Mapa de entregables del sílabo vs. artefactos del proyecto

| # | Entregable requerido (Sílabo) | Dónde se construye en `proyecto_de_curso/` | Secciones del notebook que lo sustentan |
|---|---|---|---|
| 1 | Repositorio modular, entorno virtual y documentación | `README.md`, `requirements.txt`, `configs/protocol.yaml`, `src/*.py`, `tests/` | Secciones 0, 1 y 10 |
| 2 | Pipeline de *feature engineering* temporal sin fugas | `src/features.py`, `tests/test_leakage.py` | Sección 4 |
| 3 | Experimento de backtesting (*walk-forward* / CV temporal) | `src/validation.py`, `reports/metrics/fold_metrics.csv` | Sección 5 |
| 4 | Comparación de ≥ 3 familias (baseline, estadístico, ML/DL) | `src/baselines.py`, `src/models_stat.py`, `src/models_ml.py` | Secciones 6 y 7 |
| 5 | Salida probabilística con cuantiles / intervalos y cobertura | `src/probabilistic.py`, `src/metrics.py` | Sección 8 |
| 6 | *Model Card* (supuestos, limitaciones, métricas, monitoreo) | `docs/model_card.md`, `src/monitoring.py` | Secciones 9 y 10 |
| 7 | Presentación ejecutiva (+ video 15 min) traduciendo error a decisión | `reports/presentacion_ejecutiva.*`, gráficos en `reports/` | Sección 10 |

---

## 3. Código y patrones del repositorio del curso (`notebooks_12122026/course/notebooks/`) a reutilizar

Tras analizar los 8 notebooks, módulos auxiliares y protocolos de `notebooks_12122026/course/notebooks/`, este es el inventario exacto de código y prácticas que adaptaremos a CAMELS-PE:

| Referencia en `notebooks_12122026/course/notebooks/` | Componentes clave analizados | Cómo lo adaptamos a nuestro proyecto de caudal |
|---|---|---|
| `01_semana_1_eda_baselines_estacionalidad.ipynb` y `forecast_protocol.py` | `temporal_split`, `seasonal_naive_by_timestamp`, `seasonal_scale_aligned`, `stationarity_report` (ADF + KPSS), STL, ACF/PACF, `mae`, `rmse`, `wape`, `mase`. | EDA hidrológico, descomposición STL semanal (`period=52`), baselines alineados por fecha (atendiendo semana 53) y denominador de MASE calculado únicamente con pares observados en *train* (nunca interpolados). |
| `02_semana_2_arima_estacionariedad_diagnostico.ipynb` y `forecast_protocol.py` | `history_blocks`, `ARIMA`, `ExponentialSmoothing` (ETS), `Theta` (`statsforecast`), selección en validación temporal (no solo AIC/BIC), `acorr_ljungbox`, `jarque_bera`, `het_arch`. | Familia estadística candidata (ETS / SARIMA / Theta semanal) seleccionada por MAE/MASE en validación walk-forward y diagnósticos de residuos (verificando explícitamente no-normalidad y heterocedasticidad). |
| `03_semana_3_sarimax_variables_exogenas.ipynb` y `protocols/03_beijing.yaml` | Matriz de disponibilidad de covariables (*ex-ante* vs. *oracle*), `rolling_origin_folds`, `prepare_fold` (imputación causal *train-only*), `SARIMAX(...).get_forecast(steps=H).conf_int(alpha=...)`, evaluación solo sobre `observed_target`, auditoría de cobertura 95% de intervalos gaussianos. | Matriz formal de disponibilidad de variables CAMELS-PE; evaluación estricta sobre semanas con caudal observado válido (sin puntuar imputados); contraste entre intervalos gaussianos de SARIMA/SARIMAX y su cobertura real (demostrando por qué requieren validación empírica). |
| `04_semana_4_feature_engineering_ml.ipynb` y `protocols/04_bike.yaml` | `make_features` causal (`shift` + `rolling` sobre pasado + `sin`/`cos` cíclicos), exclusión de fugas algebraicas (`casual+registered=cnt`), `build_walk_forward_folds` con embargo, `Pipeline` (`SimpleImputer` + `StandardScaler` solo en train), `Ridge`, `RandomForestRegressor`, `LGBMRegressor`, `permutation_importance`, error en picos vs. valle. | Construcción del *feature store* semanal con rezagos de `flow_obs_m3s`, acumulados antecedentes de `prec_pisco`, `pet_hs`, `tmean` y calendario cíclico (`week_sin`/`week_cos`); exclusión de `flow_sim`, `flow_obs_raw` y clima futuro; pruebas unitarias anti-leakage; evaluación segmentada por caudal alto vs. estiaje. |
| `05_semana_5_modelos_globales_cross_learning.ipynb` y `electricity_global/` | Modularización (`config.py`, `data.py`, `features.py`, `models.py`, `metrics.py`, `inference.py`, `artifacts.py`), métricas `MASE_macro` y `WAPE_pct` por cociente de sumas, separación entre generalización temporal y *cold-start*. | Plantilla de arquitectura modular para `proyecto_de_curso/src/`. Si se incluye extensión multi-cuenca (las 6 estaciones prefiltradas), reportar métricas por cuenca + macro sin mezclar soportes. |
| `06_semana_6_deep_learning_lstm.ipynb` (`opsd_lstm/`) y `07_semana_7_transformers_transfer_sensores.ipynb` (`pems_transfer/`) | Contraste pronóstico directo vs. recursivo (`recursion.py`), registro de tiempo de entrenamiento y tabla precisión vs. costo computacional. | Criterio explícito de escalamiento: el escenario principal usa **pronóstico directo multi-horizonte (`h=1..13`)** con origen fijo. Se documenta costo computacional (segundos de ajuste) de cada familia; Deep Learning solo se evaluaría como extensión si los datos y la mejora esperada lo justifican. |
| `08_semana_8_forecasting_probabilistico_mlops.ipynb`, `m3_probabilistic/` y `protocols/08_m3.yaml` | `direct_lagged_features` (`forecast_protocol.py`), `empirical_naive_quantiles` (`baselines.py`), `fit_direct_lightgbm` (`direct.py` con `LGBMRegressor(objective="quantile", alpha=q)`), `ordered_quantiles`, `pinball`, `prob_metrics` (`CRPS_proxy`, `coverage_80`, `width_80`), *reliability diagram*, `psi` (`monitoring.py`), simulación de *drift*, tabla de alertas y `model_card`. | **Núcleo del motor probabilístico y MLOps del proyecto:** modelos directos por horizonte `h=1..13` y cuantil `P05/P10/P25/P50/P75/P90/P95`, baseline probabilístico empírico, ordenamiento y cota de no-negatividad (`>= 0`), calibración y recalibración conformal si hay subcobertura, simulación de *drift* hidrológico con PSI y *Model Card*. |
| `experiment_results.py` | `start_run`, `finish_run`, hash SHA-256 de datos, captura de versiones de paquetes y commit git, persistencia JSON de métricas y predicciones. | Trazabilidad reproducible de los experimentos en `proyecto_de_curso/reports/metrics/` y validación de que las cifras citadas en la presentación provienen de corridas verificadas. |

---

## 4. Decisiones clave a cerrar en la etapa actual (Delimitación)

Antes de escribir código de modelado, en [01_pipeline.ipynb](../notebooks/01_pipeline.ipynb) debemos cerrar y congelar **cinco definiciones** (actualmente abiertas tras la exploración inicial):

1. **Unidad de análisis principal (1 cuenca vs. panel de 6 estaciones):**
   - Actualmente el notebook prefiltró 6 estaciones (`PE_200907`, `PE_211408`, `PE_220205`, `PE_240103`, `PE_4724A3F6`, `PE_47E9177A`) entre `1985–2022`.
   - **Recomendación alineada con [planteamiento_metodologico.md](planteamiento_metodologico.md):** congelar **una cuenca principal** seleccionada con criterio objetivo sobre datos diarios (menor porcentaje de faltantes, ausencia de *gaps* consecutivos largos, mayor número de semanas 7/7 válidas, banderas QARTOD limpias y régimen hidrológico representativo, p. ej. auditar `PE_220205` vs. `PE_4724A3F6` vs. `PE_240103`). Dejar el panel de las 6 estaciones como **extensión opcional** (o validación de sensibilidad multi-cuenca), evitando mezclar ambos objetivos en la primera entrega.
2. **Auditoría previa de banderas de calidad (`flow_obs_flag` y `flow_obs_qc_test`):**
   - En la celda 25 actual de `01_pipeline.ipynb` se eliminan `flow_obs_flag` y `flow_obs_qc_test` antes de auditar las estaciones elegidas.
   - **Corrección requerida:** auditar el conteo de banderas (`1=pasa`, `3=sospechoso conservado`, `4=falla removida`, `9=faltante`) en las estaciones candidatas **antes** de descartar esas columnas, para decidir si los registros `flag=3` requieren análisis de sensibilidad.
3. **Target definitivo, unidad y regla de agregación semanal:**
   - **Target:** `flow_obs_m3s` (caudal volumétrico en `m³/s`, útil para gestión hídrica/reservorios; documentar conversión a volumen semanal `volumen_m3 = 86_400 * sum(flow_diario)` si aplica).
   - **Frecuencia modelada:** semanal (definir ancla semanal fija, p. ej. `W-SUN` lunes a domingo, documentando el desfase entre día calendario 00:00–24:00 de caudal, día meteorológico 07:00–07:00 de PISCO y UTC de ERA5-Land).
   - **Regla de validez semanal:** primario `7/7` días válidos de `flow_obs_m3s` (evaluar `6/7` como sensibilidad); nunca imputar semanas faltantes en los bloques de evaluación.
   - **Horizonte fijo:** `H = 13` semanas por origen (aproximación operativa a 3 meses), corrigiendo la nota antigua de la celda 37 que mencionaba 1 a 7 días.
4. **Política de covariables y atributos anuales (anti-leakage):**
   - Excluir `flow_sim`, `flow_sim_m3s`, `flow_obs_raw` y `flow_obs` (mm/día redundante) como features del modelo principal.
   - Prohibir precipitación/PET/temperatura observadas del futuro (`t+1 ... t+13`); usar solo rezagos y acumulados estrictamente `≤ t`.
   - En uso de suelo anual (`*_perc`, `land_dominant_class`): **no aplicar `bfill()`** (usa información del futuro para 1981–1984) y, en modelo de una sola cuenca, excluir atributos topográficos estáticos (constantes) y verificar si el uso de suelo anual se excluye o se usa con retardo de publicación (`año - 1`).
5. **Partición cronológica y test sellado:**
   - Definir fechas exactas de **Train inicial**, **Validación Walk-Forward** (múltiples orígenes cubriendo épocas húmedas y secas, p. ej. 8 a 12 orígenes espaciados) y **Test final sellado** (últimos 1–2 años hidrológicos completos, consultado una sola vez al finalizar la selección de modelos).

---

## 5. Marco obligatorio de evaluación probabilística e intervalos de predicción

Uno de los pilares del proyecto (Semana 8 del sílabo y requisito explícito de nuestro diseño) es que **no basta reportar la predicción puntual (media o P50)**. En gestión de recursos hídricos, la incertidumbre determina el riesgo de déficit (estiaje) y de excedencia (avenidas). Por ello, todo modelo evaluado deberá reportar **intervalos de predicción** (no confundir con intervalos de confianza de la media muestral) y demostrar empíricamente si contienen los datos observados.

### 5.1 Niveles de cuantiles e intervalos a producir

Para cada origen `t` y cada semana de adelanto `h ∈ {1, ..., 13}`:
- **Cuantiles mínimos:** `P05, P10, P25, P50, P75, P90, P95` (o al menos los 5 cuantiles del curso `P10, P25, P50, P75, P90` más `P05/P95` para el intervalo al 90%).
- **Intervalos centrales:**
  - **IC/IP 80% nominal:** `[P10, P90]` (análogo directo al notebook 8 del curso).
  - **IC/IP 90% nominal:** `[P05, P95]` (útil para planificación conservadora de crecidas/estiaje).
- **Restricciones físicas auditadas:**
  - **No negatividad:** truncar límite inferior en `0` (`q = max(q, 0)`) dado que el caudal físico es `≥ 0`, documentando cuántos valores se truncaron.
  - **No cruce de cuantiles:** verificar porcentaje de cruces antes de `ordered_quantiles` y aplicar ordenamiento fila a fila documentando su efecto.

### 5.2 Batería de métricas probabilísticas (calibración + agudeza + regla propia)

| Dimensión | Métrica | Fórmula / definición | Pregunta que responde |
|---|---|---|---|
| **Calibración de intervalo** | **Cobertura empírica (PICP)** al 80% y 90% | $\text{PICP}_{1-\alpha} = \frac{1}{N}\sum_{i=1}^N \mathbb{1}(L_i \le y_i \le U_i)$ | ¿El intervalo contiene los caudales observados con la frecuencia prometida (80% / 90%)? |
| **Error de calibración** | **ACE / Desviación de cobertura** | $\text{PICP}_{1-\alpha} - (1-\alpha)$ | ¿El intervalo subcubre (riesgo subestimado, `< 0`) o sobrecubre (demasiado conservador, `> 0`)? |
| **Calibración por cuantil** | **Frecuencia empírica por $\tau$** (*Reliability Diagram*) | $\hat{F}(\tau) = \frac{1}{N}\sum \mathbb{1}(y_i \le \hat{q}_{i,\tau})$ vs. $\tau$ | ¿Cada cuantil (`P10..P90`) está bien calibrado individualmente o solo se compensan las colas? |
| **Agudeza (*Sharpness*)** | **Ancho medio (MPIW / `width_80`, `width_90`)** y **Ancho relativo (PINAW)** | $\text{MPIW} = \frac{1}{N}\sum (U_i - L_i)$ en `m³/s`; $\text{PINAW} = \frac{\text{MPIW}}{\bar{y}_{\text{train}}}$ o sobre rango | ¿Qué tan estrecho y accionable es el intervalo? (Un intervalo gigantesco cubre 100% pero es inútil). |
| **Regla propia de intervalo** | **Winkler Score / Interval Score (IS)** | $S_\alpha(L,U;y) = (U-L) + \frac{2}{\alpha}(L-y)_+ + \frac{2}{\alpha}(y-U)_+$ | ¿Qué modelo logra el mejor equilibrio entre intervalo estrecho y baja penalización por observaciones fuera de banda? |
| **Regla propia de cuantiles** | **Pinball Loss** por $\tau$ y **`CRPS_proxy`** | $L_\tau(y,\hat{q}) = \max(\tau(y-\hat{q}), (\tau-1)(y-\hat{q}))$; $\text{CRPS}_{\text{proxy}} = 2\,\overline{L_\tau}$ | ¿Qué modelo produce la distribución predictiva global más precisa? (Compatible con `m3_probabilistic/probabilistic.py`). |
| **Desagregación crítica** | **Cobertura y ancho condicionales** | PICP, MPIW y Winkler desagregados por: (a) horizonte `h=1..13`, (b) época húmeda vs. seca, (c) caudal alto (`y > P90/P95` de train) | ¿Los intervalos fallan precisamente cuando más importan (semanas de avenida o horizontes largos `h=9..13`)? |

### 5.3 Cómo generará intervalos cada familia y cómo corregir subcobertura

1. **Baseline probabilístico (`EmpiricalSeasonalNaive`):** mediana/punto estacional semanal + cuantiles empíricos de los errores históricos del baseline estimados por horizonte `h` (o estacionales) solo en *train* (adaptando `m3_probabilistic/baselines.py`).
2. **Modelo estadístico (ETS / SARIMA):** intervalos analíticos (`get_forecast(steps=13).conf_int(alpha=0.20)` y `alpha=0.10`), auditando explícitamente si el supuesto gaussiano se cumple (Jarque–Bera + ARCH) o produce subcobertura como en la Semana 3 del curso.
3. **Machine Learning cuantílico (`LightGBMQuantile` directo):** ajuste directo por horizonte `h=1..13` y cuantil $\tau$ usando `LGBMRegressor(objective="quantile", alpha=tau)` (adaptando `m3_probabilistic/direct.py`).
4. **Recalibración con *Conformal Prediction* (Split Conformal / CQR — Conformalized Quantile Regression):** si en validación *walk-forward* los intervalos del modelo ganador se desvían de la cobertura nominal (p. ej. cobertura < 75% para nominal 80%), se ajusta un margen de no-conformidad por horizonte sobre los residuos de validación (nunca sobre el test sellado) y se evalúa su ganancia en cobertura y Winkler Score en el test final.

---

## 6. Secuencia paso a paso del proyecto y del notebook (`01_pipeline.ipynb`)

El notebook `01_pipeline.ipynb` funcionará como el **cuaderno maestro narrativo y ejecutable**, avanzando ordenadamente por secciones. A medida que cada bloque madure, su lógica reusable pasará a `proyecto_de_curso/src/` (siguiendo el patrón de modularización de las semanas 5–8 del curso).

### Mapa de secciones paso a paso

| Sección | Nombre de la etapa | Estado | Entregable clave / Criterio de salida (*Definition of Done*) |
|---|---|---|---|
| **Sección 0** | Resumen ejecutivo y contrato del pronóstico | **En curso** | Tabla de contrato congelada: decisión de negocio, cuenca(s), target (`flow_obs_m3s`), frecuencia semanal, horizonte `H=13`, regla de origen fijo, métricas puntuales y probabilísticas. |
| **Sección 1** | Procedencia, auditoría de calidad y selección definitiva de cuenca(s) | **En curso** (Celdas 0–37 ya exploradas) | Auditoría de `flow_obs_flag` y *gaps* diarios consecutivos en las 6 candidatas; conteo de semanas válidas `7/7` y `6/7`; decisión documentada y congelada de la cuenca principal y rango de años; construcción de la serie semanal limpia. |
| **Sección 2** | EDA hidrológico sobre la serie semanal (y diagnóstico diario de contexto) | Pendiente | Hidrograma completo + zoom de avenidas; distribución y asimetría (`log1p`); perfil estacional por semana del año y curva de duración de caudales; descomposición STL (`period=52`); ACF/PACF; tests ADF/KPSS; relación rezagada con `prec_pisco`, `pet_hs` y `tmean`. |
| **Sección 3** | Matriz de disponibilidad de covariables y política anti-leakage | Pendiente | Tabla formal de disponibilidad ex-ante por cada una de las 30+ variables; justificación de exclusiones (`flow_sim`, clima futuro, `bfill` de uso de suelo); especificación de ventanas causales. |
| **Sección 4** | *Feature engineering* temporal causal y auditoría anti-leakage | Pendiente | Constructor causal por horizonte `h=1..13` (anclado a `t`); rezagos de caudal (`1, 2, 4, 13, 26, 52` sem), estadísticas móviles desplazadas (`4, 13, 26` sem), acumulados antecedentes de lluvia/PET/temperatura, codificación cíclica semanal (`sin`/`cos`); **pruebas automáticas de no-leakage** (alterar futuro en test no cambia features). |
| **Sección 5** | Diseño de *backtesting* (*walk-forward*) y partición sellada | Pendiente | Diagrama cronológico de partición: Train expansivo/deslizante + `K` orígenes *walk-forward* de validación (`H=13` c/u, cubriendo avenidas y estiaje) + bloque final de Test sellado; tabla con fechas exactas, tamaños y cobertura real por fold. |
| **Sección 6** | Baselines obligatorios (puntuales y probabilísticos) | Pendiente | Evaluación bajo protocolo idéntico de: (1) Persistencia semanal, (2) *Seasonal Naive* anual (~52 sem alineado por fecha), (3) Climatología semanal (*train-only*), (4) `EmpiricalSeasonalNaive` para cuantiles P10/P50/P90 y P05/P95. Escala MASE calculada solo en *train*. |
| **Sección 7** | Modelado comparativo: Familia Estadística vs. Machine Learning | Pendiente | **Familia Estadística:** ETS semanal y SARIMA semanal (y opcionalmente Theta / SARIMAX solo con rezagos exógenos legítimos). **Familia ML:** Ridge/ElasticNet (baseline lineal con features) + LightGBM directo (`h=1..13`) + XGBoost o Random Forest. Comparación unificada por fold, por semana de adelanto (`h=1..13`), por régimen (caudal alto > P90/P95 de train) y tiempo de ajuste. Selección de campeón **solo en validación**. |
| **Sección 8** | Forecasting probabilístico, intervalos de predicción y calibración | Pendiente | Generación de cuantiles (`P05, P10, P25, P50, P75, P90, P95`) para baseline empírico, modelo estadístico (`conf_int`) y ML cuantílico (`LightGBMQuantile` directo + recalibración *Conformal/CQR* si aplica). Tabla completa de **Cobertura (PICP 80% y 90%), Error de Calibración, Ancho medio/relativo, Winkler Score, Pinball Loss y `CRPS_proxy`**, *Reliability Diagram*, gráfico de bandas con observaciones reales dentro/fuera y desglose de cobertura por horizonte `h=1..13` y época húmeda/seca. |
| **Sección 9** | Evaluación final en Test sellado, diagnóstico de residuos, robustez y sensibilidad | Pendiente | Apertura **única** del bloque Test sellado para el modelo seleccionado y los referentes; diagnóstico de residuos (Ljung–Box, Jarque–Bera, ARCH, sesgo por horizonte y nivel); análisis de sensibilidad (p. ej. con vs. sin precipitación antecedente, `7/7` vs. `6/7` días válidos, `prec_pisco` vs. `prec_chirps` o transformación `log1p`); reporte de costo computacional. |
| **Sección 10** | Monitoreo (Drift/PSI), *Model Card*, recomendación ejecutiva y reproducibilidad | Pendiente | Simulación de *drift* hidrológico (+20% / cambio de régimen) con cálculo de **PSI**, tabla de gobierno con umbrales explícitos (`MAE drift`, cobertura P10–P90, `PSI`, frescura), propietario y acciones; **Model Card** completa; traducción ejecutiva del error (`m³/s`, volumen semanal y cobertura de intervalos) a decisión hídrica; guardado de artefactos de corrida (`metrics.json`, `fold_metrics.csv`, entorno y versiones). |

---

## 7. Arquitectura modular objetivo del repositorio (`proyecto_de_curso/`)

Para cumplir el **Entregable 1** del sílabo (estructura modular, entorno virtual y documentación), conforme avancemos en el notebook iremos extrayendo las funciones verificadas a esta estructura:

```text
proyecto_de_curso/
├── README.md                          # Instalación, entorno virtual, comandos de ejecución y resumen
├── requirements.txt                   # Dependencias congeladas (pandas, numpy, statsmodels, lightgbm, etc.)
├── configs/
│   └── protocol.yaml                  # Contrato congelado: cuenca, fechas, H=13, cuantiles, folds, semilla
├── data/
│   └── CAMELS-PE_v2.0/                # Datos crudos (no versionados en git; trazabilidad por SHA-256)
├── docs/
│   ├── 1_plan_estructuracion_proyecto.md
│   ├── diccionario_variables_forecasting_caudal.md
│   ├── planteamiento_metodologico.md
│   ├── planteamiento_problema_objetivos_forecasting_caudal_camels.md
│   └── model_card.md                  # Model Card final del proyecto (Entregable 6)
├── notebooks/
│   └── 01_pipeline.ipynb              # Notebook integrador paso a paso (orquestación + narrativa + gráficos)
├── src/
│   ├── __init__.py
│   ├── config.py                      # Carga de protocol.yaml, rutas portables y semillas
│   ├── data.py                        # Carga CAMELS-PE, auditoría de banderas QARTOD y agregación semanal
│   ├── features.py                    # Features causales ancladas al origen t por horizonte h=1..13
│   ├── validation.py                  # Splits walk-forward, embargo, test sellado y contratos anti-leakage
│   ├── baselines.py                   # Persistencia, SeasonalNaive alineado por fecha, Climatología y EmpiricalNaive
│   ├── models_stat.py                 # ETS, SARIMA, Theta y extracción de intervalos analíticos
│   ├── models_ml.py                   # Ridge, LightGBM directo puntual y cuantílico, recalibración conformal
│   ├── metrics.py                     # MAE, RMSE, MASE, WAPE, NSE, KGE, PBIAS + métricas de eventos altos
│   ├── probabilistic.py               # Pinball, CRPS_proxy, PICP/cobertura, MPIW/PINAW, Winkler, ordenamiento
│   ├── monitoring.py                  # PSI, simulación de drift, reglas y alertas
│   └── artifacts.py                   # Guardado reproducible de métricas, entorno y muestras (estilo experiment_results.py)
├── tests/
│   ├── test_leakage.py                # Alterar futuro en test no cambia features ni entrenamiento
│   ├── test_probabilistic.py          # No-negatividad, no-cruce, propiedades de pinball/cobertura/Winkler
│   └── test_validation.py             # Orden cronológico estricto y ausencia de solapamiento train/test
└── reports/
    ├── eda/                           # Figuras EDA y diagnósticos
    ├── metrics/                       # Tablas comparativas (.csv / .json) para la presentación
    └── presentacion_ejecutiva/        # Diapositivas y guion del video de 15 min (Entregable 7)
```

---

## 8. Plan de trabajo por iteraciones hasta la entrega (Semana 8)

1. **Iteración 1 — Cierre de delimitación (Actual):**
   - Auditar `flow_obs_flag`, *gaps* consecutivos y semanas `7/7` vs. `6/7` en las 6 estaciones candidatas.
   - Congelar cuenca principal, periodo, unidad `flow_obs_m3s`, regla semanal y `configs/protocol.yaml`.
   - Completar **Secciones 0 y 1** en `01_pipeline.ipynb` y crear `src/config.py` + `src/data.py`.
2. **Iteración 2 — EDA hidrológico y Feature Engineering anti-leakage:**
   - Completar **Secciones 2, 3 y 4** en `01_pipeline.ipynb`.
   - Implementar `src/features.py`, `src/validation.py` y aprobar `tests/test_leakage.py`.
3. **Iteración 3 — Backtesting, Baselines y 3 familias de modelos:**
   - Completar **Secciones 5, 6 y 7** en `01_pipeline.ipynb`.
   - Implementar `src/baselines.py`, `src/models_stat.py`, `src/models_ml.py` y `src/metrics.py`.
   - Seleccionar candidato ganador estrictamente en validación *walk-forward*.
4. **Iteración 4 — Motor probabilístico, cobertura y calibración:**
   - Completar **Sección 8** en `01_pipeline.ipynb` y `src/probabilistic.py`.
   - Comparar cobertura empírica (80% y 90%), amplitud, Winkler Score, Pinball Loss, `CRPS_proxy` y *reliability diagram* por horizonte (`h=1..13`) y por régimen de caudal; aplicar recalibración conformal si hay subcobertura.
5. **Iteración 5 — Evaluación final en Test sellado, diagnósticos, MLOps y empaquetado:**
   - Completar **Secciones 9 y 10** en `01_pipeline.ipynb`, `src/monitoring.py`, `src/artifacts.py` y `docs/model_card.md`.
   - Preparar `README.md`, `requirements.txt`, pruebas completas (`pytest`) y presentación ejecutiva + video de 15 minutos cubriendo: datos, escenario de comparación, mejor modelo, tabla y gráficos de resultados (incluyendo intervalos y cobertura) y conclusiones operativas.
