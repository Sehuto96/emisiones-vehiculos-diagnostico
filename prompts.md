# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.
>
> 1. Registra **mínimo 1 y máximo 3 prompts por apartado**. Elige los más relevantes: los que generaron la versión inicial y los que corrigieron o mejoraron el resultado.
> 2. Copia cada prompt **completo y literal**, tal como lo escribiste. No lo resumas ni lo reescribas después.
> 3. Indica la o las **técnicas de prompting** que aplicaste. Usa los nombres del catálogo de la sección 0.
> 4. Enlaza la **evidencia del resultado**: el commit, la celda del notebook, la figura o la sección del informe donde quedó lo que generó la IA.
> 5. Explica cómo **verificaste y ajustaste** la respuesta. La IA se equivoca: inventa columnas, funciones, cifras y referencias. Tú eres responsable de todo lo que entregas, y en la sustentación tendrás que explicar cualquier línea de código o cifra del informe.
> 6. Si quieres, adjunta la conversación completa como enlace compartido o archivo en la carpeta `docs/ai_conversations/`.
>
> **Uso responsable:** no pegues datos personales, sensibles o con restricciones de distribución en un asistente de IA. Si tu dataset los tiene, comparte con la IA solo la estructura (nombres de columnas, tipos y unas filas de ejemplo anonimizadas o inventadas).

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Sebastian Hurtado Torres |
| Ficha | 3169901 |
| Nombre del proyecto | Emisiones de CO₂ de vehículos |
| Pregunta analítica | ¿Qué características del vehículo (cilindrada, número de cilindros, tipo de combustible, transmisión y clase) influyen más en sus emisiones de CO₂ por kilómetro? |
| URL del repositorio | https://github.com/Sehuto96/emisiones-vehiculos-diagnostico |
| Asistentes de IA usados (nombre y versión o modelo) | Claude (Opus 5.5) |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

Usa estos nombres en el campo «Técnica(s) de prompting». Un mismo prompt puede combinar varias.

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## Cómo registrar cada prompt

Copia este bloque para cada prompt. En los apartados de abajo ya está preparado.

| Campo | Registro |
|---|---|
| Herramienta y versión | Nombre del asistente y modelo |
| Técnica(s) de prompting | Nombres del catálogo |
| Objetivo del prompt | Qué querías obtener |
| Evidencia del resultado | Enlace al commit, celda, archivo o sección |

```text
Pega aquí el prompt completo, tal como lo escribiste.
```

**Verificación y ajustes:** qué revisaste (ejecutaste el código, comparaste con la documentación, contrastaste cifras con el notebook), qué corregiste y qué descartaste de la respuesta.

---

## 1. Planteamiento: pregunta analítica y subpreguntas

*Usa la IA para revisar la pregunta analítica de la EV02 y dividirla en 3 a 5 subpreguntas que se puedan responder con tu dataset.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Restricciones, Formato de salida |
| Objetivo del prompt | Dividir la pregunta analítica en subpreguntas que se puedan responder con las columnas de mi dataset |
| Evidencia del resultado | Sección «Subpreguntas» de `notebooks/analytical_report.ipynb` y sección 2 («Contexto y pregunta analítica») de `reports/analytical_report.md` |

```text
Actúa como analista de datos senior. Mi proyecto analiza las emisiones de CO₂ de vehículos
de Canadá y EE. UU. entre 2014 y 2020.
Pregunta analítica: ¿Qué características del vehículo (cilindrada, número de cilindros,
tipo de combustible, transmisión y clase) influyen más en sus emisiones de CO₂ por kilómetro?
Mi dataset tiene estas columnas: source (texto: Canada/USA), year (entero, vacío en Canadá),
make (texto), model (texto), vehicle_group (texto, 8 categorías), engine_size_l (decimal, litros),
cylinders (entero), transmission_type (texto: Automatic, Manual, CVT), gears (entero),
fuel_type (texto, 6 categorías), fuel_comb_l100km (decimal, L/100 km), co2_g_km (decimal, g/km).
Propón entre 3 y 5 subpreguntas que se puedan responder SOLO con estas columnas.
Para cada una indica: las columnas que usa, la operación de Pandas sugerida y el tipo de gráfico.
Responde en una tabla.
```

**Verificación y ajustes:** comprobé que las 5 subpreguntas propuestas usan solo columnas que existen en `vehicles_consolidated.csv`. La subpregunta 4 (evolución por año) solo aplica a los datos de EE. UU., porque `year` está vacío en los de Canadá, y la IA lo aclaró. Acepté la recomendación de no usar `fuel_comb_l100km` como característica explicativa, porque el CO₂ se calcula a partir del consumo y su correlación sería casi perfecta. Revisé los gráficos sugeridos contra la Tabla 3 de mi evidencia EV08: dispersión para dos cuantitativas, barras para cilindros (cuantitativa discreta), boxplot para CO₂ por clase y líneas para la evolución por año. En las subpreguntas 3 y 5 las barras agrupadas muestran el promedio de CO₂ cruzando dos categorías, combinando dos filas de mi tabla («dos cualitativas» y «cuantitativa por grupo cualitativo»).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 2. Diccionario de datos y verificación del dataset

