# Model Card — Pronóstico Semanal Probabilístico de Caudales (`XGBoost_Global`, CAMELS-PE v2.0)

- **Modelo final seleccionado:** **`XGBoost_Global`** (puntual + cuantílico `reg:quantileerror` para intervalos `P05..P95`)
- **Versión:** `v1.0.0` (semanal `freq="7D"`)
- **Fecha de generación:** 2026-12-14 15:13:15
- **Referentes evaluados en paralelo:** `LightGBMQuantile_CQR` (calibración conformal) y `RandomForest_Global` / `ClimatologiaWOY`

---

## 1. Propósito, uso previsto y criterio de selección
- **Uso previsto:** Pronóstico multi-horizonte semanal de caudales medios (`m³/s`) a **`4, 6, 12 y 24` semanas** (`H_MAX = 24` semanas) con bandas de incertidumbre al **80% (`[P10, P90]`)** y **90% (`[P05, P95]`)** para planificación hídrica y gestión operativa en 5 cuencas peruanas.
- **Por qué se selecciona `XGBoost_Global`:** En Test sellado (`2021`), logra simultáneamente el **menor error `MASE` (`0.620`)**, el **menor `WAPE_pooled` (`37.96% ± 5.97%`)** con la menor dispersión entre cuencas, y una **cobertura empírica nativa bien calibrada** (`83.3%` al 80% y `90.4%` al 90% con ancho compacto de `136.0 m³/s`).
- **Usos NO recomendados:** Alertas rápidas de crecidas repentinas o eventos extremos diarios/horarios (la agregación semanal de 7 días atenúa picos intradiarios/diarios), ni operación sin monitoreo cuando ocurran anomalías climáticas extremas sin pronóstico meteorológico externo (NWP).

---

## 2. Datos y cobertura
- **Dataset fuente:** CAMELS-PE v2.0 (`../data/procesado/df_sin_redundancia.parquet`, QC QARTOD de SENAMHI + clima PISCOp v3.0 / PISCOt v1.2 + atributos estáticos topográficos y cobertura anual MapBiomas).
- **Cuencas modeladas (5):** `PE_200907`, `PE_211408`, `PE_220205`, `PE_4724A3F6`, `PE_47E9177A`.
- **Frecuencia y rango efectivo:** Bloques semanales de 7 días sin traslape (`freq="7D"`, lunes–domingo, validando `>= 4/7` días observados), `1986-04-06` → `2021-12-26` (**`9,325` filas × `33` columnas** tras `52` semanas de *warm-up*; `1.91%` faltantes en target y `0%` en exógenas).
- **Transformación de entrenamiento:** `log1p(flow_obs_m3s)` (`USE_LOG_TARGET = True`), con retorno físico obligatorio a `m³/s` mediante `np.clip(np.expm1(ŷ_log), 0.0, None)`.

---

## 3. Protocolo anti-leakage y diseño de backtesting
- **Sin escenario *oracle*:** `PISCOp v3.0` es un producto observacional histórico (no proyecta lluvia futura). Toda covariable climática antecedente y todo rezago de caudal (`1, 2, 3, 4, 8, 12, 26, 52` semanas) se desplaza `>= horizon` semanas dentro de cada *fold* hacia `<= origin_end`.
- **Sin `forward fill` ni fuga de imputación:** los huecos históricos del target se reconstruyen solo en `train_fold` mediante `KNNImputer(n_neighbors=5)` climático por cuenca; en validación y test solo se puntúan semanas reales observadas (`observed_eval`).
- **Partición temporal *walk-forward* expansiva:**
  - **Validación (`VAL_F1..VAL_F3`):** `2019-02-03` → `2020-07-12` (3 bloques no solapados de `24` semanas).
  - **Embargo temporal (`>= H_MAX`):** **`24` semanas** (`2020-07-19` → `2020-12-27`).
  - **Test final sellado (`TEST_F1..TEST_F2`):** `2021-01-03` → `2021-12-12` (2 bloques no solapados de `24` semanas).

---

