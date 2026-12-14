# Planteamiento metodológico del proyecto de forecasting de caudal

## 1. Propósito y alcance

Este documento convierte los requisitos del sílabo y las prácticas de los ocho notebooks del curso en una guía para el proyecto de *forecasting* de caudal. La propuesta se adapta al planteamiento del proyecto: **CAMELS-PE, una cuenca peruana, datos diarios originales de `flow_obs`, agregación semanal para modelar y horizonte de pronóstico de los siguientes tres meses**. Para mantener un horizonte fijo, la propuesta operacionaliza tres meses como **13 semanas (91 días)**; si se requiere exactamente tres meses calendario, debe definirse como tal y aceptar que el número de semanas varíe según el origen.

La primera versión debe priorizar un experimento reproducible y temporalmente válido para una cuenca. El análisis de las 136 cuencas, los modelos globales y la comparación extensa de productos meteorológicos quedan como extensiones, no como requisitos para que el proyecto sea sólido.

**Pregunta de investigación:** ¿Qué tan bien puede pronosticarse el caudal semanal de una cuenca peruana durante las próximas 13 semanas, usando únicamente la información disponible en el origen del pronóstico, y cómo se comparan los baselines, un modelo estadístico y un modelo de Machine Learning?

**Unidad de análisis:** una cuenca, un origen de pronóstico y un horizonte. El objetivo principal es `flow_obs`; la unidad de caudal (mm/día o m³/s) debe elegirse y mantenerse consistente.

## 2. Síntesis de los notebooks del curso

Los notebooks siguen un contrato común: configuración y contrato de datos, análisis previo, validación temporal, modelado, análisis posterior, lecciones y ejercicios. Para el trabajo de caudales, se recomienda trasladar estas prácticas:

| Notebook del curso | Práctica que se adapta al proyecto |
|---|---|
| Semana 1 | EDA temporal y baselines; respetar timestamps y no usar partición aleatoria. |
| Semana 2 | Comparar familia estadística; AIC/BIC pueden proponer candidatos, pero la selección final debe basarse en validación temporal. |
| Semana 3 | Clasificar covariables por disponibilidad y evitar tratar observaciones futuras como pronósticos conocidos. |
| Semana 4 | Construir rezagos y ventanas móviles causales; auditar *leakage*. |
| Semana 5 | Si se extiende a varias cuencas, separar predicción en cuencas conocidas de transferencia a cuencas nuevas y reportar resultados por cuenca. |
| Semana 6 | Distinguir pronóstico a un paso de un pronóstico multi-paso recursivo o de origen fijo. |
| Semana 7 | Separar generalización temporal de transferencia entre estaciones/cuencas. No llamar *cold-start* a una evaluación que tiene historia propia disponible. |
| Semana 8 | Entregar cuantiles o intervalos, medir cobertura y amplitud, y definir monitoreo con propietario y acciones. |

### Nota sobre trazabilidad de resultados

La monografía adjunta es una referencia metodológica, pero algunos de sus resultados no coinciden con la documentación de los notebooks y *runs* actuales. Por ejemplo, la guía vigente de la semana 8 presenta un *proxy* de score probabilístico y cobertura distintos de los de la monografía. Antes de citar una métrica, verificarla en el notebook, la guía y el *run* canónico de la versión utilizada. La estructura y los principios sí son reutilizables; las cifras deben llevar trazabilidad de versión, datos, split y horizonte.

## 3. Estructura propuesta del notebook

### 0. Resumen ejecutivo y contrato del pronóstico

Declarar antes de modelar:

- decisión de negocio y usuario (alertas, gestión de recursos hídricos, planificación);
- cuenca/estación, variable objetivo y unidad;
- frecuencia fuente diaria y frecuencia modelada semanal;
- horizonte fijo de 13 pasos semanales (aproximación operativa a tres meses);
- regla de emisión: información disponible hasta el origen `t`;
- modo de pronóstico: directo por horizonte como escenario principal, o recursivo si representa el uso operativo;
- métrica primaria, baselines y criterio de elección.

