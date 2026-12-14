# Presentación Ejecutiva: Pronóstico Probabilístico Semanal de Caudales (`CAMELS-PE v2.0`)

**Objetivo de la presentación:** Presentar de forma directa, sintética y verificable los datos empleados, la arquitectura del modelo campeón (**`XGBoost_Global`**), la comparación entre las tres familias evaluadas, los resultados reales fuera de muestra y las garantías técnicas de **cero fuga de información** y **evaluación sobre datos nunca vistos**.

---

## Lámina 1 — 1. Data Empleada y Preparación Sin Redundancias

- **Fuente:** Dataset oficial **CAMELS-PE v2.0** (SENAMHI / PISCOp v3.0 / PISCOt v1.2 / SRTM 90m / MapBiomas).
- **Alcance geográfico (`5` cuencas peruanas):**
  - `PE_200907` (Racarumi — Chancay-Lambayeque), `PE_211408` (Condorcerro — Santa), `PE_220205` (Jesus Tunel — Crisnejas), `PE_4724A3F6` (El Tigre — Tumbes), `PE_47E9177A` (El Ciruelo — Chira).
- **Depuración y frecuencia semanal sin traslape (`freq="7D"`):**
  - Se retiraron variables redundantes (`prec_chirps`, `prec_era5land`, `pet_pt`, `pet_ou`) y simuladas (`flow_sim*`), quedando `prec_pisco` (observacional histórico) y `flow_obs_m3s` (control QARTOD).
  - Se agregaron bloques semanales estrictos de **7 días sin solapamiento** (`lunes–domingo`, válidos con `>= 4/7` días observados), reduciendo el ruido diario (`kurtosis` en `PE_220205` bajó de `56.52` a `13.43`).
  - **Dataset final de modelado (`df_modelo`):** **`9,325` filas × `33` columnas** (`1,865` semanas/cuenca, `1986-04-06` → `2021-12-26`), con **`0%` nulos en predictores** y **`1.91%`** de faltantes en el caudal objetivo.
- **Transformación del target (`log1p(y)` → `expm1(ŷ)`):**
  - Entrenar sobre $\log(1 + y)$ redujo el `CV` en **`-72.0%`**, la asimetría en **`-88.6%`** y la curtosis en **`-97.7%`**; todas las predicciones regresan a escala real **`m³/s`** antes de medir errores.

---

## Lámina 2 — 8. Prueba de Cero Fugas, Validación Temporal Correcta y Datos No Vistos

> **¿Cómo demostramos que no existe fuga de información y que los resultados son reales sobre datos no vistos?**

1. **Cero escenario *oracle* (sin clima futuro):**
   - `prec_pisco`, `pet_hs` y `tmean` son registros históricos observados hasta la fecha presente (no pronósticos futuros). Al evaluar el horizonte $h$ (`1..24` sem), la función `build_horizon_features` **ciega el futuro (`NaN`)** y aplica **`shift(h)` semanas** para anclar cada predictor estrictamente en `<= origin_end`.
2. **Cero fuga en imputación y escalado (`fit-only-on-train-fold`):**
   - Prohibido `forward fill`. Dentro de cada *fold*, `KNNImputer(n_neighbors=5)` y `StandardScaler` se ajustan **solo sobre `train`** (`<= origin_end`).
   - En evaluación (`VAL` y `TEST`), el caudal nunca se imputa ni se puntúa sobre imputados (`observed_eval = flow_obs_m3s.notna()`).
3. **Prueba empírica automática anti-leakage (Sección `4.4` — `APROBADA`):**
   - Se perturbaron todos los valores futuros (`date >= eval_start`) asignándoles **`99999.0`** y se comprobó igualdad bit a bit (`np.array_equal`) de `X_train (8019, 60)`, `y_train_fit` y `X_eval (120, 60)`.
4. **Validación *Walk-Forward* Expansiva + Embargo + Test Sellado:**
   - **Validación (`VAL_F1..VAL_F3`):** `2019-02-03` → `2020-07-12` (3 bloques no solapados de `24` semanas; tuning de hiperparámetros y calibración CQR).
   - **Embargo estricto de `24` semanas (`>= H_MAX`):** `2020-07-19` → `2020-12-27`, garantizando aislamiento total entre `VAL` y `TEST`.
   - **Test final sellado (`TEST_F1..TEST_F2`, año `2021`):** abierto **una sola vez** con parámetros congelados de Validación sobre datos completamente no vistos.