## 4. Hiperparámetros congelados del modelo seleccionado (`XGBoost_Global`)
- **Hardware y backend:** `XGBRegressor(tree_method="hist", device="cuda")`
- **Hiperparámetros puntuales (`BEST_PARAMS[("Global", "XGBoost")]`):** `{'subsample': 0.75, 'reg_lambda': 15.0, 'reg_alpha': 2.0, 'objective': 'reg:absoluteerror', 'n_estimators': 200, 'min_child_weight': 15, 'max_depth': 6, 'learning_rate': 0.02, 'colsample_bytree': 0.75}`
- **Intervalos cuantílicos:** 7 modelos `XGBRegressor(objective="reg:quantileerror", quantile_alpha=q)` para `q ∈ {0.05, 0.10, 0.25, 0.50, 0.75, 0.90, 0.95}` en `log1p(y)` → `expm1()` + ordenamiento monótono no negativo.
- *(Referente conformal adicional auditado en `8.2`: `LightGBMQuantile_CQR` con `CQR_MARGIN_80 = 0.1185`, `CQR_MARGIN_90 = 0.1319`).*

---

## 5. Desempeño medido de `XGBoost_Global` en Validación y Test sellado (`m³/s`)

### 5.1 Resumen global (`H_MAX = 24` semanas)
- **Validación (`VAL_F1..VAL_F3`):** `MAE = 23.874` | `RMSE = 35.816` | `MASE = 0.560` | `WAPE_pooled = 38.93%` | `NSE_pooled = 0.533`.
- **Test sellado puntual (`TEST_F1..TEST_F2`, 2021):** `MAE = 28.596 ± 26.874 m³/s` | `RMSE = 46.176 ± 44.782 m³/s` | `MASE = 0.620 ± 0.350` | `WAPE_pooled = 37.96% ± 5.97%` | `NSE_pooled = 0.489 ± 0.047`.
- **Test sellado probabilístico (`XGBoost_Global` cuantílico):** `CRPS_proxy = 17.907 ± 16.638` | `Cov 80% = 0.833 ± 0.113` (`width = 99.06 m³/s`, `Winkler = 149.38`) | `Cov 90% = 0.904 ± 0.090` (`width = 136.03 m³/s`, `Winkler = 189.38`).

### 5.2 Desempeño de `XGBoost_Global` por horizonte oficial (`H = 4, 6, 12, 24` semanas)
| H_semanas | model | MAE | RMSE | MASE | WAPE_pooled_pct | NSE_pooled | cov80 | width80_m3s | cov90 | width90_m3s |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | XGBoost_Global | 24.77 | 36.561 | 0.487 | 34.35 | 0.11 | 0.825 | 61.46 | 0.875 | 85.3 |
| 6 | XGBoost_Global | 25.865 | 38.035 | 0.523 | 36.6 | 0.116 | 0.85 | 68.81 | 0.883 | 96.75 |
| 12 | XGBoost_Global | 38.405 | 68.822 | 0.746 | 44.5 | 0.51 | 0.829 | 103.46 | 0.897 | 140.17 |
| 24 | XGBoost_Global | 29.104 | 54.08 | 0.626 | 37.96 | 0.489 | 0.831 | 100.06 | 0.903 | 137.37 |

### 5.3 Comparativa puntual de todos los modelos en Test sellado (`mean ± std`)
| model | MAE_mean_std | MASE_mean_std | WAPE_pooled_mean_std | NSE_pooled_mean_std |
| --- | --- | --- | --- | --- |
| XGBoost_Global | 28.60 ± 26.87 | 0.620 ± 0.350 | 37.96% ± 5.97% | 0.489 ± 0.047 |
| RandomForest_Global | 29.41 ± 27.35 | 0.637 ± 0.355 | 39.58% ± 8.02% | 0.504 ± 0.102 |
| XGBoost_Indiv | 27.67 ± 24.75 | 0.637 ± 0.375 | 39.17% ± 9.61% | 0.474 ± 0.146 |
| RandomForest_Indiv | 28.16 ± 25.60 | 0.644 ± 0.412 | 39.08% ± 8.69% | 0.435 ± 0.154 |
| ClimatologiaWOY | 28.26 ± 25.35 | 0.654 ± 0.372 | 40.66% ± 11.15% | 0.491 ± 0.159 |
| LightGBM_Global | 29.83 ± 26.90 | 0.654 ± 0.353 | 40.33% ± 8.07% | 0.462 ± 0.126 |
| LightGBM_Indiv | 29.81 ± 27.59 | 0.666 ± 0.408 | 41.00% ± 9.51% | 0.428 ± 0.213 |
| Ridge_Indiv | 30.30 ± 26.50 | 0.699 ± 0.448 | 42.54% ± 10.60% | 0.369 ± 0.227 |
| Ridge_Global | 35.95 ± 34.14 | 0.787 ± 0.468 | 47.94% ± 7.41% | 0.297 ± 0.089 |
| SARIMAX | 37.16 ± 38.08 | 0.790 ± 0.592 | 47.91% ± 8.10% | 0.231 ± 0.282 |
| SeasonalNaive52 | 39.81 ± 37.60 | 0.862 ± 0.523 | 53.11% ± 10.11% | 0.189 ± 0.157 |
| ARIMA | 41.79 ± 37.79 | 0.931 ± 0.541 | 58.56% ± 16.12% | 0.041 ± 0.289 |
| Naive | 44.26 ± 38.17 | 0.950 ± 0.492 | 59.74% ± 14.55% | 0.039 ± 0.281 |
| SARIMA | 43.74 ± 40.58 | 0.958 ± 0.664 | 57.90% ± 11.52% | -0.025 ± 0.310 |
| MovingAverage4w | 50.72 ± 49.71 | 1.024 ± 0.593 | 63.52% ± 16.97% | -0.008 ± 0.300 |