*Usa la IA para construir el diccionario de datos (variable, descripción, tipo en Pandas, tipo de variable estadística y unidad) y para revisar si quedaron problemas de calidad pendientes de la EV05.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Few-shot, Descomposición o encadenamiento de prompts, Formato de salida, Restricciones |
| Objetivo del prompt | Construir el diccionario de datos del dataset procesado y decidir qué hacer con los nulos de `gears` y las filas duplicadas |
| Evidencia del resultado | `docs/ai_conversations/data_dictionary.md`, sección «Diccionario de datos» de `notebooks/analytical_report.ipynb` y sección 3.2 («Diccionario de datos») de `reports/analytical_report.md` |

```text
Actúa como analista de datos senior. Necesito el diccionario de datos de mi dataset
vehicles_consolidated.csv (14 624 filas, vehículos de Canadá y EE. UU., 2014-2020),
que resultó de limpiar y unir dos fuentes: CO2 Emissions_Canada (Kaggle) y fuel_economy_epa (fueleconomy.gov).

Columnas y tipos en Pandas:
source (str), year (float64), make (str), model (str), vehicle_group (str),
engine_size_l (float64), cylinders (int64), transmission_type (str), gears (float64),
fuel_type (str), fuel_comb_l100km (float64), co2_g_km (float64).

Datos de calidad que ya conozco: year tiene 5 988 nulos (todas las filas de Canadá, porque
ese dataset no trae año), gears tiene 561 nulos y hay 465 filas duplicadas exactas.

Así clasifiqué dos columnas en mi evidencia anterior. Sigue el mismo criterio:
- cylinders | int64 | Cuantitativa discreta | Se cuentan: 3, 4, 6, 8. No existe 4,5 cilindros.
- co2_g_km | float64 | Cuantitativa continua (de razón) | Medida con cero absoluto; 300 g/km es el doble de 150 g/km.

Tareas:
1. Construye el diccionario de datos con estas columnas: variable, descripción,
   tipo en Pandas, tipo de variable estadística (nominal, ordinal, discreta o continua) y unidad.
2. Explica qué hacer con los nulos de gears y con las 465 filas duplicadas,
   y propón el código de Pandas para comprobarlo.

Responde con una tabla Markdown para el diccionario y una lista corta para el punto 2.
No inventes columnas.
```

**Verificación y ajustes:** comparé el diccionario con la salida de `df.info()` en el notebook: los tipos en Pandas coinciden en las 12 columnas. Revisé la clasificación estadística contra la Tabla 1 de mi EV08. Ejecuté el código de comprobación y confirmé lo que dijo la IA: los 561 nulos de `gears` son todos de transmisión CVT (no aplica), así que los conservé sin imputar. Los 465 duplicados se reparten en 309 de Canadá y 156 de EE. UU.; al quitarlos, el CO₂ medio pasa de 253,0 a 252,9 g/km. Decidí conservarlos, porque son configuraciones reales que se diferenciaban en columnas eliminadas al armonizar los datasets, y no cambian los resultados.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 3. Carga y validación de los datos

*Usa la IA para generar o revisar el código que carga el dataset procesado con rutas relativas y valida `shape`, `dtypes` e `info()` frente al diccionario de datos.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Generar el código que carga el dataset procesado con una ruta relativa y valida filas, columnas, tipos, nulos y duplicados |
| Evidencia del resultado | Sección «Momento 3. Carga y validación de los datos» de `notebooks/analytical_report.ipynb` |

```text
Actúa como analista de datos senior que enseña Pandas a estudiantes de tecnología.

<contexto>
Estoy creando el notebook notebooks/analytical_report.ipynb para el análisis final de mi proyecto
de emisiones de CO₂ de vehículos. El notebook está dentro de la carpeta notebooks/ y el dataset
está en data/processed/vehicles_consolidated.csv. Uso pandas 3, matplotlib y seaborn.
Columnas esperadas (12): source, year, make, model, vehicle_group, engine_size_l, cylinders,
transmission_type, gears, fuel_type, fuel_comb_l100km, co2_g_km.
Filas esperadas: 14 624.
</contexto>

<instruccion>
Escribe el código de la sección de carga y validación del notebook:
1. Importar las librerías.
2. Cargar el dataset con una ruta relativa correcta desde la carpeta notebooks/.
3. Validar la carga con shape, dtypes e info().
4. Comprobar con assert que el número de filas y la lista de columnas coinciden con lo esperado.
5. Comprobar los nulos de gears por transmission_type y los duplicados exactos por source.
</instruccion>

<restricciones>
Usa solo pandas, matplotlib y seaborn. No uses bucles for. No inventes columnas.
</restricciones>

<formato>
Un bloque de código por cada punto, con comentarios en español, y debajo de cada bloque
una línea que explique qué debo revisar en la salida.
</formato>
```

**Verificación y ajustes:** ejecuté todas las celdas en VS Code con el kernel `.venv` y no hubo errores. La ruta relativa `Path('..') / 'data' / 'processed'` funciona porque el notebook está en `notebooks/`. Los `assert` confirmaron 14 624 filas y las 12 columnas en el orden del diccionario. `df.info()` mostró 6 columnas `str`, 5 `float64` y 1 `int64`, y los nulos esperados en `year` (5 988) y `gears` (561). Antes de ejecutar tuve que instalar matplotlib y seaborn dentro del `.venv` (la primera vez quedaron en el Python global) y agregarlos a `requirements.txt`.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 4. Análisis univariado