Cada origen de backtesting debe producir el vector completo de 13 pronósticos semanales. No se deben incorporar observaciones reales del bloque futuro durante esos 13 pasos. Si la operación real actualizara el pronóstico antes de completar las 13 semanas, evaluar esa estrategia de actualización como un protocolo distinto.

### 1. Procedencia, selección de cuenca y contrato de datos

Documentar la versión de CAMELS-PE, DOI, licencia, archivo de origen, diccionario de variables y transformaciones. La cuenca debe seleccionarse antes de comparar modelos, mediante un criterio reproducible que considere cobertura y calidad de caudal y precipitación, longitud de serie, gaps y utilidad del caso. No seleccionar la cuenca por producir las mejores métricas.

Verificar, como mínimo:

- nombre, significado y unidades de `flow_obs`;
- diferencia entre caudal observado, series previas al control de calidad y series simuladas;
- significado de las banderas diarias de calidad;
- zona horaria, índice diario, fechas duplicadas y continuidad;
- faltantes, valores no físicos, ceros y episodios extremos.

No eliminar automáticamente máximos de caudal: pueden corresponder a crecidas reales. Separar observaciones sospechosas por control de calidad de extremos hidrológicos plausibles. No imputar la variable objetivo de los bloques de evaluación para hacer posible la puntuación.

### 2. Análisis exploratorio hidrológico

Incluir una selección de gráficos que responda preguntas concretas:

1. Hidrograma completo y acercamientos a temporadas o episodios de alto caudal.
2. Distribución de `flow_obs`, con escala logarítmica como visualización si existe fuerte asimetría.
3. Perfil por mes o día del año y curva de duración de caudales.
4. Autocorrelación en los rezagos relevantes para persistencia y estacionalidad.
5. Relación temporal descriptiva con precipitación y otros forzantes disponibles.

STL, ACF/PACF y ADF/KPSS pueden usarse como diagnósticos; no son filtros automáticos para decidir si el forecasting es posible. El periodo estacional debe justificarse con la frecuencia y el ciclo observado: no copiar sin análisis los periodos 24/168 de datos horarios.

### 3. Preparación temporal y auditoría anti-leakage

Construir las features desde el punto de vista de cada origen de pronóstico. Para cada horizonte, ninguna feature puede usar datos posteriores al origen.

Después de agregar los datos diarios a semanas válidas, usar features candidatas sujetas a disponibilidad y validación:

- rezagos de caudal semanal, por ejemplo 1, 2, 4, 13, 26 y 52 semanas;
- medias, desviaciones, mínimos, máximos y cambios acumulados del caudal calculados sobre ventanas pasadas;
- rezagos y acumulados antecedentes de precipitación semanal;
- temperatura o evapotranspiración potencial histórica, cuando el diccionario y la disponibilidad lo permitan;
- variables de calendario/estacionalidad;
- productos alternativos de precipitación como análisis de sensibilidad, no necesariamente todos en el modelo inicial.

Las ventanas móviles deben construirse sobre la historia estrictamente anterior al origen (por ejemplo, desplazar la serie antes de aplicar `rolling`). Si se usan acumulados de precipitación, dejar explícito el último día incluido. No combinar indiscriminadamente productos meteorológicos correlacionados.

**Auditoría de covariables:** `prec_pisco` observado en fechas futuras no es una covariable disponible al pronosticar. Para usar precipitación futura se necesitaría un pronóstico meteorológico que hubiera estado disponible en ese origen, idealmente con sus versiones históricas (*forecast vintages*). Sin ello, el experimento base usará precipitación pasada/antecedente y declarará que no evalúa una integración meteorológica operativa.

### 4. Diseño de backtesting

Usar particiones cronológicas. No emplear `random_split` para estimar desempeño futuro.

Diseño mínimo recomendado:

