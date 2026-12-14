# Documentación Técnica: Datos, Contrato de Modelado, Política Anti-Fugas y Validación Temporal

**Proyecto:** Pronóstico Probabilístico Multi-Horizonte de Caudales Semanales — CAMELS-PE v2.0  
**Notebooks de referencia:** [01_exploracion_limpieza.ipynb](../notebooks/01_exploracion_limpieza.ipynb) · [02_modelamiento.ipynb](../notebooks/02_modelamiento.ipynb)  
**Configuración congelada:** [config_reproducibilidad.json](../reports/metrics/config_reproducibilidad.json)

---

## 1. Data Empleada y Depuración Inicial

### 1.1 Fuente primaria y cobertura geográfica
El proyecto utiliza el conjunto hidrológico **CAMELS-PE v2.0** (SENAMHI / Llauca et al.), compuesto por series hidrometeorológicas diarias (`1981–2025`), atributos fisiográficos estáticos y mapas anuales de cobertura de suelo (MapBiomas).

Se seleccionaron **5 estaciones hidrométricas** con alta completitud histórica y coherencia de macrocuenca *(se excluyó `PE_240103` por pertenecer al régimen amazónico de escala distinta)*:

| `gauge_id` | Estación | Cuenca (`name_cat`) | Macrocuenca | Latitud (°) | Longitud (°) | Elevación estación (m s.n.m.) | Cobertura histórica bruta |
|---|---|---|---:|---:|---:|---:|---:|
| `PE_200907` | Racarumi | Cuenca Chancay-Lambayeque | Pacífico | -6.6325 | -79.3167 | 267 | 94.63% |
| `PE_211408` | Condorcerro | Cuenca Santa | Pacífico | -8.6583 | -78.2600 | 455 | 97.59% |
| `PE_220205` | Jesus Tunel | Cuenca Crisnejas | Atlántico | -7.2208 | -78.4117 | 2,571 | 96.99% |
| `PE_4724A3F6` | El Tigre | Cuenca Tumbes | Pacífico | -3.7708 | -80.4567 | 21 | 97.56% |
| `PE_47E9177A` | El Ciruelo | Cuenca Chira | Pacífico | -4.2983 | -80.1533 | 214 | 96.18% |

### 1.2 Control de calidad y eliminación de redundancias (`01_exploracion_limpieza.ipynb`)
1. **Control de calidad del caudal (`QARTOD`):** se adopta `flow_obs_m3s` (caudal volumétrico tras control de calidad en $\text{m}^3/\text{s}$), descartando `flow_obs_raw`, `flow_obs` ($\text{mm/d}$), banderas (`flow_obs_flag`, `flow_obs_qc_test`) y caudales simulados (`flow_sim`, `flow_sim_m3s`).
2. **Eliminación de variables climáticas redundantes por multicolinealidad:**
   - **Precipitación:** se conserva **`prec_pisco`** (*PISCOp v3.0*, producto de referencia observacional de SENAMHI) y se retiran **`prec_chirps`** y **`prec_era5land`** (redundantes con `prec_pisco`, además del sesgo húmedo documentado de ERA5-Land en los Andes y desfase de frontera diaria en CHIRPS).
   - **Evapotranspiración potencial (PET):** se conserva **`pet_hs`** (*Hargreaves–Samani*, referencia sobre PISCOt v1.2) y se retiran **`pet_pt`** y **`pet_ou`**.
3. **Verificación de naturaleza observacional (sin pronósticos futuros):** tanto `prec_pisco` (PISCOp v3.0) como `prec_chirps` y `prec_era5land` son productos **históricos observacionales / de reanálisis** (no proyectan lluvia futura). Por ello, ninguna variable climática futura se utiliza como predictor al momento de evaluar un pronóstico.
4. **Salida de limpieza (`df_sin_redundancia.parquet`):** panel diario continuo validado de `1985-04-01` a `2021-12-31` (`13,424` días × `5` cuencas = **`67,120` filas**, `SHA-256`: `9855abd3f770c224c83a881b0e212fdb98d9d437b7acbb292e8470f50968e4e1`).

### 1.3 Transición fundamentada a frecuencia semanal sin traslape (`freq="7D"`)
En la Sección `2.8`–`2.12` de [02_modelamiento.ipynb](../notebooks/02_modelamiento.ipynb) (conservando intacto el EDA diario `2.1`–`2.7` en `df_eda`), se construyó el dataset semanal **`df_eda_semanal`** y posteriormente **`df_modelo`**:

- **Definición del bloque semanal:** bloques estrictos de **7 días consecutivos sin solapamiento** (`lunes–domingo`, cierre en domingo, `1985-04-07` → `2021-12-26`; se descarta la semana parcial incompleta de 5 días al final de 2021).
- **Criterio de validez del target semanal (`flow_obs_m3s`):** promedio aritmético de los días observados en el bloque únicamente cuando existen **`>= 4` de `7` días reales observados**; en caso contrario se preserva como `NaN` para evitar distorsiones y respetar la prohibición de imputar el target antes del *split*.
- **Impacto estructural medido (`2.8`):** la agregación semanal reduce la volatilidad extrema (por ejemplo, en `PE_220205` la curtosis cae de `56.52` a `13.43` y el `CV` de `1.664` a `1.460`) manteniendo alta persistencia (`ACF lag-1w` entre `0.807` y `0.903`) y el ciclo anual claro en el rezago de `52` semanas (`ACF 52w` entre `0.489` y `0.597`).
- **Descarte de *warm-up* (`52` semanas):** al calcular acumulados climáticos antecedentes de hasta `52` semanas (`1985-04` → `1986-03`), `df_modelo` inicia el `1986-04-06` y cierra el `2021-12-26` (**`1,865` semanas/cuenca × `5` = `9,325` filas**).

---

## 2. Contrato de Datos para el Modelamiento (`df_modelo`)

Congelado en la **Sección 0** y **Sección 2.12** de [02_modelamiento.ipynb](../notebooks/02_modelamiento.ipynb):

| Aspecto | Definición congelada |
|---|---|
| **Archivo fuente** | `../data/procesado/df_sin_redundancia.parquet` |
| **Frecuencia y tamaño** | Semanal no traslapada (`freq="7D"`), **`9,325` filas × `33` columnas** (`1,865` semanas × `5` cuencas, `1986-04-06` → `2021-12-26`) |
| **Identificadores y target (`3`)** | `date` (domingo de cierre del bloque), `gauge_id` (clave de serie) y **`flow_obs_m3s`** ($\text{m}^3/\text{s}$) |
| **Exógenas climáticas `log1p` (`7`)** | `log1p_prec_lag_1w`, `log1p_prec_sum_2w`, `log1p_prec_sum_4w`, `log1p_prec_sum_8w`, `log1p_prec_sum_12w`, `log1p_prec_sum_26w`, `log1p_prec_sum_52w` (acumulados antecedentes estrictos `<= w - 1`) |
| **Exógenas climáticas originales (`4`)** | `pet_mean_4w`, `pet_mean_12w`, `tmean_mean_4w`, `tmean_mean_12w` (`<= w - 1`) |
| **Calendario cíclico semanal (`6`)** | `month_sin`, `month_cos`, `quarter_sin`, `quarter_cos`, `year_sin`, `year_cos` *(se retira `dow_*` por ser constante al cerrar en domingo)* |
| **Atributos estáticos (`7`, solo Global)** | `area`, `perimeter`, `elev_min`, `elev_max`, `elev_mean`, `slope_mean`, `elev_range` |
| **Cobertura anual MapBiomas (`6`, solo Global)** | `forest_perc`, `agricul_perc`, `non_forest_perc`, `non_veget_perc`, `water_perc`, `non_identi_perc` |
| **Nulos en `df_modelo`** | **0% de nulos** en las 32 columnas de fechas, IDs y predictores exógenos; **`1.91%`** (`178/9,325`) en `flow_obs_m3s` |

### Transformación del target (`USE_LOG_TARGET = True`)
En la Sección `2.10`–`2.12` se validó que transformar la variable objetivo mediante $z = \log(1 + y)$:
- Reduce el coeficiente de variación global en **`-72.0%`** (`1.488 → 0.416`; `std`: `116.854 → 1.458`).
- Reduce la asimetría global en **`-88.6%`** (`3.093 → -0.351`).
- Reduce el exceso de curtosis global en **`-97.7%`** (`12.062 → -0.283`), replicándose en todas las estaciones (`-78.9%` a `-98.5%`).

**Regla de retorno físico:** todos los modelos ajustados en escala `log1p` retornan a escala real mediante $\hat{y} = \max(0, \exp(\hat{z}) - 1)$ (`np.clip(np.expm1(ŷ_log), 0.0, None)`), y **todas las métricas puntuales y probabilísticas se evalúan exclusivamente en $\text{m}^3/\text{s}$**. *(Además, la Sección `9.3` confirmó que modelar `log1p(y)` supera a `y` original en Validación: `WAPE_pooled = 38.47%` vs. `50.04%`).*

---

## 3. Metodología de Modelado y Evaluación

