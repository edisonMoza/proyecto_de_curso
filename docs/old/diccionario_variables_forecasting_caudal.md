# Diccionario y adecuación de variables para forecasting de caudal

## 1. Contexto del dataframe

El dataframe contiene **83.274 filas diarias** de CAMELS-PE después de combinar variables hidroclimáticas, caudal, atributos topográficos y cobertura de suelo anual.

- `flow_obs_m3s` tiene 81.793 valores no nulos: **1.481 faltantes (≈1,78% del total de filas)**. Este porcentaje es global; calcular la cobertura por `gauge_id`, por año y después de agregar a semana.
- Las variables estáticas y anuales aparecen repetidas en filas diarias. Las filas no representan observaciones independientes de esos atributos.
- Las descripciones y unidades siguientes se contrastaron con `data/CAMELS-PE_v2.0/CAMELS-PE/01_metadata/data_dictionary.csv` y `README.md`.

## 2. Diccionario de variables

| Variable | Grupo y descripción | Unidad | Papel y precaución para el pronóstico |
|---|---|---:|---|
| `date` | Fecha del registro diario. | YYYY-MM-DD | Índice temporal. Conocida a futuro; derivar semana del año/año hidrológico si se requiere, evitando usar el entero de año como tendencia sin validación. |
| `gauge_id` | Identificador único de cuenca/estación. | — | Clave de agrupación. En un modelo de una sola cuenca es constante; para modelos globales requiere validación por cuenca. |
| `prec_pisco` | Precipitación media diaria en la cuenca, producto de referencia PISCOp v3.0. | mm/día | Forzante principal candidato. Usar rezagos/acumulados hasta el origen; no usar precipitación futura observada. |
| `prec_sd_pisco` | Desviación espacial de precipitación entre celdas dentro de la cuenca, ponderada por área. | mm/día | Describe heterogeneidad espacial de la lluvia. No es incertidumbre temporal del pronóstico; evaluar si añade valor frente a `prec_pisco`. |
| `prec_chirps` | Precipitación media diaria alternativa, CHIRPS v3. | mm/día | Producto alternativo para análisis de sensibilidad. Puede estar correlacionado con PISCO. |
| `prec_era5land` | Precipitación media diaria alternativa, ERA5-Land. | mm/día | Producto alternativo para sensibilidad; considerar que ERA5-Land usa día UTC. |
| `pet_hs` | Evapotranspiración potencial Hargreaves–Samani, referencia. | mm/día | Predictor antecedente candidato. La PET futura no es conocida sin un pronóstico meteorológico. |
| `pet_pt` | Evapotranspiración potencial Priestley–Taylor (α=1,26). | mm/día | Formulación alternativa de PET; no asumir que es independiente de `pet_hs` o `pet_ou`. Comparar por ablación. |
| `pet_ou` | Evapotranspiración potencial según Oudin et al. (2005). | mm/día | Formulación alternativa. Usar valores históricos o una predicción disponible en el origen. |
| `tmin` | Temperatura mínima media diaria de la cuenca. | °C | Predictor antecedente; puede representar condiciones hidroclimáticas o fusión nival. El valor observado futuro no está disponible al origen. |
| `tmean` | Temperatura media diaria de la cuenca. | °C | Predictor histórico candidato; revisar redundancia con `tmin` y `tmax`. |
| `tmax` | Temperatura máxima media diaria de la cuenca. | °C | Predictor histórico candidato; no usar observaciones del horizonte futuro como si fueran conocidas. |
| `srad` | Radiación solar superficial descendente media diaria, ERA5-Land. | MJ/m²/día | Predictor de balance energético/PET; usar historia o pronóstico meteorológico legítimamente disponible. Día UTC. |
| `vprp` | Presión de vapor media diaria, ERA5-Land. | hPa | Predictor histórico de humedad atmosférica; el valor futuro observado no está disponible en el origen. Día UTC. |
| `flow_obs_m3s` | Caudal observado volumétrico tras control de calidad, SENAMHI. | m³/s | **Target recomendado** si la decisión requiere caudal volumétrico. Sus rezagos solo pueden usar datos hasta el origen. |
| `area` | Área geodésica de la cuenca. | km² | Atributo estático. No explica variación temporal dentro de una cuenca; útil en modelos globales o para conversiones de escala. |
| `perimeter` | Perímetro geodésico de la cuenca. | km | Atributo estático; principalmente útil para comparar/modelar varias cuencas. |
| `elev_min` | Elevación mínima de la cuenca (FABDEM). | m s. n. m. | Atributo físico estático; posible feature en modelos globales. |
| `elev_max` | Elevación máxima de la cuenca (FABDEM). | m s. n. m. | Atributo físico estático; posible feature en modelos globales. |
| `elev_mean` | Elevación media de la cuenca (FABDEM). | m s. n. m. | Atributo físico estático; posible feature en modelos globales. |
| `elev_median` | Elevación mediana de la cuenca (FABDEM). | m s. n. m. | Atributo estático, probablemente redundante con otras estadísticas de elevación. |
| `slope_mean` | Pendiente media de la cuenca calculada desde FABDEM. | m/km | Atributo geomorfológico estático; útil sobre todo entre cuencas. |
| `anio` | Año calendario derivado de `date`. | año | Conocido a futuro, pero el número crudo puede inducir una tendencia lineal espuria. Preferir variables cíclicas de semana del año y calendario hidrológico. |
| `forest_perc` | Porcentaje de la cuenca cubierto por formación forestal en el mapa anual. | % | Atributo anual. Usar solo el último mapa disponible en el origen; no usar retrospectivamente el mapa del año objetivo si aún no se había publicado. |
| `agricul_perc` | Porcentaje de área agrícola, incluyendo pasturas y plantaciones forestales, en el mapa anual. | % | Atributo anual con la misma restricción de disponibilidad punto-en-tiempo que `forest_perc`. |
| `non_forest_perc` | Porcentaje de formación natural no forestal en el mapa anual. | % | Atributo anual; mantener el último valor disponible en el origen. |
| `non_veget_perc` | Porcentaje de área no vegetada en el mapa anual. | % | Atributo anual; no es una observación diaria. |
| `water_perc` | Porcentaje de cuerpos de agua, incluyendo glaciares (`glacier_perc + water_body_perc`). | % | Atributo anual; podría reflejar cambios lentos, pero requiere disponibilidad punto-en-tiempo. |
| `non_identi_perc` | Porcentaje de superficie no observada/no identificada en el mapa anual. | % | Describe parcialmente cobertura/calidad cartográfica, no un proceso hidrológico directo; no confundir con faltantes del caudal. |
| `land_dominant_class` | Clase de cobertura con mayor área en el mapa anual. | categórica | Predictor categórico anual; usar codificación apropiada y solo la clase conocida al origen. |