- un bloque final de test sellado;
- varios orígenes *walk-forward* anteriores para selección/validación;
- pronóstico multi-paso de 13 semanas por origen, con métricas por semana de adelanto (`h=1,...,13`);
- train expansivo o deslizante definido antes de ejecutar;
- reajuste por fold de imputación, escalado y cualquier transformación estimada.

Los folds deben incluir más de una condición estacional y, si los datos lo permiten, temporadas de caudal alto y bajo. Reportar fechas y tamaños de cada bloque. Los folds de una misma serie se solapan en la historia, por lo que no deben presentarse como réplicas independientes.

### 5. Baselines obligatorios

Comparar, bajo exactamente el mismo protocolo de origen fijo y horizonte de 13 semanas:

1. **Persistencia semanal:** repetir el último valor semanal observado a lo largo del horizonte.
2. **Naive estacional anual:** repetir el valor de aproximadamente 52 semanas antes, alineado por fecha/semana comparable.
3. **Climatología estacional:** perfil semanal del año estimado solo con train, como referencia interpretable.

El baseline anual se debe alinear por fecha y atender años con semana 53; no asumir que una cantidad fija de filas equivale siempre a la misma fecha estacional. Para MASE, declarar la escala de referencia (por ejemplo, estacional de 52 semanas) y calcular su denominador solo con train. La persistencia inmediata sigue siendo un baseline separado.

### 6. Comparación de familias de modelos

El requisito del sílabo es al menos tres familias: baseline, estadístico y Machine Learning o Deep Learning. Una comparación suficiente y defendible para este proyecto es:

| Familia | Candidato inicial | Función en el experimento |
|---|---|---|
| Baseline | Persistencia y persistencia semanal | Referencia simple y operativa. |
| Estadístico | ETS o SARIMA; regresión dinámica solo si las covariables son legítimas | Capturar dependencia temporal y estacionalidad. |
| Machine Learning | LightGBM o XGBoost con rezagos y covariables disponibles | Capturar relaciones no lineales e interacciones. |

No es obligatorio incluir LSTM, Transformer o TFT. Solo añadir Deep Learning si hay una hipótesis concreta, historia suficiente y una mejora consistente frente a los baselines y ML bajo el mismo backtesting. Cualquier modelo elegido debe seleccionarse en validación, no en el test final.

### 7. Métricas y comparación por horizonte

Como mínimo, reportar:

- **MAE**, en la unidad original del caudal;
- **RMSE**, sensible a errores grandes;
- **MASE**, con periodo de referencia documentado y denominador calculado sobre train;
- **WAPE**, si el denominador de caudal total es adecuado;
- **NSE, KGE o PBIAS** como métricas hidrológicas complementarias, indicando qué aspecto del error resumen.

Para cada modelo, presentar resultados por semana de adelanto (1–13) y fold, además del resumen agregado. En caudales, añadir evaluación de los errores en semanas de caudal alto: error en el máximo semanal, error de volumen y/o tiempo de llegada del episodio. La agregación semanal no permite evaluar con precisión el día y magnitud del pico diario. Si se define un umbral de alto caudal con un percentil, estimarlo solo en train y aclarar que no equivale automáticamente a un nivel oficial de alerta.

Evitar MAPE cuando hay caudales cero o pequeños. Si posteriormente se extiende el estudio a varias cuencas, reportar métricas macro por cuenca y agregados ponderados por separado.

### 8. Pronóstico probabilístico

Entregar al menos P10, P50 y P90 —o intervalos equivalentes— para cada una de las 13 semanas de adelanto. Evaluar:

- *pinball loss* por cuantil;
- cobertura observada de P10–P90 frente al 80% nominal;
- ancho medio del intervalo;
- cobertura y amplitud por semana de adelanto, temporada y régimen de caudal.

La no negatividad y la asimetría del caudal deben considerarse si se transforma el target o se corrigen cuantiles cruzados; documentar cualquier ajuste y sus efectos sobre cobertura. No asumir normalidad para construir intervalos sin verificar su calibración. Si la decisión se relaciona con crecidas, la probabilidad de superar un umbral puede ser una salida complementaria, siempre que el umbral esté justificado.