### 3.1 Enfoques y estrategia multi-horizonte directa
1. **Individual vs. Global:**
   - **Modelos individuales (1 serie por cuenca):** emplean las `17` exógenas comunes + `26` *features* autorregresivas semanales de caudal construidas dentro de cada *fold*.
   - **Modelos globales (panel conjunto de 5 cuencas):** suman los `7` atributos fisiográficos + `6` coberturas + `gauge_id` categórico (`OneHotEncoder(drop="first")` para `Ridge`, `OrdinalEncoder` para árboles/`categorical_feature` en `LightGBM`).
2. **Estrategia directa multi-horizonte a origen fijo (`H_MAX = 24` semanas):**
   - Cada origen emite un pronóstico completo `h = 1..24` semanas sin recursión ni actualización con observaciones futuras del bloque evaluado.
   - En ML tabular (`build_direct_ml_fold`), los modelos se entrenan apilando horizontes representativos `TRAIN_HORIZONS = (1, 2, 4, 6, 8, 12, 16, 20, 24)` condicionados a la variable `horizon`.
   - Los resultados se reportan globalmente (`h = 1..24`) y en los **4 cortes oficiales**: **`H = 4, 6, 12, 24` semanas** (~1, ~1.5, 3 y 6 meses).

### 3.2 Tres familias de modelos y salidas probabilísticas
- **Baselines (`4`):** `Naive` (última semana), `MovingAverage4w` (media últimas 4 semanas), `SeasonalNaive52` (52 semanas atrás) y `ClimatologiaWOY` (mediana histórica por semana ISO en `train`).
- **Estadísticos (`3`):** `ARIMA(2,1,2)`, `SARIMA(2,0,1)(1,0,1,4)` y `SARIMAX` dinámico armónico (`order=(2,0,1)` con 2 armónicos anuales + `log1p_prec_sum_4w`, `log1p_prec_sum_12w`, `pet_mean_12w` congelados al origen sobre ventana de `260` semanas).
- **Machine Learning (`8` puntuales + cuantiles):** `Ridge`, `RandomForestRegressor`, `XGBRegressor` (GPU CUDA) y `LGBMRegressor` en enfoques `Indiv` y `Global`, optimizados en Validación mediante *Randomized Grid Search* temporal sobre `MASE`.
- **Pronóstico probabilístico (`P05..P95`, intervalos `80%` y `90%`):** intervalos empíricos *train-only* en baselines, intervalos gaussianos en modelos estadísticos y paramétricos en `Ridge`, cuantiles de árboles en `RandomForest`, regresión cuantílica nativa en `XGBoost` (`reg:quantileerror`) y `LightGBM` (`quantile`), más calibración conformal **CQR** (`LightGBMQuantile_CQR`, `CQR_MARGIN_80 = 0.1185`, `CQR_MARGIN_90 = 0.1319` congelados en Validación).

### 3.3 Métricas oficiales
- **Puntuales:** `MAE`, `RMSE`, `MASE` (escala estacional `52` semanas calculada solo con pares reales en `train`), `WAPE_pct` por *fold*, `NSE` por *fold*, y **`WAPE_pooled_pct` / `NSE_pooled`** (agrupando todas las semanas reales evaluadas por cuenca entre *folds* para evitar la distorsión de `NSE` en bloques cortos de estiaje).
- **Probabilísticas:** `CRPS_proxy`, `pinball_mean`, **cobertura empírica al 80% (`[P10, P90]`) y 90% (`[P05, P95]`)**, error de calibración (`cal_err`), ancho medio (`width_80`, `width_90`) y `Winkler Score`.

---

## 4. Criterios Técnicos que Garantizan Cero Fuga de Datos (*Zero Data Leakage*)

La arquitectura de `prepare_fold`, `build_horizon_features` y `build_direct_ml_fold` impone **seis barreras verificables**:

1. **Sin escenario *oracle* climático:**
   - Al evaluar el paso futuro $h \in [1, 24]$, `build_horizon_features` fija primero **`ev[COLS_CLIMA_SHIFT] = np.nan`** y desplaza todas las variables climáticas `shift(h)` semanas. Así, tanto en entrenamiento (`t - h`) como en evaluación (`origin_end`), el modelo solo observa lluvia/PET/temperatura ocurridas **antes del origen de pronóstico** (`<= origin_end`).
2. **Prohibición total de `forward fill` e imputación *train-only* por *fold*:**
   - Nunca se imputa antes de partir los datos. Dentro de cada *fold*, `impute_flow_train_only` ajusta `StandardScaler + KNNImputer(n_neighbors=5)` **exclusivamente sobre `date <= origin_end`** usando el caudal observado en `train` y covariables climáticas completas.
   - En evaluación (`eval_raw`), `flow_hist_imp` se fuerza a `NaN` antes de calcular rezagos, imposibilitando leer valores futuros en `X_eval`.