*Usa la IA para generar el código de medidas de tendencia central, dispersión y frecuencias, y para apoyar la interpretación de cada resultado.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Cadena de pensamiento (paso a paso), Restricciones, Formato de salida |
| Objetivo del prompt | Generar el código de medidas descriptivas, tablas de frecuencias y las primeras 4 gráficas, justificando cada gráfico según el tipo de variable |
| Evidencia del resultado | Sección «Momento 4. Análisis univariado» de `notebooks/analytical_report.ipynb`; figuras `co2_distribution.png`, `co2_boxplot.png`, `cylinders_count.png` y `vehicles_by_class.png` en `reports/figures/` |

```text
Actúa como analista de datos senior que enseña estadística descriptiva con Pandas.

<contexto>
Notebook: notebooks/analytical_report.ipynb. DataFrame ya cargado como df (14 624 filas).
Variables cuantitativas: engine_size_l (continua, L), cylinders (discreta),
fuel_comb_l100km (continua, L/100 km), co2_g_km (continua, g/km).
Variables cualitativas: vehicle_group (8 categorías), fuel_type (6), transmission_type (3), source (2).
Según mi tabla de variables y gráficas (EV08): continua → histograma y boxplot;
discreta con pocos valores → barras; nominal → barras ordenadas de mayor a menor.
</contexto>

<instruccion>
Escribe el código del análisis univariado:
1. Medidas de tendencia central y dispersión de las cuantitativas con describe(),
   agregando la mediana, el rango y el rango intercuartílico.
2. Frecuencias absolutas y relativas (%) de cada cualitativa con value_counts()
   y value_counts(normalize=True), en una sola tabla por variable.
3. Un histograma y un boxplot de co2_g_km, y un gráfico de barras de cylinders y de vehicle_group.
Antes del código, explica paso a paso por qué cada gráfico corresponde al tipo de variable.
</instruccion>

<restricciones>
Usa solo pandas, matplotlib y seaborn. No uses bucles for.
Cada gráfico debe tener título, ejes con etiqueta y unidad, y guardarse con plt.savefig()
en ../reports/figures/ con nombre en inglés (por ejemplo co2_distribution.png).
No interpretes resultados: solo dame el código.
</restricciones>

<formato>
Primero la explicación paso a paso en una lista corta. Luego un bloque de código por punto,
con comentarios en español.
</formato>
```

**Verificación y ajustes:** ejecuté todas las celdas sin errores y comprobé que las 4 figuras se guardaron en `reports/figures/`. Revisé la justificación de cada gráfico contra la Tabla 3 de mi EV08 (continua → histograma y boxplot; discreta con pocos valores → barras; nominal → barras ordenadas). Comprobé que `describe()` no trae la mediana con ese nombre ni el rango ni el RIC, por eso se calculan aparte; la mediana coincide con la columna `50%`. Verifiqué que las frecuencias de cada variable suman 14 624 y 100 %. Revisé que cada gráfica tenga título, ejes con etiqueta y unidad.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Autoverificación o crítica |
| Objetivo del prompt | Interpretar los resultados reales del análisis univariado y relacionarlos con la pregunta analítica, sin que la IA invente cifras |
| Evidencia del resultado | Celdas Markdown de interpretación del Momento 4 en `notebooks/analytical_report.ipynb` |

```text
Actúa como analista de datos senior. Este es el resultado real de mi análisis univariado
(14 624 vehículos de Canadá y EE. UU., 2014-2020). Pregunta analítica: ¿qué características
del vehículo influyen más en sus emisiones de CO₂ por km?

<resultados>
Cuantitativas (media | mediana | desv. est. | mín | Q1 | Q3 | máx | RIC):
- engine_size_l: 3.17 | 3.0 | 1.35 | 0.9 | 2.0 | 3.7 | 8.4 | 1.7
- cylinders: 5.64 | 6.0 | 1.85 | 3 | 4 | 6 | 16 | 2
- fuel_comb_l100km: 10.90 | 10.7 | 2.76 | 4.1 | 9.0 | 12.4 | 26.1 | 3.4
- co2_g_km: 253.0 | 246.7 | 59.86 | 95.7 | 209.0 | 290.2 | 536.9 | 81.2

Frecuencias (%):
- vehicle_group: Car 50.98, SUV 26.63, Pickup 8.54, Two-seater 6.50, Station wagon 3.80,
  Special purpose 1.55, Van 1.09, Minivan 0.90
- fuel_type: Regular gasoline 48.38, Premium gasoline 46.42, Diesel 2.37, Ethanol (E85) 2.22,
  Midgrade gasoline 0.58, Natural gas 0.03 (4 vehículos)
- transmission_type: Automatic 77.17, Manual 15.02, CVT 7.80
- source: USA 59.05, Canada 40.95
- cylinders (conteo): 3: 191, 4: 6 299, 5: 54, 6: 4 861, 8: 2 796, 10: 85, 12: 331, 16: 7

Gráficas: el histograma de CO₂ tiene un solo pico entre 200 y 260 g/km y una cola larga
hacia la derecha. El boxplot muestra muchos puntos atípicos por encima de unos 410 g/km
y ninguno por debajo.
</resultados>

Redacta una interpretación breve (2 a 3 frases) para cada bloque: CO₂, cilindrada y cilindros,
clase de vehículo, combustible y transmisión. Cada una debe decir qué muestra el dato
y por qué importa para la pregunta analítica.

Usa solo las cifras que te di. No inventes valores ni porcentajes.
Al final, revisa tu propia respuesta y señala si alguna afirmación no se sostiene con estos datos.
```

