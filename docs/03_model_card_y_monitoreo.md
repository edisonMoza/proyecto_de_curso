# Model Card y Plan de Monitoreo — `XGBoost_Global` (CAMELS-PE v2.0)

- **Modelo final seleccionado:** **`XGBoost_Global`** (regresión puntual `reg:absoluteerror` + regresión cuantílica `reg:quantileerror` para los 7 cuantiles `P05, P10, P25, P50, P75, P90, P95`)
- **Versión:** `v1.0.0` (frecuencia semanal sin traslape `freq="7D"`)
- **Referentes secundarios evaluados:** `LightGBMQuantile_CQR` (calibración conformal CQR), `RandomForest_Global` y `ClimatologiaWOY`
- **Artefactos fuente:** [model_card.md](old/model_card.md) · [config_reproducibilidad.json](../reports/metrics/config_reproducibilidad.json) · [xgboost_global_horizontes_test.csv](../reports/metrics/xgboost_global_horizontes_test.csv)

---

## 1. Propósito, Uso Previsto y Criterio de Selección

### 1.1 Uso previsto
Emitir pronósticos semanales multi-horizonte del caudal medio (`m³/s`) a **`4, 6, 12 y 24` semanas** (`H_MAX = 24` semanas, ~1 a ~6 meses) acompañados de **bandas de incertidumbre calibradas al 80% (`[P10, P90]`) y 90% (`[P05, P95]`)** para planificación hídrica, asignación estacional de agua, gestión de embalses/bocatomas y evaluación de riesgo de déficit hídrico en las 5 cuencas modeladas.

### 1.2 Usos NO recomendados
- **Alerta temprana de crecidas súbitas o emergencias diarias/horarias:** el promedio semanal de 7 días suaviza los picos extremos de un solo día (`MAE` en régimen de caudal alto `>= P90 train` asciende a `129.08 m³/s`).
- **Operación ciega ante anomalías climáticas severas (El Niño / Niña extremos):** al no incorporar pronósticos meteorológicos futuros (NWP), las tormentas intensas ocurridas después del origen `origin_end` no son anticipadas en el valor puntual.

### 1.3 Justificación de la selección de `XGBoost_Global`
En la evaluación única sobre **Test sellado (`2021`, `TEST_F1..TEST_F2`, `H_MAX = 24` semanas)**, **`XGBoost_Global`** fue seleccionado como modelo final porque logra simultáneamente:
1. El **menor error escalado (`MASE = 0.620 ± 0.350`)** entre los 15 modelos evaluados.
2. El **menor `WAPE_pooled` (`37.96% ± 5.97%`)** y la **menor desviación estándar entre cuencas (`5.97%`)**, mostrando el comportamiento más estable entre ríos costeros/andinos heterogéneos.
3. **Cobertura probabilística nativa calibrada sin posprocesamiento conformal adicional:** alcanza **`83.3% ± 11.3%`** en `[P10, P90]` (meta `80%`, ancho medio `99.06 m³/s`) y **`90.4% ± 9.0%`** en `[P05, P95]` (meta `90%`, ancho medio `136.03 m³/s`), superando en estabilidad de cobertura a `LightGBM_Global` (`69.1%` / `83.3%` sin CQR) y `RandomForest_Global` (`55.8%` / `65.0%`).

---

## 2. Datos, Features y Especificación Técnica