### 9. Diagnóstico, robustez y costos

Analizar residuos y errores del modelo seleccionado con gráficos temporales, sesgo, error por horizonte, temporada y nivel de caudal. Ljung–Box, Jarque–Bera y ARCH pueden añadirse si se explica qué serie de residuos se evalúa y qué limitación tienen; no sustituyen métricas de pronóstico ni demuestran causalidad.

Incluir al menos una sensibilidad justificada: ventanas de entrenamiento, inclusión/exclusión de precipitación antecedente, transformación del caudal o comparación entre horizontes. Reportar tiempo de ajuste y, cuando sea viable, consumo de memoria o tamaño del artefacto. No presentar cambios exploratorios como una selección confirmatoria posterior al test.

### 10. Interpretación ejecutiva, Model Card y limitaciones

La recomendación final debe responder: qué modelo se recomienda para el horizonte de tres meses, cómo se degrada su desempeño entre la semana 1 y la 13, contra qué baseline y con qué riesgos. Traducir las métricas a una decisión de gestión del agua, pero no afirmar ahorro económico o eficacia de alertas sin una función de costos o evidencia operacional.

La Model Card debe contener:

- nombre, versión y propósito del modelo;
- cuenca/estación, datos, unidad y periodo;
- horizontes, features y disponibilidad de covariables;
- métricas puntuales y probabilísticas;
- supuestos, limitaciones y usos no recomendados;
- propietario del modelo;
- monitoreo, umbrales y acciones ante degradación.

Declarar explícitamente que el trabajo es un experimento retrospectivo con CAMELS-PE, no un sistema oficial ni un despliegue productivo. Un resultado en una cuenca no prueba generalización a las 136 cuencas.

## 4. Entregables del sílabo y evidencia en el proyecto

| Requisito del proyecto final | Evidencia sugerida en notebook/repositorio |
|---|---|
| Repositorio modular, entorno y documentación | `README`, dependencias, configuración y módulos para datos/features/modelos/métricas. |
| Feature engineering sin fugas | Definición temporal de features, disponibilidad por variable y pruebas/celdas de auditoría. |
| Backtesting temporal | Folds *walk-forward* con fechas, origen, horizonte y test final sellado. |
| Tres familias de modelos | Baselines, ETS/SARIMA y LightGBM/XGBoost, con protocolo común. |
| Cuantiles o intervalos | P10/P50/P90; *pinball*, cobertura y ancho por semana de adelanto (1–13). |
| Model Card | Uso, limitaciones, métricas, monitoreo, acciones y propietario. |
| Presentación ejecutiva | Decisión, error en unidades hidrológicas, desempeño en caudal alto y limitaciones. |

## 5. Uso complementario de la pauta de evaluación de papers

`criterios_calificacion.pdf` evalúa propuestas y manuscritos científicos; no reemplaza los requisitos del sílabo. Puede usarse como checklist de calidad:

- pregunta, audiencia y relevancia definidas;
- unidad/nivel de análisis explícito (la cuenca seleccionada, no todas las cuencas peruanas);
- método capaz de responder la pregunta;
- datos, código y decisiones reproducibles;
- afirmaciones limitadas a la evidencia disponible;
- limitaciones y riesgos declarados.

El proyecto puede sostener una validación aplicada retrospectiva. Varios folds y análisis de sensibilidad mejoran la evidencia interna, pero no equivalen a validación externa ni a una evaluación en producción.

## 6. Estructura breve lista para copiar

```text
0. Resumen ejecutivo y contrato del pronóstico
1. CAMELS-PE: procedencia, selección de cuenca y calidad
2. EDA hidrológico
3. Disponibilidad de información y auditoría anti-leakage
4. Backtesting walk-forward: 13 semanas por origen, métricas por semana de adelanto
5. Baselines
6. Modelo estadístico y modelo de Machine Learning
7. Comparación por fold, horizonte y régimen de caudal
8. Cuantiles/intervalos y calibración
9. Diagnóstico, sensibilidad y costo computacional
10. Recomendación ejecutiva, Model Card, limitaciones y reproducibilidad
```