**Verificación y ajustes:** contrasté cada cifra de la interpretación con las salidas del notebook y todas coinciden. Comprobé el cálculo del límite de atípicos (290,2 + 1,5 × 81,2 = 412,0 g/km). En su autoverificación, la IA señaló que la frase sobre los motores grandes es una hipótesis y no un hallazgo, porque el análisis univariado no relaciona variables; la dejé redactada como algo que se comprueba en la subpregunta 1. También señaló que no tenía el número de atípicos, así que lo calculé en el notebook. Ubiqué cada interpretación debajo de su resultado.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 5. Análisis bivariado y por segmentos

*Usa la IA para responder las subpreguntas con `groupby()`, `agg()`, `pivot_table()` y correlaciones, y para analizar valores atípicos o, si aplica, una prueba de hipótesis.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Descomposición o encadenamiento de prompts, Restricciones, Formato de salida |
| Objetivo del prompt | Responder las subpreguntas con tablas de correlación, `groupby()` + `agg()`, `pivot_table()` y `pd.cut()`, y caracterizar los vehículos atípicos |
| Evidencia del resultado | Sección «Momento 5. Análisis bivariado y por segmentos» de `notebooks/analytical_report.ipynb` |

```text
Actúa como analista de datos senior que enseña análisis bivariado con Pandas.

<contexto>
Notebook: notebooks/analytical_report.ipynb. DataFrame df ya cargado (14 624 vehículos de
Canadá y EE. UU., 2014-2020). Pregunta analítica: ¿qué características del vehículo influyen
más en sus emisiones de CO₂ por km (co2_g_km)?
Columnas: source, year (solo EE. UU.), make, model, vehicle_group, engine_size_l, cylinders,
transmission_type, gears, fuel_type, fuel_comb_l100km, co2_g_km.
Ya calculé: límite superior de atípicos de CO₂ = 412,0 g/km (Q3 + 1,5 × RIC).
</contexto>

<subpreguntas>
1. ¿Qué relación hay entre engine_size_l y cylinders con co2_g_km?
2. ¿Cómo varía co2_g_km según vehicle_group?
3. ¿fuel_type y transmission_type cambian co2_g_km cuando se compara con la misma cilindrada?
4. ¿Cómo evolucionó co2_g_km medio entre 2014 y 2020? (solo source == 'USA')
5. ¿Hay diferencias de co2_g_km entre Canadá y EE. UU. dentro de la misma clase?
6. ¿Qué características tienen los vehículos atípicos (co2_g_km > 412,0)?
</subpreguntas>

<instruccion>
Escribe el código para responder cada subpregunta con tablas, usando corr(), groupby() con agg(),
pivot_table() y pd.cut(). En la subpregunta 3 crea rangos de cilindrada con pd.cut() y excluye
Natural gas porque solo tiene 4 vehículos. En las tablas por grupo incluye siempre el conteo
de vehículos junto a la media.
</instruccion>

<restricciones>
Solo pandas. No hagas gráficas todavía. No uses bucles for. No interpretes resultados.
No uses fuel_comb_l100km como variable explicativa: el CO₂ se calcula a partir del consumo.
</restricciones>

<formato>
Un bloque de código por subpregunta, con un comentario que diga qué subpregunta responde
y comentarios en español en cada paso.
</formato>
```

**Verificación y ajustes:** ejecuté todas las celdas y comprobé que los resultados tienen sentido: la correlación de la cilindrada con el CO₂ (0,852) coincide con la que obtuve en la EV07 (0,854) con una diferencia mínima por la unión de los dos países. Revisé que `pd.cut()` dejara los 14 624 vehículos en los 5 rangos (4 859 + 3 503 + 3 327 + 1 087 + 1 848). Los `NaN` en las tablas de combustible y transmisión corresponden a combinaciones que no existen en los datos (por ejemplo, diésel en motores de más de 3 L), lo confirmé con las tablas de conteo. Los 196 atípicos coinciden con los del Momento 4. La celda de la subpregunta 5 generó una advertencia `Pandas4Warning`, que corregí (ver apartado 11).

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, Few-shot, Rol o persona, Delimitadores, Restricciones, Autoverificación o crítica |
| Objetivo del prompt | Interpretar los resultados reales de las 6 subpreguntas del análisis bivariado, siguiendo el estilo de mis interpretaciones anteriores y sin afirmar causalidad |
| Evidencia del resultado | Celdas «Interpretación S1» a «Interpretación S6» del Momento 5 en `notebooks/analytical_report.ipynb` y sección 5.2 de `reports/analytical_report.md` |

