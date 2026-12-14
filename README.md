# Proyecto Final Integrador — Pronóstico Probabilístico Semanal de Caudales (`CAMELS-PE v2.0`)

- Estudiante: Edison Marcelo Moza Reyes

Sistema de pronóstico multi-horizonte semanal (`4, 6, 12 y 24` semanas) con bandas de incertidumbre al **80% (`[P10, P90]`)** y **90% (`[P05, P95]`)** sobre **5 cuencas hidrométricas del Perú** derivadas del dataset **CAMELS-PE v2.0** (SENAMHI / Llauca et al.).

---

## 1. Alcance y Datos

- **Fuente primaria:** CAMELS-PE v2.0 ([`data/CAMELS-PE_v2.0/`](data/CAMELS-PE_v2.0/)) + cartografía departamental del Perú ([`data/geografia_peru/`](data/geografia_peru/)).
- **Cuencas seleccionadas (`5`):**
  - `PE_200907` — Racarumi (Cuenca Chancay-Lambayeque, Pacífico)
  - `PE_211408` — Condorcerro (Cuenca Santa, Pacífico)
  - `PE_220205` — Jesus Tunel (Cuenca Crisnejas, Atlántico)
  - `PE_4724A3F6` — El Tigre (Cuenca Tumbes, Pacífico)
  - `PE_47E9177A` — El Ciruelo (Cuenca Chira, Pacífico)
- **Dataset procesado y modelado:**
  - Salida diaria depurada: [`data/procesado/df_sin_redundancia.parquet`](data/procesado/df_sin_redundancia.parquet) (`67,120` filas, `1985-04-01` → `2021-12-31`, `SHA-256`: `9855abd3f770c224c83a881b0e212fdb98d9d437b7acbb292e8470f50968e4e1`).
  - Dataset de modelado semanal (`df_modelo`, `freq="7D"` sin traslape, bloques lunes–domingo con `>= 4/7` días observados): **`9,325` filas × `33` columnas** (`1,865` semanas/cuenca, `1986-04-06` → `2021-12-26`, **`0%` nulos en predictores** y `1.91%` en `flow_obs_m3s`).

---

## 2. Decisiones Técnicas, Política Anti-Fugas y Validación Temporal

1. **Transformación de variable objetivo (`USE_LOG_TARGET = True`):**
   - El modelado se realiza sobre $\log(1 + y)$ (reduce el `CV` global en `-72.0%`, la asimetría en `-88.6%` y la curtosis en `-97.7%`), con retorno físico obligatorio mediante `np.clip(np.expm1(ŷ_log), 0.0, None)` para reportar **todas las métricas en `m³/s`**.
2. **Cero fuga de datos (*Zero Data Leakage*):**
   - **Sin escenario *oracle*:** `prec_pisco` (PISCOp v3.0) y `pet_hs` son productos observacionales históricos; todo predictor climático se desplaza `shift(h)` semanas hacia `<= origin_end` y se ciega en evaluación.
   - **Prohibido `forward fill`:** dentro de cada *fold*, `KNNImputer(n_neighbors=5)` climático por cuenca y `StandardScaler` se ajustan únicamente sobre `train` (`<= origin_end`); en `VAL` y `TEST` solo se puntúan semanas reales observadas (`observed_eval`).
   - **Auditoría empírica aprobada (`4.4`):** perturbar todo el futuro (`>= eval_start`) con `99999.0` mantiene invariantes bit a bit `X_train (8019, 60)`, `y_train_fit` y `X_eval (120, 60)`.
3. **Validación *walk-forward* expansiva + embargo + Test sellado:**
   - **Validación (`VAL_F1..VAL_F3`):** `2019-02-03` → `2020-07-12` (3 bloques no solapados de `24` semanas).
   - **Embargo temporal (`>= H_MAX`):** **`24` semanas exactas** (`2020-07-19` → `2020-12-27`).
   - **Test sellado (`TEST_F1..TEST_F2`, año `2021`):** `2021-01-03` → `2021-12-12` (2 bloques no solapados de `24` semanas, abierto una sola vez con hiperparámetros congelados).

---

## 3. Modelo Final Seleccionado y Resultados en Test Sellado (`2021`)

Se compararon **15 modelos puntuales** y **16 modelos probabilísticos** de tres familias (`Baselines`, `Estadísticos` `ARIMA`/`SARIMA`/`SARIMAX` armónico y `Machine Learning` `Ridge`/`RandomForest`/`XGBoost`/`LightGBM` Individual y Global + calibración `CQR`).

- **Campeón seleccionado:** **`XGBoost_Global`** (puntual `reg:absoluteerror` + cuantílico `reg:quantileerror`, entrenado con GPU CUDA `tree_method="hist"`).