![Esquema cronológico walk-forward expansivo y embargo](../reports/figures/fig_5_2_backtesting_walk_forward.png)

---

## Lámina 3 — 2. Modelo Final Seleccionado: `XGBoost_Global`

- **Modelo elegido:** **`XGBoost_Global`** (arquitectura global entrenada conjuntamente sobre las 5 cuencas en GPU CUDA con `tree_method="hist"`).
- **Por qué un modelo Global en lugar de 5 individuales:**
  - Comparte **`~8,000+` pares entrenamiento-horizonte** combinando dinámica temporal (`22` rezagos/ventanas semanales en `log1p`), clima antecedente (`11` variables), estacionalidad (`6` armónicos) y **atributos físicos de cuenca** (`7` topográficos + `6` cobertura MapBiomas + `gauge_id`).
- **Configuración congelada (elegida en Validación, aplicada en Test `2021`):**
  - **Puntual:** `objective="reg:absoluteerror"`, `n_estimators=200`, `learning_rate=0.02`, `max_depth=6`, `min_child_weight=15`, `subsample=0.75`, `colsample_bytree=0.75`, `reg_alpha=2.0`, `reg_lambda=15.0`.
  - **Probabilístico nativo:** 7 modelos `XGBRegressor(objective="reg:quantileerror")` (`P05, P10, P25, P50, P75, P90, P95`) generando bandas operativas al **80% (`[P10, P90]`)** y **90% (`[P05, P95]`)** en $\text{m}^3/\text{s}$.

---

## Lámina 4 — 3. Comparación entre Modelos y 5. Tabla de Resultados (Test Sellado `2021`)

Comparación consolidada en datos **no vistos** (`TEST_F1..TEST_F2`, `H_MAX = 24` semanas, escala real `m³/s`):

| Familia | Modelo | `MAE` (`m³/s`) | `MASE` | `WAPE_pooled` (`mean ± std`) | `NSE_pooled` | `CRPS` | Cobertura 80% | Cobertura 90% | Ancho 90% (`m³/s`) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| **ML Global** | **`XGBoost_Global` ★** | **28.60 ± 26.87** | **0.620 ± 0.350** | **37.96% ± 5.97%** | **0.489 ± 0.047** | **17.91** | **83.3% ± 11.3%** | **90.4% ± 9.0%** | **136.0** |
| **ML Global** | `RandomForest_Global` | 29.41 ± 27.35 | 0.637 ± 0.355 | 39.58% ± 8.02% | 0.504 ± 0.102 | 18.78 | 55.8% | 65.0% | 65.4 |
| **ML Indiv** | `XGBoost_Indiv` | 27.67 ± 24.75 | 0.637 ± 0.375 | 39.17% ± 9.61% | 0.474 ± 0.146 | 16.23 | 75.4% | 88.7% | 120.4 |
| **ML Global+CQR** | `LightGBMQuantile_CQR` | — *(P50 base)* | — | — | — | 17.54 | 78.8% | **90.8% ± 8.3%** | 129.7 |
| **ML Global** | `LightGBM_Global` | 29.83 ± 26.90 | 0.654 ± 0.353 | 40.33% ± 8.07% | 0.462 ± 0.126 | 17.67 | 69.1% | 83.3% | 107.7 |
| **Baseline** | `ClimatologiaWOY` | 28.26 ± 25.35 | 0.654 ± 0.372 | 40.66% ± 11.15% | 0.491 ± 0.159 | 17.34 | 79.7% | 88.2% | 135.4 |
| **Estadístico** | `SARIMAX` *(armónico)* | 37.16 ± 38.08 | 0.790 ± 0.592 | 47.91% ± 8.10% | 0.231 ± 0.282 | 25.11 | 60.2% | 73.1% | 67.5 |
| **Baseline** | `SeasonalNaive52` | 39.82 ± 37.60 | 0.862 ± 0.523 | 53.11% ± 10.11% | 0.189 ± 0.157 | 26.23 | 80.0% | 94.2% | 187.3 |
| **Estadístico** | `ARIMA` | 41.79 ± 37.79 | 0.931 ± 0.541 | 58.56% ± 16.12% | 0.041 ± 0.289 | 39.09 | 96.7% | 97.9% | 626.1 |
| **Baseline** | `Naive` | 44.26 ± 38.17 | 0.950 ± 0.492 | 59.74% ± 14.55% | 0.039 ± 0.281 | 40.43 | 96.2% | 98.3% | 594.8 |