```text
Actúa como analista de datos senior. Estos son los resultados reales de mi análisis bivariado
(14 624 vehículos de Canadá y EE. UU., 2014-2020). Pregunta analítica: ¿qué características
del vehículo influyen más en sus emisiones de CO₂ por km?

<resultados>
S1. Correlación con co2_g_km: engine_size_l 0,852; cylinders 0,832. Entre engine_size_l y cylinders: 0,926.
CO₂ medio por cilindros (n): 3: 176,0 (191) | 4: 206,3 (6 299) | 5: 235,1 (54) | 6: 264,6 (4 861) |
8: 323,9 (2 796) | 10: 360,6 (85) | 12: 386,3 (331) | 16: 525,4 (7).

S2. CO₂ por clase, media / mediana / desv. est. (n): Van 396,1 / 393,8 / 41,4 (160) | Pickup 299,2 / 294,0 / 35,6 (1 249) |
Two-seater 289,7 / 285,0 / 76,2 (951) | Special purpose 272,2 / 251,0 / 50,1 (226) | Minivan 264,6 / 269,0 / 17,2 (132) |
SUV 264,1 / 256,6 / 50,4 (3 895) | Car 234,1 / 228,0 / 54,5 (7 456) | Station wagon 210,1 / 206,0 / 41,0 (555).

S3. CO₂ medio por rango de cilindrada y combustible (n):
≤ 2,0 L: Diesel 190,0 (128), E85 177,6 (20), Premium 212,7 (2 097), Regular 190,8 (2 612)
2,1-3,0 L: Diesel 260,1 (219), E85 223,1 (33), Premium 255,2 (1 618), Regular 223,1 (1 633)
3,1-4,0 L: E85 259,6 (110), Midgrade 251,9 (9), Premium 270,6 (1 307), Regular 273,5 (1 900)
4,1-5,0 L: E85 301,5 (58), Premium 315,8 (791), Regular 322,7 (237)
> 5,0 L: E85 315,8 (104), Midgrade 318,4 (76), Premium 355,5 (975), Regular 337,3 (693)
CO₂ medio por rango de cilindrada y transmisión (n):
≤ 2,0 L: Automatic 208,4 (2 983), CVT 171,8 (660), Manual 195,4 (1 216)
2,1-3,0 L: Automatic 244,8 (2 712), CVT 188,4 (293), Manual 245,8 (498)
3,1-4,0 L: Automatic 274,0 (2 878), CVT 226,1 (182), Manual 279,1 (267)
4,1-5,0 L: Automatic 315,4 (995), CVT 266,4 (6), Manual 332,7 (86)
> 5,0 L: Automatic 345,8 (1 718), Manual 333,5 (130), sin CVT

S4. Solo EE. UU., CO₂ medio (cilindrada media): 2014: 261,99 (3,34 L) | 2015: 256,55 (3,26) | 2016: 252,06 (3,15) |
2017: 251,96 (3,11) | 2018: 250,45 (3,07) | 2019: 251,58 (3,07) | 2020: 253,40 (3,12).

S5. Diferencia de CO₂ medio EE. UU. - Canadá por clase: Car 2,2 | Minivan 5,9 | Pickup 5,6 | SUV 1,5 |
Special purpose 47,5 (61 vehículos en Canadá, 165 en EE. UU.) | Station wagon -1,2 | Two-seater 8,9 | Van 17,4 (88 y 72).

S6. Atípicos (CO₂ > 412,0 g/km): 196 vehículos. Por clase: Van 75, Two-seater 65, SUV 25, Car 16, Pickup 15.
Por cilindros: 8: 115, 10: 3, 12: 71, 16: 7. Por combustible: Premium 119, Regular 71, E85 6.
Cilindrada media: 6,0 L en los atípicos y 3,1 L en el resto. CO₂ medio: 443,4 frente a 250,4 g/km.
</resultados>

<ejemplo>
Así redacté una interpretación del análisis univariado. Sigue el mismo estilo:
"La media (253,0 g/km) es mayor que la mediana (246,7 g/km). Eso coincide con la cola larga hacia la derecha
del histograma: la mayoría de los vehículos emite entre 209 y 290 g/km, pero un grupo menor llega hasta 536,9 g/km.
Para la pregunta analítica, esta variabilidad es lo que hay que explicar."
</ejemplo>

Redacta una interpretación de 3 a 4 frases para cada subpregunta (S1 a S6): qué muestra el dato,
con qué cifras, y qué implica para la pregunta analítica.

Usa solo las cifras que te di. No inventes valores. Cuando un grupo tenga pocos vehículos, adviértelo.
No afirmes causalidad: son relaciones observadas.
Al final, revisa tu respuesta y señala qué afirmaciones son más débiles y por qué.
```

**Verificación y ajustes:** la IA marcó como cifras derivadas las que calculó ella misma, así que agregué al notebook una celda de «cifras clave» que las calcula con los datos. Así detecté dos errores: la diferencia entre 4 y 8 cilindros es 117,5 g/km y no 117,6 (la IA restó valores ya redondeados), y la diferencia entre gasolina premium y regular dentro de un mismo rango va de −6,9 a 32,0 g/km, no de −2,9 a 32,1 (la IA omitió el rango de 4,1-5,0 L). Corregí las dos cifras. Para resolver la debilidad que señaló la IA sobre la clase y el tamaño del motor, agregué una tabla de cilindrada media por clase, que confirma que las clases que más emiten tienen motores más grandes. Mantuve la ventaja de la CVT como asociación y no como causa.

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 6. Visualización de datos