## 3. Evaluación de adecuación predictiva

### 3.1 Clasificación por disponibilidad

| Categoría | Variables | Uso recomendado para horizonte de 13 semanas |
|---|---|---|
| Target e historia observada | `flow_obs_m3s` | Target semanal y rezagos hasta el origen. En el protocolo de origen fijo, no actualizar con caudales observados dentro del horizonte. |
| Forzantes hidroclimáticos observados | `prec_*`, `pet_*`, `tmin`, `tmean`, `tmax`, `srad`, `vprp` | Usar rezagos, acumulados y estadísticas históricas. No usar observaciones realizadas en las 13 semanas pronosticadas. |
| Calendario | `date`, `anio` | Disponible a futuro. Derivar semana del año cíclica y año hidrológico; evitar depender únicamente del año como predictor numérico. |
| Atributos físicos estáticos | `area`, `perimeter`, `elev_*`, `slope_mean` | En una cuenca son constantes y aportan poco a su variación semanal. Pueden ayudar en un modelo global de varias cuencas. |
| Cobertura de suelo anual | variables `*_perc`, `land_dominant_class` | El dataframe se unió por cuenca y año. Usar el último mapa publicado/disponible en cada origen; si no se conoce su fecha de publicación, excluir del modelo principal o fijar un mapa histórico anterior. |