| Ámbito / Horizonte | `MAE` (`m³/s`) | `RMSE` (`m³/s`) | `MASE` | `WAPE_pooled` | `NSE_pooled` | `CRPS` | Cov. 80% (Ancho) | Cov. 90% (Ancho) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **Validación (`VAL_F1..VAL_F3`, `H=24`)** | 23.874 | 35.816 | 0.560 | 38.93% | 0.533 | — | — | — |
| **Test Sellado Global (`H_MAX = 24`)** | **28.596 ± 26.874** | 46.176 ± 44.782 | **0.620 ± 0.350** | **37.96% ± 5.97%** | **0.489 ± 0.047** | **17.907** | **83.3%** (`99.1`) | **90.4%** (`136.0`) |
| Test — `H = 4` semanas (~1 mes) | 24.770 | 36.561 | 0.487 | 34.35% | 0.110 | — | 82.5% (`61.5`) | 87.5% (`85.3`) |
| Test — `H = 6` semanas (~1.5 meses) | 25.865 | 38.035 | 0.523 | 36.60% | 0.116 | — | 85.0% (`68.8`) | 88.3% (`96.8`) |
| Test — `H = 12` semanas (1 trim.) | 38.405 | 68.822 | 0.746 | 44.50% | 0.510 | — | 82.9% (`103.5`) | 89.7% (`140.2`) |
| Test — `H = 24` semanas (1 sem.) | 29.104 | 54.080 | 0.626 | 37.96% | 0.489 | — | 83.1% (`100.1`) | 90.3% (`137.4`) |

- Frente a los referentes clásicos en Test sellado, `XGBoost_Global` reduce el `WAPE_pooled` en **`-36.5%`** frente a `Naive` (`59.74%`), **`-28.5%`** frente a `SeasonalNaive52` (`53.11%`) y **`-20.8%`** frente a `SARIMAX` (`47.91%`), manteniendo la menor variabilidad entre cuencas (`std = 5.97%`) y cobertura nativa alineada al objetivo `90%`.

---

## 4. Estructura del Proyecto y Entregables

```text
proyecto_de_curso/
├── README.md
├── data/
│   ├── CAMELS-PE_v2.0/                 # Series diarias, atributos y shapefiles originales
│   ├── geografia_peru/                 # Límites departamentales INEI
│   └── procesado/                      # camels_pe_timeseries.parquet & df_sin_redundancia.parquet
├── notebooks/
│   ├── 01_exploracion_limpieza.ipynb   # Limpieza QARTOD, mapas espaciales y control de multicolinealidad
│   ├── 02_modelamiento.ipynb           # EDA diario/semanal, pipeline anti-fuga, backtesting, modelos, CQR y Test
│   └── requirements.txt                # Dependencias fijadas del entorno (Python 3.11)
├── docs/
│   ├── 01_datos_contrato_y_metodologia.md
│   ├── 02_reporte_metricas_modelos.md
│   ├── 03_model_card_y_monitoreo.md
│   └── 04_presentacion_ejecutiva.md
└── reports/
    ├── figures/                        # 8 figuras exportadas de 02_modelamiento.ipynb
    └── metrics/                        # 13 tablas .csv + config_reproducibilidad.json
```

### Índice rápido de documentación
- **Notebooks:** [`01_exploracion_limpieza.ipynb`](notebooks/01_exploracion_limpieza.ipynb) · [`02_modelamiento.ipynb`](notebooks/02_modelamiento.ipynb)
- **Documentación técnica:** [`01_datos_contrato_y_metodologia.md`](docs/01_datos_contrato_y_metodologia.md)
- **Tablas completas de métricas:** [`02_reporte_metricas_modelos.md`](docs/02_reporte_metricas_modelos.md)
- **Model Card y Plan de Monitoreo:** [`03_model_card_y_monitoreo.md`](docs/03_model_card_y_monitoreo.md)
- **Presentación ejecutiva:** [`04_presentacion_ejecutiva.md`](docs/04_presentacion_ejecutiva.md)
- **Trazabilidad y entorno:** [`config_reproducibilidad.json`](reports/metrics/config_reproducibilidad.json) · [`requirements.txt`](notebooks/requirements.txt)

---

## 5. Reproducibilidad y Ejecución

1. Instalar dependencias del entorno desde [`notebooks/requirements.txt`](notebooks/requirements.txt) (entorno ejecutado con Python `3.11.16`, `xgboost==2.1.4`, `lightgbm==4.7.0`, `scikit-learn==1.9.1`, `statsmodels==0.15.0`, `SEED = 42`).
2. Ejecutar [`notebooks/01_exploracion_limpieza.ipynb`](notebooks/01_exploracion_limpieza.ipynb) para regenerar [`data/procesado/df_sin_redundancia.parquet`](data/procesado/df_sin_redundancia.parquet).
3. Ejecutar [`notebooks/02_modelamiento.ipynb`](notebooks/02_modelamiento.ipynb) de inicio a fin para reproducir el EDA diario y semanal, la auditoría anti-fugas, la búsqueda de hiperparámetros en Validación, la evaluación única del Test sellado `2021` y la exportación de métricas en [`reports/metrics/`](reports/metrics/).