*Usa la IA para elegir el gráfico adecuado a cada tipo de variable, generar el código con Matplotlib o Seaborn (título, ejes, unidades, leyenda) y exportar las figuras a `reports/figures/`.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Generación de alternativas, Restricciones, Formato de salida |
| Objetivo del prompt | Generar las gráficas de cada subpregunta según el tipo de variable y elegir la mejor forma de mostrar una dispersión con 14 624 puntos |
| Evidencia del resultado | Gráficas del Momento 5 en `notebooks/analytical_report.ipynb`; figuras `engine_size_vs_co2.png`, `correlation_heatmap.png`, `co2_by_vehicle_class.png`, `co2_by_engine_range_transmission.png`, `co2_trend_usa.png` y `co2_by_class_country.png` en `reports/figures/` |

```text
Actúa como analista de datos senior experto en visualización con matplotlib y seaborn.

<contexto>
Notebook: notebooks/analytical_report.ipynb. DataFrame df ya cargado (14 624 vehículos).
Ya existen: df['engine_range'] (rangos de cilindrada creados con pd.cut), df_sin_gn (df sin Natural gas),
FIG_DIR = Path('..') / 'reports' / 'figures'.
Mi tabla de variables y gráficas (EV08): dos cuantitativas → dispersión; varias cuantitativas → mapa de calor;
cuantitativa por grupo cualitativo → boxplot o barras de promedios; cuantitativa en el tiempo → líneas.
</contexto>

<graficas>
1. Subpregunta 1: dispersión de engine_size_l vs co2_g_km, y mapa de calor de la correlación entre
   engine_size_l, cylinders y co2_g_km.
2. Subpregunta 2: boxplot de co2_g_km por vehicle_group, ordenado por la mediana.
3. Subpregunta 3: barras agrupadas del CO₂ medio por engine_range y transmission_type.
4. Subpregunta 4: líneas del CO₂ medio por año (solo source == 'USA').
5. Subpregunta 5: barras agrupadas del CO₂ medio por vehicle_group y source.
</graficas>

<instruccion>
Antes del código, propón 3 alternativas para la gráfica de dispersión, porque con 14 624 puntos
se superponen. Explica la ventaja y la desventaja de cada una y recomienda una.
Después escribe el código de las 5 gráficas usando la alternativa recomendada.
</instruccion>

<restricciones>
Solo pandas, matplotlib y seaborn. No uses bucles for.
Cada gráfica debe tener título, ejes con etiqueta y unidad, y leyenda cuando haya más de un grupo.
Guarda cada una con plt.savefig() en FIG_DIR con nombre en inglés y dpi=150.
No interpretes resultados.
</restricciones>

<formato>
Primero una tabla con las 3 alternativas (alternativa, ventaja, desventaja). Luego un bloque
de código por gráfica, con comentarios en español.
</formato>
```

**Verificación y ajustes:** la IA propuso tres alternativas para la dispersión (puntos semitransparentes con línea de tendencia, mapa de hexágonos y muestra aleatoria). Elegí la primera porque muestra todos los datos y deja ver los atípicos; descarté la muestra aleatoria porque dejaba fuera el 86 % de los vehículos. Ejecuté las 6 gráficas sin errores y comprobé que se guardaron en `reports/figures/`, que cada una tiene título, ejes con unidad y leyenda cuando hay grupos, y que el tipo de gráfica coincide con la Tabla 3 de mi EV08. Revisé que el coeficiente r = 0,852 del título de la dispersión coincide con la matriz de correlación. En la gráfica de líneas se fijó el eje y entre 200 y 300 g/km para no exagerar cambios de pocos gramos, como se ve en el material de buenas prácticas de visualización.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

*Usa la IA para redactar hallazgos (qué se encontró, con qué evidencia y qué implica), responder la pregunta analítica, proponer recomendaciones y reconocer limitaciones. Dale tus resultados reales: no le pidas que invente cifras.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Zero-shot, Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Obtener la respuesta a las subpreguntas y a la pregunta analítica, los hallazgos clave, las recomendaciones y las limitaciones a partir de los resultados e interpretaciones ya verificados en la conversación |
| Evidencia del resultado | Sección «Momento 6. Hallazgos, respuesta a la pregunta y recomendaciones» de `notebooks/analytical_report.ipynb`; secciones 6, 7 y 8 de `reports/analytical_report.md` |

```text
Como debe quedar en este punto, puedes darme los archivos, es que ya estoy bajo tiempo ya que debo entregar esta actividad ahorita
```

**Verificación y ajustes:** el prompt es corto porque se apoyó en todo el contexto anterior de la conversación (resultados reales e interpretaciones de los apartados 4 y 5). Revisé que cada hallazgo tenga una cifra que aparece en una salida del notebook; las cifras que no estaban impresas (144,8 g/km, 72,3 %, 186,0 g/km, 146,5 g/km, −3,3 %, 71,4 %) quedaron en la celda de cifras clave del Momento 6. Comprobé que cada recomendación se deriva de un hallazgo y que ninguna afirma causalidad. Revisé que las limitaciones correspondan a decisiones reales del proyecto: Canadá sin año, duplicados conservados y grupos pequeños.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 8. Informe analítico