### 3.2 Variables candidatas para el modelo inicial

1. **Target y memoria:** caudal semanal observado hasta el origen; baselines de persistencia y estacionalidad anual; rezagos de 1, 2, 4, 13, 26 y 52 semanas.
2. **Lluvia antecedente:** comenzar con `prec_pisco` y acumulados rezagados. Comparar `prec_chirps` y `prec_era5land` como alternativas, no añadir los tres de forma automática.
3. **Balance hídrico:** usar inicialmente una formulación de PET (`pet_hs` como referencia); evaluar `pet_pt` y `pet_ou` como alternativas.
4. **Temperatura y energía:** añadir variables históricas de temperatura, `srad` o `vprp` solo si mejoran el backtesting con los mismos folds.
5. **Atributos de cuenca:** reservar área, relieve, pendiente y cobertura para un modelo multi-cuenca; en un modelo local su efecto queda constante.

La selección debe hacerse en validación temporal. Una variable es útil si mejora el pronóstico fuera de muestra y estaría disponible en el sistema real, no solo porque correlaciona con el caudal.

### 3.3 Riesgos de *leakage* y alineación temporal

- Para un origen `t`, cualquier feature debe calcularse con información con fecha `≤ t`. Las ventanas móviles deben desplazarse antes de aplicar `rolling`.
- En un horizonte de 13 semanas, la precipitación, PET y temperatura observadas en las semanas futuras **no están disponibles** al emitir el pronóstico. Sin *forecast vintages* meteorológicos, usar solo forzantes antecedentes y calendario.
- `prec_sd_pisco` mide variabilidad espacial dentro de la cuenca; no debe interpretarse como incertidumbre del pronóstico meteorológico.
- Las fuentes usan ventanas diarias diferentes: PISCO (precipitación, temperatura, PET) sigue el día meteorológico 07:00–07:00 hora peruana; `flow_obs_m3s` usa día calendario 00:00–24:00; ERA5-Land usa día UTC. Al agregar por semana, fijar una convención temporal y documentar el desfase.
- La cobertura de suelo está ligada a un año de mapa. Usar un mapa futuro para pronosticar ese mismo año puede filtrar información que no estaba disponible en el origen.
- Las tres versiones de precipitación y las tres formulaciones de PET son alternativas parcialmente redundantes. Compararlas por separado/ablación y vigilar colinealidad.

### 3.4 Control de calidad del target y faltantes

El esquema mostrado no incluye `flow_obs_flag` ni `flow_obs_qc_test`, aunque CAMELS-PE v2.0 los proporciona. Incorporarlos desde el CSV fuente para auditar el target: flag 1 = pasa, 3 = sospechoso y conservado, 4 = falla/removido, 9 = faltante. Considerar análisis de sensibilidad con y sin los datos sospechosos si su número es relevante.

No imputar años completos ni gaps largos. Para la agregación semanal, usar como regla primaria semanas con 7/7 días de caudal válidos; evaluar 6/7 como sensibilidad y registrar cuántos días contribuyeron. No convertir un dato faltante en cero. Reportar el porcentaje de caudal observado por cuenca y periodo, además del 1,78% global de faltantes indicado arriba.

### 3.5 Recomendación de comparación

Para el objetivo de las próximas 13 semanas, comparar bajo los mismos orígenes y sin datos futuros:

- baseline de persistencia semanal;
- baseline seasonal-naive de aproximadamente 52 semanas, alineado por fecha;
- ETS o SARIMA semanal;
- LightGBM/XGBoost con rezagos y forzantes antecedentes;
- salida probabilística P10/P50/P90 y métricas por semana de adelanto 1–13.

El **pronóstico observado futuro de clima** no debe aparecer en el modelo principal. Si más adelante se consiguen pronósticos meteorológicos históricos con su fecha de emisión, se pueden evaluar como un escenario operacional separado.