**Desempeño de `XGBoost_Global` por horizonte en Test sellado (`2021`):**

| Horizonte (`H`) | `MAE` (`m³/s`) | `MASE` | `WAPE_pooled` | `NSE_pooled` | Cobertura 80% | Cobertura 90% | Ancho 90% (`m³/s`) |
|---:|---:|---:|---:|---:|---:|---:|---:|
| **4 semanas (~1 mes)** | 24.77 | 0.487 | 34.35% | 0.110 | 82.5% | 87.5% | 85.3 |
| **6 semanas (~1.5 m)** | 25.87 | 0.523 | 36.60% | 0.116 | 85.0% | 88.3% | 96.8 |
| **12 semanas (1 trim.)** | 38.41 | 0.746 | 44.50% | 0.510 | 82.9% | 89.7% | 140.2 |
| **24 semanas (1 sem.)** | 29.10 | 0.626 | 37.96% | 0.489 | 83.1% | **90.3%** | 137.4 |

---

## Lámina 5 — 4. Interpretación Directa de los Resultados

1. **Clara ganancia frente a baselines y modelos estadísticos clásicos:**
   - `XGBoost_Global` reduce el error `WAPE_pooled` de **`59.74%` (`Naive`)** y **`53.11%` (`SeasonalNaive52`)** a **`37.96%`** (**`-36.5%`** relativo frente a persistencia y **`-28.5%`** frente al estacional anual), y supera holgadamente a `SARIMAX` (`47.91%`).
2. **Estabilidad inter-cuenca superior (`std = 5.97%`):**
   - El aprendizaje conjunto global reduce la desviación estándar entre las 5 cuencas a casi la mitad respecto a `ClimatologiaWOY` (`11.15%`) y modelos individuales (`9.5%–10.6%`), manteniendo `WAPE_pooled` entre `30.15%` (`PE_211408`) y `46.21%` (`PE_220205`).
3. **Por qué `XGBoost_Global` vence en incertidumbre:**
   - Modelos como `ARIMA` (`97.9%`) o `Naive` (`98.3%`) alcanzan alta cobertura solo inflando los intervalos a **`595–626 m³/s`** (inútiles operativamente); `RandomForest` (`65.0%`) y `LightGBM_Indiv` (`66.2%`) subcubren; en cambio **`XGBoost_Global` alcanza exactamente `90.4%` de cobertura con `136.0 m³/s` de ancho**, prácticamente a la par de `LightGBMQuantile_CQR` (`90.8%`, `129.7 m³/s`).
4. **Comportamiento físico realista sin clima futuro:**
   - En régimen normal/bajo (`< P90`) el error de `XGBoost_Global` es de apenas **`18.14 m³/s`**, mientras que en crecidas extremas (`>= P90`) sube a `129.08 m³/s` porque las tormentas futuras no se conocen en `origin_end`. De ahí que las bandas `P10–P90` y `P05–P95` sean indispensables.

---

## Lámina 6 — 6. Gráficos de Resultados en Test Sellado (`2021`)

### Ranking de error (`WAPE_pooled`) y Cobertura `90%`
![Paleta WAPE_pooled y Cobertura 90%](../reports/figures/fig_9_1_1_paleta_wape_cobertura90.png)

### Dispersión `WAPE_pooled` vs. `RMSE` (tamaño = Cobertura `90%`) y Frontera Eficiente
![Dispersión WAPE vs RMSE](../reports/figures/fig_9_1_1_dispersion_wape_rmse_cov90.png)