*Usa la IA para estructurar el informe, redactar o mejorar el resumen ejecutivo, la metodología y las limitaciones, y revisar el formato APA 7.ª. Comprueba que cada referencia existe: la IA suele inventar fuentes.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Zero-shot, Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Generar el informe analítico con la estructura de 10 apartados exigida, las figuras numeradas e interpretadas, las referencias en APA 7.ª y la exportación a PDF |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` |

```text
Como debe quedar en este punto, puedes darme los archivos, es que ya estoy bajo tiempo ya que debo entregar esta actividad ahorita
```

**Verificación y ajustes:** comparé cada cifra del informe con las salidas del notebook y todas coinciden. Revisé que el informe tenga los 10 apartados pedidos (portada, resumen ejecutivo, contexto, datos, metodología, resultados, respuesta y hallazgos, recomendaciones, limitaciones y referencias) y que las 10 figuras estén numeradas, tituladas e interpretadas. Comprobé que cada referencia existe: el dataset de Kaggle y el de fueleconomy.gov los descargué yo; Hunter (2007) y Tukey (1977) los usé en la EV08; verifiqué los DOI de McKinney (2010) y Waskom (2021). Agregué la cita de Claude como asistente de IA en formato APA.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 9. Versionamiento y documentación del repositorio

*Usa la IA para redactar el README (descripción, resultados, estructura e instrucciones de ejecución), revisar `requirements.txt` y `.gitignore`, o resolver dudas de Git (ramas, fusiones, etiqueta `v1.0.0`).*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Zero-shot, Descomposición o encadenamiento de prompts |
| Objetivo del prompt | Actualizar el README con la descripción, los resultados principales con dos figuras, la estructura del repositorio, las instrucciones de ejecución y el enlace a la bitácora |
| Evidencia del resultado | `README.md` |

```text
Como debe quedar en este punto, puedes darme los archivos, es que ya estoy bajo tiempo ya que debo entregar esta actividad ahorita
```

**Verificación y ajustes:** revisé que la estructura del repositorio del README coincida con las carpetas reales, que los enlaces a `prompts.md`, al informe y a las figuras funcionen en GitHub y que los resultados citados coincidan con el informe. Mantuve la sección de preparación de datos de la EV07. Comprobé las instrucciones de ejecución reiniciando el kernel y ejecutando todo el notebook de principio a fin sin errores, y que `requirements.txt` incluya matplotlib y seaborn.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 10. Sustentación

*Usa la IA para estructurar la presentación de 8 a 10 minutos, escoger las visualizaciones clave o practicar con preguntas que podría hacerte el instructor.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Formato de salida |
| Objetivo del prompt | Preparar la sustentación: estructura de 8 a 10 minutos, visualizaciones clave y práctica con preguntas posibles del instructor |
| Evidencia del resultado | Guion de la presentación basado en las secciones 5 a 8 de `reports/analytical_report.md` y en las figuras 5, 7 y 8 |

```text
Actúa como instructor del SENA. Con base en mi informe, propón una estructura de 8 a 10 minutos para la sustentación, las 3 visualizaciones clave y 5 preguntas que podría hacerme sobre el código y las cifras.
```

**Verificación y ajustes:** revisé que los tiempos sumen entre 8 y 10 minutos y que la estructura cubra lo que pide la guía: problema y pregunta, datos y preparación, 2 o 3 visualizaciones, respuesta y recomendaciones, limitaciones y un ejemplo de la bitácora. Comprobé que las cifras de las respuestas sugeridas coinciden con las salidas del notebook (r = 0,852; límite de 412,0 g/km; 196 atípicos; cambio de 253,0 a 252,9 g/km al quitar duplicados). Practiqué las 5 preguntas en voz alta y reescribí las respuestas con mis palabras.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 11. Depuración y corrección de errores

*Registra aquí los prompts con los que resolviste errores de ejecución o resultados incorrectos. Incluye el mensaje de error y el código afectado dentro del prompt.*

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Claude (Opus 5.5) |
| Técnica(s) de prompting | Zero-shot, Delimitadores |
| Objetivo del prompt | Corregir la advertencia `Pandas4Warning` del código de la subpregunta 5 (columna nueva en un DataFrame con columnas MultiIndex) y completar el número de atípicos en la interpretación del CO₂ |
| Evidencia del resultado | Celda de la subpregunta 5 en el Momento 5 de `notebooks/analytical_report.ipynb` |

```text
Dame todo esto corregido por favro para continuar

[Adjunto: fragmento de la respuesta anterior de la IA]
Todo el análisis bivariado corrió y los resultados coinciden con los míos. Hay dos cosas por resolver.

1. Falta reemplazar [X] e [Y]

En la interpretación del CO₂ (Momento 4) sigue el marcador. Tu celda de atípicos dio 196 vehículos (1,34 %), así que esa parte debe quedar:

…son 196 vehículos (1,34 %), y no hay atípicos por debajo.

2. Hay una advertencia en la subpregunta 5, y te sirve para la bitácora

En la celda de Canadá vs. EE. UU. salió esto:

Pandas4Warning: Setting a new column on a DataFrame with a MultiIndex using a key that is not
a full-length tuple is deprecated and will raise in a future version.

Es un error del código que te di. La tabla tiene columnas de dos niveles, por ejemplo ('mean', 'USA'), y la columna nueva se creó con un solo nombre. Hoy funciona, pero en una versión futura de pandas fallará.
```

**Verificación y ajustes:** la advertencia apareció al ejecutar el código que la IA había generado para la subpregunta 5. La tabla de `pivot_table()` con `aggfunc=['mean', 'count']` tiene columnas de dos niveles, y la columna nueva se creaba con un solo nombre. La corrección fue crearla con la tupla completa `('diferencia_usa_canada', '')`. Volví a ejecutar la celda, comprobé que la advertencia ya no aparece y que las diferencias por clase siguen iguales (2,2; 5,9; 5,6; 1,5; 47,5; −1,2; 8,9; 17,4). Revisé en la documentación de pandas que el acceso a columnas MultiIndex con tuplas es la forma correcta.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

**Prompt 3:**

| Campo | Registro |
|---|---|
| Herramienta y versión | |
| Técnica(s) de prompting | |
| Objetivo del prompt | |
| Evidencia del resultado | |

```text