- **Fuente:** CAMELS-PE v2.0 (`../data/procesado/df_sin_redundancia.parquet`, `SHA-256`: `9855abd3f770c224c83a881b0e212fdb98d9d437b7acbb292e8470f50968e4e1`).
- **Cuencas (`5`):** `PE_200907` (Racarumi), `PE_211408` (Condorcerro), `PE_220205` (Jesus Tunel), `PE_4724A3F6` (El Tigre), `PE_47E9177A` (El Ciruelo).
- **Panel semanal (`df_modelo`):** `9,325` filas × `33` columnas (`1986-04-06` → `2021-12-26`, `1,865` semanas completas/cuenca, `1.91%` faltantes en `flow_obs_m3s` y `0%` en predictores).
- **Transformación de entrenamiento:** `log1p(flow_obs_m3s)` (`USE_LOG_TARGET = True`) con retorno físico `np.clip(np.expm1(ŷ_log), 0.0, None)`.
- **Preprocesamiento por *fold*:** `KNNImputer(n_neighbors=5)` climático *train-only* por cuenca + `SimpleImputer(strategy="median")` + `StandardScaler()` en numéricas + `OrdinalEncoder()` en `gauge_id` (`fit_transform` solo en `X_train`).
- **Features (`60` columnas post-preprocesamiento en el modelo global):**
  - `22` de caudal histórico en `log1p` (`lag 1,2,3,4,8,12,26,52w`; `roll mean/std/min/max 4,12,26,52w`; `diff 1w,4w`),
  - `11` climáticas antecedentes (`log1p_prec_lag_1w`, `log1p_prec_sum_{2,4,8,12,26,52}w`, `pet_mean_{4,12}w`, `tmean_mean_{4,12}w`) desplazadas `shift(horizon)`,
  - `6` de calendario cíclico (`month_sin/cos`, `quarter_sin/cos`, `year_sin/cos`),
  - `7` topográficas estáticas + `6` cobertura anual MapBiomas + `1` `horizon` + `1` `gauge_id` codificado.
- **Hiperparámetros congelados en Validación (`BEST_PARAMS[("Global", "XGBoost")]`):**
  - Backend: `XGBRegressor(tree_method="hist", device="cuda", random_state=42)`
  - Puntual: `objective="reg:absoluteerror"`, `n_estimators=200`, `learning_rate=0.02`, `max_depth=6`, `min_child_weight=15`, `subsample=0.75`, `colsample_bytree=0.75`, `reg_alpha=2.0`, `reg_lambda=15.0`.
  - Probabilístico: `objective="reg:quantileerror"`, `quantile_alpha=q` para `q ∈ {0.05, 0.10, 0.25, 0.50, 0.75, 0.90, 0.95}`.

---

## 3. Métricas Consolidadas (`XGBoost_Global`)

### 3.1 Validación *Walk-Forward* (`VAL_F1..VAL_F3`, `H_MAX = 24` semanas)
- `MAE`: `23.874 m³/s` | `RMSE`: `35.816 m³/s` | `MASE`: `0.560` | `WAPE_pooled`: `38.93%` | `NSE_pooled`: `0.533`

### 3.2 Test Sellado (`TEST_F1..TEST_F2`, año `2021`, `H_MAX = 24` semanas)
- **Puntuales (`mean ± std`):**
  - `MAE`: **`28.596 ± 26.874 m³/s`** | `RMSE`: **`46.176 ± 44.782 m³/s`**
  - `MASE`: **`0.620 ± 0.350`** | `WAPE_pct (fold)`: `38.213 ± 13.105%` | `NSE (fold)`: `0.173 ± 0.315`
  - `WAPE_pooled`: **`37.963% ± 5.969%`** | `NSE_pooled`: **`0.489 ± 0.047`**
- **Probabilísticas (`mean ± std`):**
  - `CRPS_proxy`: **`17.907 ± 16.638`**
  - Intervalo **80% `[P10, P90]`:** Cobertura = **`0.833 ± 0.113`** | Error cal. = `0.095` | Ancho = **`99.056 m³/s`** | Winkler = `149.376`
  - Intervalo **90% `[P05, P95]`:** Cobertura = **`0.904 ± 0.090`** | Error cal. = `0.069` | Ancho = **`136.029 m³/s`** | Winkler = `189.379`

### 3.3 Desempeño de `XGBoost_Global` por horizonte en Test sellado (`2021`)

| Horizonte (`H`) | `MAE` (m³/s) | `RMSE` (m³/s) | `MASE` | `WAPE_pooled` (%) | `NSE_pooled` | Cobertura 80% | Ancho 80% (m³/s) | Cobertura 90% | Ancho 90% (m³/s) |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **4 semanas (~1 mes)** | 24.770 | 36.561 | 0.487 | 34.35% | 0.110 | 0.825 | 61.46 | 0.875 | 85.30 |
| **6 semanas (~1.5 meses)** | 25.865 | 38.035 | 0.523 | 36.60% | 0.116 | 0.850 | 68.81 | 0.883 | 96.75 |
| **12 semanas (1 trimestre)** | 38.405 | 68.822 | 0.746 | 44.50% | 0.510 | 0.829 | 103.46 | 0.897 | 140.17 |
| **24 semanas (1 semestre)** | 29.104 | 54.080 | 0.626 | 37.96% | 0.489 | 0.831 | 100.06 | 0.903 | 137.37 |