## 7. Fuentes metodológicas de referencia

- Sílabo del curso, especialmente “Proyecto final integrador”, anti-patrones, métricas y programa de las semanas 1–8.
- `notebooks_semana_5/course/docs/NOTEBOOK_GUIDE.md` y `notebooks_semana_5/course/notebooks/README.md` para la estructura y trazabilidad de los notebooks.
- `proyecto_de_curso/docs/planteamiento_problema_objetivos_forecasting_caudal_camels.md` para el alcance aprobado de CAMELS-PE, la selección de cuenca y los horizontes.
- Gneiting, T. & Katzfuss, M. (2014). *Probabilistic forecasting*. Para la evaluación de pronósticos probabilísticos.
- Hyndman, R. J. & Koehler, A. B. (2006). *Another look at measures of forecast accuracy*. Para métricas de precisión escaladas como MASE.

## 8. Cobertura de estaciones y decisión de frecuencia

### 8.1 Qué informa la tabla anual de faltantes

La tabla compartida resume el porcentaje de datos faltantes por año y estación (`gauge_id`). Sirve para un **cribado inicial**, pero no revela si los faltantes están dispersos o agrupados en gaps consecutivos; tampoco basta para determinar cuántas semanas completas quedarán tras agregar los datos. La selección final debe repetirse sobre la serie diaria y sus banderas de calidad.

Observaciones preliminares de la tabla:

- **`PE_220205`** parece una candidata fuerte para un estudio de una sola estación: entre 1995 y 2022 sus porcentajes anuales son bajos (en la tabla, hasta 2,2%). Antes de adoptarla, revisar metadatos de cuenca, control de calidad y gaps diarios.
- **`PE_240103`** tiene años con 100% de faltantes al inicio (1981–1983), pero cobertura anual generalmente alta en años posteriores; 2023 presenta 17,3% de faltantes.
- **`PE_200907`** tiene cobertura anual alta hasta 2022, pero faltantes importantes en 2023 (34%) y 100% en 2024–2025.
- **`PE_201204`** tiene porcentajes bajos hasta 2020, 22,5% en 2021 y 100% en 2022–2025.
- **`PE_211001`** presenta años casi o totalmente ausentes en 2011–2013; **`PE_213403`** tiene 100% de faltantes en 2017–2019; **`PE_472191AC`** tiene 100% en 2013–2014. No imputar esos periodos.
- **`PE_211408`**, **`PE_4724A3F6`** y **`PE_47E9177A`** tienen años puntuales con porcentajes elevados, por lo que su elegibilidad depende de la ventana escogida.

Como exploración para un panel, el intervalo **1998–2020** y el grupo **`PE_200907`, `PE_201204`, `PE_220205`, `PE_240103`, `PE_47E9177A`** son candidatos a inspeccionar por sus porcentajes anuales comparativamente bajos en ese tramo. Esto **no certifica** que compartan semanas completamente observadas: hay que construir el calendario diario común y comprobarlo. Para el alcance principal de una cuenca, no es necesario exigir intersección con todas las demás estaciones; se debe seleccionar una serie de calidad suficiente y conservar su tramo continuo más informativo.

Como regla de cribado inicial se puede marcar para revisión una estación/año con más de 5% de faltantes y excluir de un análisis de caso completo años o tramos con más de 10% o con gaps largos. Estos porcentajes son umbrales de trabajo, no criterios universales ni reemplazo del control de calidad. La decisión final debe considerar la duración de gaps consecutivos, las banderas del proveedor y la cobertura real de cada variable predictora.

### 8.2 Política recomendada de faltantes