3. **Separación estricta entre historia para rezagos y target de entrenamiento/puntuación:**
   - La serie imputada `flow_hist_imp` se usa únicamente para que los rezagos (`LAGS_FLOW = (1, 2, 3, 4, 8, 12, 26, 52)` sem) y ventanas móviles (`WINDOWS_FLOW = (4, 12, 26, 52)` sem, desplazadas `shift(horizon)` antes de `rolling`) no pierdan continuidad.
   - Al ajustar (`fit`), solo entran semanas con `flow_obs_m3s` **original observado (`notna`)**.
   - Al evaluar (`val` y `test`), **nunca se imputa ni se puntúa el target**: todas las métricas se calculan exclusivamente sobre la máscara `observed_eval = flow_obs_m3s.notna()`.
4. **Preprocesamiento ajustado exclusivamente en `X_train` (`make_preprocessor`):**
   - `SimpleImputer(strategy="median")`, `StandardScaler()`, `OneHotEncoder` y `OrdinalEncoder` ejecutan `fit_transform` únicamente en `X_train` del *fold* y solo `transform` en `X_eval`.
5. **Hiperparámetros, escalas MASE y márgenes CQR congelados antes del Test:**
   - Todo ajuste de hiperparámetros (`BEST_PARAMS`) y calibración conformal (`CQR_MARGIN_80/90`) ocurre únicamente dentro de `VAL_F1..VAL_F3`.
6. **Auditoría empírica anti-*leakage* aprobada (Celda `4.4`):**
   - Sobre `VAL_F1` (`H_MAX = 24`), se perturbaron **todos los registros futuros (`date >= 2019-02-03`)** fijando `flow_obs_m3s` y `COLS_CLIMA_SHIFT` en `99999.0` y verificando invariancia exacta (`np.array_equal`):
     - Resultado observado: **`Auditoría anti-leakage APROBADA (freq=7D, H_MAX=24 sem, log1p=True) | X_train: (8019, 60) | X_eval: (120, 60) | Observados en eval: 120/120`**.

---

## 5. Diseño de Validación con Ventanas Expansivas (*Walk-Forward*) y Embargo

Para respetar la causalidad cronológica y evitar la fuga entre validación y evaluación final, se implementó el esquema *walk-forward* expansivo (`5.1`–`5.2`):

- **Regla de embargo (`monografia_timeseries_benchmarks.pdf`, §5):** el embargo temporal entre `VAL` y `TEST` debe ser mayor o igual a la dependencia temporal máxima explotada en el horizonte de predicción (`embargo >= H_MAX = 24` semanas).
- **Partición congelada (`1986-04-06` → `2021-12-12`):**

| *Fold* | Etapa | Inicio `train` | Origen (`origin_end`) | Ventana evaluada (`24` sem) | Semanas `train` | Semanas `eval` | Cobertura real obs. |
|---|---|---|---|---|---:|---:|---|
| `VAL_F1` | Validación | `1986-04-06` | `2019-01-27` | `2019-02-03` → `2019-07-14` | 1,713 | 24 | 100.0% en las 5 cuencas |
| `VAL_F2` | Validación | `1986-04-06` | `2019-07-28` | `2019-08-04` → `2020-01-12` | 1,739 | 24 | 100.0% en las 5 cuencas |
| `VAL_F3` | Validación | `1986-04-06` | `2020-01-26` | `2020-02-02` → `2020-07-12` | 1,765 | 24 | 100.0% en las 5 cuencas |
| **EMBARGO** | **Excluido** | — | — | **`2020-07-19` → `2020-12-27`** | — | **24 sem** | **Separación `VAL → TEST`** |
| `TEST_F1` | Test sellado | `1986-04-06` | `2020-12-27` | `2021-01-03` → `2021-06-13` | 1,813 | 24 | 100.0% en las 5 cuencas |
| `TEST_F2` | Test sellado | `1986-04-06` | `2021-06-27` | `2021-07-04` → `2021-12-12` | 1,839 | 24 | 100.0% (4 cuencas), 87.5% (`PE_4724A3F6`) |

![Esquema cronológico walk-forward expansivo y embargo](../reports/figures/fig_5_2_backtesting_walk_forward.png)

*(Nota: la Sección `9.3` confirmó además en Validación que entrenar con ventana expansiva completa `1986–presente` supera a una ventana deslizante de 10 años: `MASE = 0.542` y `WAPE_pooled = 38.47%` frente a `0.689` y `47.60%`).*