### 5.4 Comparativa de intervalos 80% y 90% de todos los modelos en Test sellado (`mean ± std`)
| model | CRPS_mean_std | Cov80_mean_std | Width80_mean | Cov90_mean_std | Width90_mean |
| --- | --- | --- | --- | --- | --- |
| XGBoost_Indiv | 16.23 ± 14.36 | 0.754 ± 0.155 | 89.44 | 0.887 ± 0.124 | 120.36 |
| ClimatologiaWOY | 17.34 ± 15.60 | 0.797 ± 0.173 | 105.6 | 0.882 ± 0.125 | 135.35 |
| LightGBMQuantile_CQR | 17.54 ± 15.37 | 0.788 ± 0.175 | 97.74 | 0.908 ± 0.083 | 129.74 |
| LightGBM_Global | 17.67 ± 15.11 | 0.691 ± 0.241 | 79.36 | 0.833 ± 0.187 | 107.69 |
| XGBoost_Global | 17.91 ± 16.64 | 0.833 ± 0.113 | 99.06 | 0.904 ± 0.090 | 136.03 |
| Ridge_Indiv | 18.06 ± 16.00 | 0.812 ± 0.104 | 76.07 | 0.875 ± 0.102 | 101.6 |
| LightGBM_Indiv | 18.71 ± 16.73 | 0.532 ± 0.178 | 44.75 | 0.663 ± 0.171 | 63.15 |
| RandomForest_Global | 18.78 ± 16.57 | 0.558 ± 0.146 | 50.79 | 0.650 ± 0.165 | 65.37 |
| RandomForest_Indiv | 18.80 ± 17.08 | 0.596 ± 0.184 | 52.71 | 0.716 ± 0.233 | 68.48 |
| Ridge_Global | 21.10 ± 19.87 | 0.800 ± 0.116 | 91.46 | 0.888 ± 0.113 | 124.35 |
| SARIMAX | 25.11 ± 27.51 | 0.602 ± 0.233 | 51.3 | 0.731 ± 0.202 | 67.53 |
| SeasonalNaive52 | 26.23 ± 24.85 | 0.800 ± 0.163 | 108.72 | 0.942 ± 0.069 | 187.34 |
| SARIMA | 26.49 ± 23.96 | 0.900 ± 0.090 | 132.37 | 0.950 ± 0.055 | 191.2 |
| ARIMA | 39.09 ± 32.47 | 0.967 ± 0.051 | 362.22 | 0.979 ± 0.040 | 626.06 |
| MovingAverage4w | 39.93 ± 27.60 | 0.962 ± 0.060 | 343.86 | 0.992 ± 0.026 | 528.5 |
| Naive | 40.43 ± 31.82 | 0.962 ± 0.060 | 381.83 | 0.983 ± 0.035 | 594.8 |

---

## 6. Supuestos, limitaciones y plan de reentrenamiento
- **Ausencia de pronóstico meteorológico futuro:** la variabilidad en semanas `7..24` depende de lluvias futuras no observables en `origin_end`; por ello las bandas `P10–P90` / `P05–P95` deben acompañar siempre al pronóstico puntual.
- **No estacionariedad climática:** cambios de régimen entre décadas requieren evaluar periódicamente ventanas expansivas vs. deslizantes (`Sección 9.3`) y auditar la calibración cuantílica de `XGBoost_Global` con observaciones nuevas.
- **Cadencia sugerida de reentrenamiento:** reentrenar `XGBoost_Global` (puntual y cuantiles) mensualmente/trimestralmente con ventana expansiva (o deslizante reciente si persiste *drift*).