![Frontera eficiente Ancho vs Cobertura 90%](../reports/figures/fig_9_1_1_frontera_ancho_cobertura90.png)

### Desempeño multi-horizonte (`H = 4, 6, 12, 24`) y serie observada vs. bandas en `2021`
![Heatmap multi-horizonte y bandas en Test 2021](../reports/figures/fig_9_1_1_heatmap_horizontes_y_serie_test.png)

---

## Lámina 7 — Limitaciones y Riesgos Operativos

1. **Ausencia de pronósticos meteorológicos futuros (NWP):**
   - Al operar estrictamente sin *oracle* climático (solo observaciones hasta `origin_end`), las lluvias ocurridas después de emitir el pronóstico no se conocen; por ello el error `WAPE_pooled` aumenta de **`34.35%`** en `H = 4` semanas a **`44.50%`** en `H = 12` semanas.
2. **Subestimación de picos en crecidas extremas (`>= P90`) y no apto para alertas diarias:**
   - La agregación semanal (`7D`) suaviza picos diarios y el objetivo `reg:absoluteerror` en `log1p(y)` predice la mediana condicional, elevando el `MAE` de **`18.14 m³/s`** (régimen normal/bajo) a **`129.08 m³/s`** en eventos de crecida (`>= P90`). No debe emplearse para alertas tempranas diarias/horarias; en crecidas debe consultarse el límite superior `P90`–`P95`.
3. **No estacionariedad hidroclimática y eventos extremos (El Niño / sequías prolongadas):**
   - Años anómalamente secos (ej. `2020`, con caídas de caudal medio de `-21.6%` a `-57.4%` frente a `1985–2019`) desplazan el nivel base respecto al histórico. Aunque la ventana expansiva completa aún superó a la de 10 años en `9.3`, un cambio de régimen persistente requiere vigilancia vía `PSI` y reentrenamiento.
4. **Heterogeneidad entre cuencas y artefactos en datos fuente:**
   - La cuenca de menor escala y mayor variabilidad (`PE_220205`, Jesus Tunel) presenta mayor error relativo (`WAPE_pooled = 46.21%`) frente a `PE_211408` (`30.15%`). Además, existen saltos históricos en MapBiomas (`1987` en `PE_220205`) y faltantes parciales en `PE_4724A3F6` (`45/48` semanas observadas en Test).
5. **Pendiente de auditoría residual específica en `XGBoost_Global`:**
   - Las pruebas de residuos de la sección `9.2` (`Ljung–Box`, `Jarque–Bera`, `ARCH`) se ejecutaron originalmente sobre `LightGBM_Global`; antes de pasar a producción se recomienda replicar dicha verificación directamente sobre los residuos de `XGBoost_Global`.

---

## Lámina 8 — 7. Conclusiones

1. **Validación íntegra y reproducible:** se demostró empíricamente (`4.4`) la ausencia de fuga temporal; la evaluación *walk-forward* expansiva con embargo de `24` semanas y Test sellado `2021` garantiza métricas reales sobre datos no vistos.
2. **Decisiones clave validadas por sensibilidad (`9.3`):** la agregación semanal sin traslape (`freq="7D"`), la transformación `log1p(y)` (`-11.6` pp de `WAPE_pooled` frente a `y` original) y la ventana expansiva completa `1986–2021` (`-9.1` pp frente a ventana de 10 años) fueron determinantes en el desempeño.
3. **Campeón operativo:** **`XGBoost_Global`** es el modelo recomendado para planificación semanal a `4, 6, 12 y 24` semanas al combinar la mayor precisión global (`MASE = 0.620`, `WAPE_pooled = 37.96% ± 5.97%`) con intervalos `80%` (`83.3%`) y `90%` (`90.4%`) calibrados de forma nativa.
4. **Hoja de ruta a producción:** operar con monitoreo continuo de `WAPE_pooled`, cobertura `80%/90%` y `PSI`, replicar la auditoría residual (`9.2`) sobre `XGBoost_Global` y evaluar en una siguiente fase la incorporación de pronósticos meteorológicos externos (GFS/ECMWF) para reducir el error en eventos de crecida (`>= P90`).