1. **No imputar años completos ni gaps de varias semanas/meses/años.** Un año con 100% faltante no contiene información que pueda recuperarse con una interpolación. Excluirlo del intervalo continuo o excluir la estación según el objetivo.
2. **No imputar el target del test.** Las observaciones faltantes se enmascaran y no reciben puntuación; un valor interpolado no debe convertirse en “verdad” de evaluación.
3. **Para caudal diario, priorizar observaciones válidas.** En el entrenamiento puede evaluarse una imputación causal para gaps muy cortos como análisis de sensibilidad, pero el *forward fill* puede crear caudales constantes artificiales y no debe usarse automáticamente.
4. **Para precipitación, no interpretar faltante como cero ni interpolar linealmente de forma automática.** La precipitación es intermitente; una estimación debe sustentarse en una fuente alternativa y evaluarse dentro del fold.
5. **Calcular máscaras por estación, fecha y variable.** Reportar cobertura total, gaps consecutivos y mapa de faltantes antes y después de agregar a semana.

### 8.3 ¿Mantener frecuencia diaria o agregar a semanal?

La decisión depende de la aplicación, no solo de que la serie diaria parezca volátil. Para el horizonte de tres meses y el objetivo de planificación semanal, la frecuencia semanal será el **escenario principal propuesto**, sujeto a la auditoría de semanas válidas:

- **Crecidas y alertas de corto plazo:** la agregación semanal no es adecuada para determinar el día ni la magnitud de un pico; para esa decisión se necesitaría un modelo diario y un estudio aparte.
- **Disponibilidad de agua o planificación de los siguientes tres meses:** usar frecuencia semanal como target principal; emitir 13 pasos semanales desde cada origen fijo. La interpretación será pronóstico de caudal medio o volumen semanal, no un pronóstico diario de crecidas.

Definir la agregación según la variable y unidad:

- Si `flow_obs` representa caudal medio diario en **m³/s**, usar como target semanal principal el **caudal medio semanal** (media de los caudales diarios válidos). Si se necesita volumen semanal, calcular el volumen con la duración temporal: para siete promedios diarios válidos, `volumen_m3 = 86 400 × suma(flow_obs_diario)`.
- Si la variable está en **mm/día**, el acumulado semanal se calcula sumando los siete valores diarios válidos.

Para el target semanal, usar como análisis principal **semanas con 7/7 días válidos**. Como sensibilidad, se puede permitir 6/7 días, reportando el número de días observados y verificando que la falta de un día no elimine sistemáticamente los días de crecida. En una semana incompleta no asumir que el faltante es cero. Para precipitación semanal, la suma principal también requiere cobertura diaria suficiente y una regla explícita.

Si se adopta frecuencia semanal, definir si la semana hidrológica comienza el lunes u otro día, conservar timestamps reales y atender años con semana 53. Un baseline estacional anual puede usar unas 52 semanas, pero debe alinearse por fecha/semana comparable y evaluarse con el mismo protocolo. El MASE debe documentar su periodo estacional de referencia.

**Recomendación de diseño:** el experimento principal será semanal con horizonte fijo `H=13` y origen fijo por fold. El análisis diario puede conservarse como EDA y como sensibilidad, pero no se deben presentar sus resultados como equivalentes al pronóstico semanal. Si luego se cambia la decisión a alertas de crecida, se debe reformular el objetivo y evaluar el horizonte diario por separado.

### 8.4 Cálculo que debe hacerse antes de fijar la muestra

Con los datos diarios originales:

1. Verificar que la tabla anual de porcentajes coincide con el conteo diario y la bandera de calidad.
2. Para cada estación, calcular el mayor intervalo continuo con cobertura aceptable y la longitud de los gaps consecutivos.
3. Simular la agregación semanal y contar semanas 7/7 y 6/7 por estación.
4. Para una sola estación, escoger el tramo continuo elegible con base en cobertura, banderas y representatividad hidrológica.
5. Para una extensión multiestación, calcular la intersección de semanas válidas y comprobar que la reducción de estaciones/fechas no sesgue el panel hacia un solo régimen o región.
6. Congelar la regla de selección antes de comparar modelos.

Hasta ejecutar esta auditoría diaria, `PE_220205` y el panel candidato 1998–2020 deben tratarse como **opciones preliminares**, no como una selección definitiva.