```

**Verificación y ajustes:**

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

Marca con una X las técnicas que aplicaste en cada apartado.

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | X | X | X | | X | | | | | |
| 2. Diccionario de datos | | X | X | X | X | | X | | X | | | |
| 3. Carga y validación | | | X | X | X | X | X | | | | | |
| 4. Análisis univariado | | | X | X | X | X | X | X | X | | X | |
| 5. Análisis bivariado | | X | X | X | X | X | X | | X | | X | |
| 6. Visualización | | | X | X | X | X | X | | | | | X |
| 7. Hallazgos | X | | | | | | | | X | | | |
| 8. Informe | X | | | | | | | | X | | | |
| 9. Repositorio | X | | | | | | | | X | | | |
| 10. Sustentación | | | X | X | X | | | | | | | |
| 11. Depuración | X | | | | | X | | | | | | |

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 5. Análisis bivariado | El código de la subpregunta 5 creaba una columna nueva en un DataFrame con columnas MultiIndex usando un solo nombre, lo que genera `Pandas4Warning` y fallará en versiones futuras de pandas | Al ejecutar la celda apareció la advertencia en la salida del notebook | Se creó la columna con la tupla completa `('diferencia_usa_canada', '')` y se verificó que los resultados no cambiaron (apartado 11) |
| 5. Análisis bivariado | En la interpretación, la IA calculó la diferencia entre 4 y 8 cilindros restando valores redondeados (117,6 g/km en vez de 117,5) | Agregué al notebook una celda que calcula las cifras derivadas con los datos sin redondear | Usé el valor calculado en el notebook (117,5 g/km) |
| 5. Análisis bivariado | La IA dijo que la gasolina premium y la regular se separan entre −2,9 y 32,1 g/km dentro de un rango, pero omitió el rango de 4,1-5,0 L | La celda de cifras clave mostró la diferencia en todos los rangos | Corregí el rango a −6,9 y 32,0 g/km en el notebook y en el informe |
| Momento 1 (práctica) | El código para calcular la media cargaba el archivo con la ruta `data/processed/...`, que falla desde la carpeta `notebooks/` | Al revisar dónde se ejecuta el notebook | Usé la ruta relativa `../data/processed/...` con `Path` |
| | | | |
| | | | |

### 12.3 Reflexión final

Responde en un párrafo cada pregunta:

1. ¿En qué apartados te ayudó más la IA y por qué?
2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.
3. ¿Qué decisiones del proyecto tomaste tú y no la IA?
4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?

**1. ¿En qué apartados te ayudó más la IA y por qué?**
Me ayudó más en el código del análisis bivariado y de las gráficas (apartados 5 y 6), porque escribir `pivot_table()`, `pd.cut()` y gráficas con título, ejes y leyenda desde cero me habría tomado mucho más tiempo. También me ayudó a ordenar las subpreguntas al inicio, que guiaron todo el análisis.

**2. ¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.**
El contexto estructurado con delimitadores. En la práctica del Momento 1, el prompt zero-shot «¿Cómo calculo la media de una columna en pandas?» devolvió un ejemplo con un DataFrame inventado de nombres y edades, mientras que el prompt con rol, contexto (mis columnas y tipos), restricciones y formato devolvió código listo para mi dataset con `co2_g_km` y `vehicle_group`. También funcionó la autoverificación: al pedirle a la IA que revisara sus propias interpretaciones, señaló las cifras que había calculado ella, y así encontré dos errores.

**3. ¿Qué decisiones del proyecto tomaste tú y no la IA?**
Decidí conservar las 465 filas duplicadas después de comprobar que solo cambiaban el CO₂ medio en 0,1 g/km. Elegí la gráfica de dispersión con transparencia entre las tres alternativas que propuso la IA, descarté usar el consumo de combustible como variable explicativa y decidí qué interpretaciones mantener como asociaciones y no como causas. También revisé que las gráficas correspondieran a la tabla de mi EV08.

**4. ¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
Aprendí que la IA responde mejor cuando le doy mis columnas, mis resultados reales y lo que no debe hacer. Pedirle que no interpretara cifras que no había visto evitó que inventara datos, y separar la tarea en varios prompts (primero el código, luego la interpretación) dio respuestas más precisas. También aprendí que no basta con que el código corra: hay que revisar cada cifra, porque la IA puede equivocarse en cálculos sencillos.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| 2. Diccionario de datos | [`docs/ai_conversations/data_dictionary.md`](docs/ai_conversations/data_dictionary.md) |
| 10. Sustentación | [`docs/ai_conversations/presentation_guide.md`](docs/ai_conversations/presentation_guide.md) |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Sebastian Hurtado Torres **Fecha:** 2 de diciembre de 2026

> En la lista de referencias del informe, cita el asistente de IA en formato APA 7.ª. Por ejemplo:
> OpenAI. (2025). *ChatGPT* (versión del 15 de octubre) [Modelo de lenguaje de gran tamaño]. https://chat.openai.com