### 3.4 Desempeño por cuenca (`WAPE_pooled` y `NSE_pooled`) y régimen de caudal en Test (`2021`)
- **Por cuenca (`TEST_F1 + TEST_F2`):**
  - `PE_211408` (Condorcerro): `WAPE_pooled = 30.15%`, `NSE_pooled = 0.524`
  - `PE_4724A3F6` (El Tigre): `WAPE_pooled = 36.07%`, `NSE_pooled = 0.525`
  - `PE_200907` (Racarumi): `WAPE_pooled = 36.59%`, `NSE_pooled = 0.515`
  - `PE_47E9177A` (El Ciruelo): `WAPE_pooled = 40.79%`, `NSE_pooled = 0.457`
  - `PE_220205` (Jesus Tunel, menor escala media y mayor CV): `WAPE_pooled = 46.21%`, `NSE_pooled = 0.423`
- **Por régimen de caudal (`m³/s`):** `MAE = 18.136 m³/s` en régimen **Normal/Bajo** frente a `MAE = 129.082 m³/s` en **Caudal Alto (`>= P90` histórico)**.

---

## 4. Supuestos y Limitaciones

### 4.1 Supuestos del modelo
1. **Disponibilidad oportuna de observaciones causales:** en el origen semanal $t$, se asume disponibilidad de `prec_pisco` (PISCOp v3.0), `pet_hs` (PISCOt v1.2) y caudales validados QARTOD hasta $t$, con al menos `4` de `7` días observados por semana para construir los rezagos sin depender excesivamente del `KNNImputer`.
2. **Estabilidad relativa de relaciones físicas globales:** `XGBoost_Global` asume que la relación entre área, elevación, cobertura, lluvia acumulada antecedente y respuesta en `log1p(caudal)` es transferible entre las 5 cuencas seleccionadas.
3. **Invariancia aproximada de cuantiles condicionales:** los cuantiles `P05..P95` se ajustan asumiendo que la dispersión futura de errores no excede drásticamente la heterogeneidad observada en el histórico `1986–2020`.

### 4.2 Limitaciones documentadas
1. **Ausencia de pronóstico meteorológico futuro (NWP):** al trabajar estrictamente sin *oracle* climático, la incertidumbre crece a partir de las semanas `7..24` por eventos de lluvia que ocurren *después* de emitido el pronóstico (`WAPE_pooled` sube de `34.35%` en `H=4` a `44.50%` en `H=12`).
2. **Subestimación de picos en crecidas extremas (`>= P90`):** el entrenamiento con `objective="reg:absoluteerror"` sobre `log1p(y)` predice la mediana condicional, suavizando avenidas repentinas (`MAE = 129.08 m³/s` en eventos `>= P90`). Por ello debe leerse junto a `P90` y `P95`.
3. **No estacionariedad hidroclimática:** años anómalamente secos (como 2020, donde los caudales medios cayeron entre `-21.6%` y `-57.4%` frente a 1985–2019) desplazan la distribución respecto al histórico antiguo; el análisis de sensibilidad (`9.3`) demostró que la ventana expansiva completa aún supera a la ventana de 10 años, pero debe reevaluarse ante cambios de régimen prolongados.
4. **Artefactos conocidos en datos fuente:** salto de `10–14` puntos porcentuales en MapBiomas 1987 en `PE_220205` y heterogeneidad de `45` semanas observadas (vs. `48`) en `PE_4724A3F6` durante `TEST_F2`.
5. **Pendiente de réplica en diagnóstico de residuos (`9.2`):** las pruebas estadísticas de residuos (`Ljung–Box`, `Jarque–Bera`, `ARCH`) en `9.2` se ejecutaron originalmente sobre `LightGBM_Global` (evidenciando autocorrelación remanente y colas pesadas en crecidas); se recomienda replicar dicha auditoría específicamente sobre los residuos de `XGBoost_Global` antes de despliegue productivo.

---

## 5. Plan de Monitoreo y Gobierno Operativo

Para operar `XGBoost_Global` de forma segura en planificación semanal (`freq="7D"`), se establece el siguiente protocolo de seguimiento continuo:

| Dimensión / Métrica | Cálculo y Frecuencia | Línea Base (Test `2021`) | Umbral de Alerta (Amarillo) | Umbral Crítico (Rojo) | Propietario | Acción Concreta |
|---|---|---|---|---|---|---|
| **Precisión puntual (`WAPE_pooled` móvil)** | `WAPE_pooled` sobre ventana móvil de las últimas `12` semanas cerradas (semanal) | `37.96%` (`± 5.97%`) | `> 45.0%` global o `> 55%` en una cuenca por 2 semanas seguidas | `> 52.0%` global o `MASE > 0.85` por 4 semanas seguidas | Analista de Forecasting Hidrológico | Revisar régimen climático (Niño/estiaje), auditar errores por horizonte y activar reentrenamiento (`window` expansivo vs. reciente). |
| **Sesgo sistemático (`Bias` en `m³/s`)** | Media de `y_obs - y_pred` en últimas `12` semanas por cuenca (semanal) | `~18.14 m³/s` (`MAE` normal) | `|Bias| > 0.25 × media_cuenca` por 3 semanas | `|Bias| > 0.40 × media_cuenca` o tendencia sostenida | Analista de Forecasting Hidrológico | Verificar cambio de nivel base o sensor QARTOD; evaluar ajuste de sesgo o recorte de ventana de entrenamiento. |
| **Cobertura empírica 80% (`[P10, P90]`)** | Proporción de semanas reales dentro de `[P10, P90]` en últimas `24` semanas (mensual) | `83.3%` (`± 11.3%`) | Fuera de `[75%, 85%]` | `< 70%` (subcobertura de riesgo) o `> 92%` con ancho `> 1.5 ×` base | Científico de Datos / Riesgos | Activar **calibración conformal CQR** sobre los residuos recientes (`log1p`) de `XGBoost_Global` para restaurar cobertura nominal. |
| **Cobertura empírica 90% (`[P05, P95]`)** | Proporción de semanas reales dentro de `[P05, P95]` en últimas `24` semanas (mensual) | `90.4%` (`± 9.0%`, ancho `136.0 m³/s`) | Fuera de `[85%, 95%]` | `< 82%` o ancho promedio `> 220 m³/s` sin crecida extraordinaria | Científico de Datos / Riesgos | Recalibrar modelos cuantílicos `P05`/`P95` + aplicar márgenes conformales `CQR` trimestrales. |
| **Deriva de covariables y residuos (`PSI`)** | *Population Stability Index* de `log1p_prec_sum_12w`, `flow_log_lag_1w` y residuos vs. `VAL` (mensual) | `PSI < 0.10` | `0.10 <= PSI <= 0.25` | `PSI > 0.25` (cambio de régimen hidrológico) | Ingeniería de Datos / ML | Emitir alerta de *regime shift*, comparar ventana expansiva vs. deslizante `5–10` años y reentrenar. |
| **Calidad y frescura de datos (`QARTOD` / `PISCO`)** | Días válidos QARTOD por semana (`>= 4/7`) y latencia de ingesta PISCOp (semanal) | `1.91%` faltantes semanales | `1` semana con `< 4/7` días válidos o retraso `> 3` días | `>= 2` semanas seguidas con `< 4/7` días o retraso `> 7` días | Ingeniero de Datos | Bloquear actualización automática con `NaN` en target de evaluación, revisar estación SENAMHI y usar `KNNImputer` solo en historia pasada. |

### Política de mantenimiento y reentrenamiento
- **Reentrenamiento ordinario:** **mensual** (actualizando la ventana expansiva con las nuevas semanas cerradas válidas QARTOD) y revisión completa de hiperparámetros (`Randomized Grid Search` temporal) de forma **semestral** antes de cada temporada húmeda y de estiaje.
- **Reentrenamiento extraordinario:** inmediato si se dispara cualquier umbral **Rojo** en `WAPE_pooled`, `PSI > 0.25` o caída sostenida de cobertura `90%` por debajo de `82%`.
