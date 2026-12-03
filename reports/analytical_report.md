<div class="cover">

# Informe analítico: ¿qué características del vehículo influyen más en sus emisiones de CO₂?

**Proyecto:** Emisiones de CO₂ de vehículos

**Aprendiz:** Sebastian Hurtado Torres

**Ficha:** 3169901

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial

**Programa:** Tecnología en Análisis y Desarrollo de Software – Ciencia de datos con Python

**Instructor:** Carlos Navia

Servicio Nacional de Aprendizaje – SENA · Centro de Tecnología de la Manufactura Avanzada – Regional Antioquia

**Fecha:** 2 de diciembre de 2026

</div>

## 1. Resumen ejecutivo

**Pregunta:** ¿qué características del vehículo (cilindrada, número de cilindros, tipo de combustible, transmisión y clase) influyen más en sus emisiones de CO₂ por kilómetro?

**Respuesta:** el factor más asociado a las emisiones es el **tamaño del motor**. La cilindrada tiene una correlación de 0,852 con el CO₂, y los vehículos de más de 5,0 L emiten en promedio 344,9 g/km frente a 200,2 g/km de los de 2,0 L o menos (+72,3 %). La **clase de vehículo** es el segundo factor (de 210,1 g/km en station wagon a 396,1 g/km en vans), en buena parte porque cada clase tiene motores de distinto tamaño. Con la misma cilindrada, el combustible, el país y el año de modelo cambian poco las emisiones, y la transmisión CVT se asocia con 36,5 a 56,4 g/km menos que la automática.

**Recomendaciones principales:** usar la cilindrada como criterio central para clasificar vehículos por emisiones, priorizar motores pequeños en compras de vehículos y flotas, y focalizar el control en vans y vehículos de 8 o más cilindros, que concentran las emisiones extremas.

## 2. Contexto y pregunta analítica

El transporte por carretera es una de las fuentes de CO₂ que más dependen de decisiones de compra: el vehículo que se elige determina cuánto emitirá durante toda su vida útil. Saber qué características del vehículo se asocian con más emisiones ayuda a compradores, empresas con flotas y entidades que diseñan etiquetas, impuestos o programas de control.

**Propósito:** identificar, con datos oficiales de Canadá y EE. UU., qué características técnicas del vehículo se asocian más con sus emisiones de CO₂ por kilómetro.

**Tipo de análisis:** descriptivo y diagnóstico.

**Subpreguntas:**

| # | Subpregunta |
|-|----------------------------------|
| 1 | ¿Qué relación hay entre la cilindrada y el número de cilindros con el CO₂ por km? |
| 2 | ¿Cómo varían las emisiones de CO₂ según la clase de vehículo? |
| 3 | ¿El combustible y la transmisión cambian las emisiones con la misma cilindrada? |
| 4 | ¿Cómo evolucionaron las emisiones medias entre 2014 y 2020? (solo EE. UU.) |
| 5 | ¿Hay diferencias de emisiones entre Canadá y EE. UU. en la misma clase? |

## 3. Datos

### 3.1 Fuentes y confiabilidad

| Dataset | Fuente | Contenido | Confiabilidad |
|---|---|---|---|
| CO₂ Emission by Vehicles | Kaggle (Podder, 2020), con datos abiertos del Gobierno de Canadá | 7 385 configuraciones de vehículos, modelos 2014-2020; CO₂ en g/km | Alta: datos oficiales de pruebas de consumo; publicado en Kaggle con su diccionario de datos |
| Fuel Economy Data | fueleconomy.gov (U.S. Department of Energy y U.S. Environmental Protection Agency) | 50 407 vehículos, modelos 1984-2027; CO₂ en g/milla | Alta: fuente gubernamental oficial y actualizada |

Los dos datasets se limpiaron por separado y se unieron en `vehicles_consolidated.csv`: 14 624 vehículos (5 988 de Canadá y 8 636 de EE. UU., modelos 2014-2020, solo con motor de combustión) y 12 columnas comunes, con el CO₂ convertido a g/km.

### 3.2 Diccionario de datos

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `source` | País de origen del registro (Canada / USA) | str | Cualitativa nominal (dicotómica) | — |
| `year` | Año de modelo; solo existe en los datos de EE. UU. | float64 | Cuantitativa discreta (intervalo) | Año |
| `make` | Marca del fabricante | str | Cualitativa nominal | — |
| `model` | Modelo del vehículo | str | Cualitativa nominal | — |
| `vehicle_group` | Clase armonizada en 8 grupos | str | Cualitativa nominal | — |
| `engine_size_l` | Cilindrada del motor | float64 | Cuantitativa continua (razón) | L |
| `cylinders` | Número de cilindros | int64 | Cuantitativa discreta | Cilindros |
| `transmission_type` | Automatic, Manual o CVT | str | Cualitativa nominal | — |
| `gears` | Número de marchas (nulo en algunas CVT) | float64 | Cuantitativa discreta | Marchas |
| `fuel_type` | Tipo de combustible (6 categorías) | str | Cualitativa nominal | — |
| `fuel_comb_l100km` | Consumo combinado | float64 | Cuantitativa continua (razón) | L/100 km |
| `co2_g_km` | Emisiones de CO₂ por el escape | float64 | Cuantitativa continua (razón) | g/km |

### 3.3 Preparación y limpieza (EV05 a EV07)

- **Duplicados:** se eliminaron 1 103 duplicados exactos y 294 implícitos en Canadá, y 40 en la EPA.
- **Valores centinela:** el valor `co2 = -1` de la EPA se trató como nulo y se usó el CO₂ del escape convertido a g/km.
- **Estandarización:** marcas y modelos en mayúsculas y sin espacios dobles; transmisión separada en tipo y número de marchas; 16 y 34 clases originales agrupadas en 8 clases comunes.
- **Unión:** `concat` de los dos países después de armonizar columnas y unidades.
- **Validación final (EV09):** el dataset carga con 14 624 filas y 12 columnas. Los 561 nulos de `gears` son todos CVT (no aplica) y se conservan. Las 465 filas duplicadas que aparecieron al reducir a 12 columnas se conservan, porque al quitarlas el CO₂ medio solo cambia de 253,0 a 252,9 g/km.

## 4. Metodología

- **Herramientas:** Python con pandas 3 para el manejo de datos, y Matplotlib y Seaborn para las gráficas, en un notebook de Jupyter (`notebooks/analytical_report.ipynb`) ejecutado en VS Code.
- **Análisis univariado:** medidas de tendencia central (media, mediana) y de dispersión (desviación estándar, rango, cuartiles y rango intercuartílico) con `describe()`, frecuencias absolutas y relativas con `value_counts()`, y detección de atípicos con el criterio de Tukey (Q3 + 1,5 × RIC).
- **Análisis bivariado:** correlación de Pearson con `corr()`, comparación de grupos con `groupby()` y `agg()`, tablas cruzadas con `pivot_table()` y rangos de cilindrada con `pd.cut()` para comparar combustibles y transmisiones con motores de tamaño similar.
- **Visualización:** cada gráfica se eligió según el tipo de variable, siguiendo la tabla de la evidencia EV08 (histograma y boxplot para continuas, barras para categóricas y discretas, dispersión y mapa de calor para dos o más cuantitativas, líneas para el tiempo).
- **Uso de inteligencia artificial:** se usó Claude (Opus 5.5) como asistente en cada etapa: plantear las subpreguntas, construir el diccionario de datos, generar y depurar el código, elegir las gráficas e interpretar resultados. Se aplicaron 11 técnicas de prompting (rol, contexto estructurado, formato de salida, delimitadores, restricciones, few-shot, cadena de pensamiento, encadenamiento de prompts, autoverificación, generación de alternativas y zero-shot). Todo el código se ejecutó y cada cifra se contrastó con las salidas del notebook; los errores detectados en las respuestas de la IA se corrigieron y están documentados en la bitácora `prompts.md`.

## 5. Resultados

### 5.1 Análisis univariado

| Variable | Media | Mediana | Desv. est. | Mín. | Q1 | Q3 | Máx. | RIC |
|---|---|---|---|---|---|---|---|---|
| Cilindrada (L) | 3,17 | 3,0 | 1,35 | 0,9 | 2,0 | 3,7 | 8,4 | 1,7 |
| Cilindros | 5,64 | 6,0 | 1,85 | 3 | 4 | 6 | 16 | 2 |
| Consumo (L/100 km) | 10,90 | 10,7 | 2,76 | 4,1 | 9,0 | 12,4 | 26,1 | 3,4 |
| CO₂ (g/km) | 253,00 | 246,7 | 59,86 | 95,7 | 209,0 | 290,2 | 536,9 | 81,2 |

![Figura 1. Distribución de las emisiones de CO₂.](figures/co2_distribution.png)

**Figura 1.** Distribución de las emisiones de CO₂. La media (253,0 g/km) es mayor que la mediana (246,7 g/km) y hay una cola larga hacia la derecha: la mayoría emite entre 209 y 290 g/km, pero algunos vehículos llegan a 536,9 g/km.

![Figura 2. Boxplot de las emisiones de CO₂.](figures/co2_boxplot.png){width=75%}

**Figura 2.** Boxplot de las emisiones de CO₂. Hay 196 vehículos atípicos (1,34 %) por encima de 412,0 g/km y ninguno por debajo.

![Figura 3. Número de vehículos según el número de cilindros.](figures/cylinders_count.png)

**Figura 3.** Número de vehículos por cilindros. Predominan los motores de 4 (6 299), 6 (4 861) y 8 cilindros (2 796).

![Figura 4. Número de vehículos por clase.](figures/vehicles_by_class.png)

**Figura 4.** Número de vehículos por clase. Automóviles (50,98 %) y SUV (26,63 %) son más de tres cuartas partes del dataset; vans (1,09 %) y minivans (0,90 %) son las clases más pequeñas, así que sus resultados se leen con cautela. En combustible predominan la gasolina regular (48,38 %) y la premium (46,42 %), y en transmisión la automática (77,17 %).

### 5.2 Análisis bivariado

![Figura 5. Cilindrada vs. emisiones de CO₂.](figures/engine_size_vs_co2.png)

**Figura 5.** Cilindrada vs. CO₂. La nube de puntos sube con la cilindrada y la línea de tendencia confirma una relación positiva fuerte (r = 0,852).

![Figura 6. Matriz de correlación de Pearson.](figures/correlation_heatmap.png){width=50%}

**Figura 6.** Matriz de correlación. La cilindrada (0,852) y los cilindros (0,832) se correlacionan fuertemente con el CO₂ y entre sí (0,926): miden casi lo mismo, el tamaño del motor. Entre 4 y 8 cilindros, el CO₂ medio sube de 206,3 a 323,9 g/km (+117,5 g/km).

![Figura 7. Emisiones de CO₂ por clase de vehículo.](figures/co2_by_vehicle_class.png)

**Figura 7.** CO₂ por clase. Las vans tienen el CO₂ medio más alto (396,1 g/km) y los station wagon el más bajo (210,1 g/km), una diferencia de 186,0 g/km. Las clases que más emiten son también las de motores más grandes (vans 5,13 L de cilindrada media; station wagon 2,18 L).

![Figura 8. CO₂ medio por rango de cilindrada y tipo de transmisión.](figures/co2_by_engine_range_transmission.png)

**Figura 8.** CO₂ por rango de cilindrada y transmisión. En todos los rangos, el CO₂ sube con la cilindrada. La CVT emite entre 36,5 y 56,4 g/km menos que la automática en el mismo rango; manual y automática quedan parecidas. Con el combustible, la gasolina premium y la regular se separan entre −6,9 y 32,0 g/km dentro de un mismo rango, mucho menos que los 146,5 g/km que separan a la gasolina regular entre el rango más pequeño y el más grande.

![Figura 9. Evolución del CO₂ medio en EE. UU.](figures/co2_trend_usa.png)

**Figura 9.** Evolución del CO₂ medio en EE. UU. Bajó de 261,99 g/km en 2014 a 250,45 g/km en 2018 y subió a 253,40 g/km en 2020: −8,59 g/km en total (−3,3 %), al mismo ritmo que la cilindrada media (3,34 L → 3,07 L → 3,12 L).

![Figura 10. CO₂ medio por clase: Canadá vs. EE. UU.](figures/co2_by_class_country.png)

**Figura 10.** Canadá vs. EE. UU. En 6 de 8 clases, la diferencia es menor de 10 g/km. Las excepciones, special purpose (47,5 g/km) y van (17,4 g/km), son clases con pocos vehículos.

**Valores atípicos:** los 196 vehículos con más de 412,0 g/km tienen 8 o más cilindros, una cilindrada media de 6,0 L (frente a 3,1 L del resto) y un CO₂ medio de 443,4 g/km; el 71,4 % son vans o two-seater.

## 6. Respuesta a la pregunta analítica y hallazgos clave

**Respuesta:** la característica que más influye en las emisiones de CO₂ por kilómetro es el **tamaño del motor** (cilindrada, r = 0,852; cilindros, r = 0,832). Los vehículos de más de 5,0 L emiten en promedio 344,9 g/km frente a 200,2 g/km de los de 2,0 L o menos (+72,3 %). La **clase** es el segundo factor, en buena parte porque refleja el tamaño del motor. La **transmisión** muestra una diferencia moderada a favor de la CVT, y el **combustible**, el **año** y el **país** tienen diferencias pequeñas con la misma cilindrada.

**Hallazgos clave:**

1. **El tamaño del motor es el factor más asociado al CO₂.** Evidencia: r = 0,852 y 144,8 g/km de diferencia entre el rango de cilindrada más pequeño y el más grande. Implicación: la cilindrada es el mejor indicador sencillo para anticipar las emisiones.
2. **Las emisiones extremas se concentran en vans y deportivos de 8 o más cilindros.** Evidencia: los 196 atípicos tienen 8 o más cilindros y el 71,4 % son vans o two-seater. Implicación: un grupo pequeño (1,34 %) explica los valores más altos.
3. **La CVT se asocia con menos emisiones en el mismo rango de cilindrada.** Evidencia: entre 36,5 y 56,4 g/km menos que la automática. Implicación: la transmisión importa, aunque hay que confirmar si la diferencia se debe a la caja o a otras características de esos vehículos.
4. **El combustible pesa poco con la misma cilindrada.** Evidencia: premium y regular se separan entre −6,9 y 32,0 g/km dentro de un rango. Implicación: el tipo de gasolina no es una palanca importante para reducir emisiones.
5. **Las emisiones medias bajaron poco entre 2014 y 2020.** Evidencia: −8,59 g/km (−3,3 %) en EE. UU. Implicación: la mejora en el tiempo es pequeña frente a la diferencia que produce elegir un motor más pequeño.

## 7. Recomendaciones

1. **Usar la cilindrada como criterio principal** para clasificar vehículos por emisiones en programas de etiquetado, impuestos o incentivos (hallazgo 1).
2. **Priorizar motores de 2,0 L o menos y 4 cilindros** en la compra de vehículos y flotas cuando el uso lo permita: emiten en promedio 144,8 g/km menos que los de más de 5,0 L (hallazgos 1 y 5).
3. **Focalizar el control de emisiones en vans y vehículos de 8 o más cilindros**, que concentran los valores extremos (hallazgo 2).
4. **Evaluar la transmisión CVT** en vehículos de uso urbano y de flota, confirmando antes la ventaja con datos de peso y tecnología híbrida (hallazgo 3).

## 8. Limitaciones y próximos pasos

**Limitaciones:**

- **Cobertura:** solo vehículos de Canadá y EE. UU., modelos 2014-2020; los resultados pueden no aplicar a otros mercados, como el colombiano.
- **Período:** el dataset de Canadá no tiene año de modelo, así que la evolución en el tiempo solo se analizó con EE. UU.
- **Variables faltantes:** no hay peso, tracción, potencia ni tecnología híbrida, que también influyen en las emisiones y pueden explicar parte de la ventaja de la CVT.
- **Calidad de los datos:** se conservaron 465 filas duplicadas tras la armonización (cambian el CO₂ medio solo 0,1 g/km) y algunas combinaciones tienen muy pocos vehículos (por ejemplo, 6 CVT de 4,1-5,0 L y 7 vehículos de 16 cilindros).
- **Tipo de análisis:** las relaciones encontradas son asociaciones, no prueban causalidad.

**Próximos pasos:**

- Incluir peso, potencia y tecnología del vehículo.
- Actualizar el análisis con modelos posteriores a 2020.
- Comparar con datos de Colombia, por ejemplo de las revisiones técnico-mecánicas.
- Probar un modelo de regresión que mida el efecto de cada característica controlando por las demás.

## 9. Referencias

Anthropic. (2026). *Claude* (Opus 5.5) [Modelo de lenguaje de gran tamaño]. https://claude.ai

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

McKinney, W. (2010). Data structures for statistical computing in Python. En S. van der Walt y J. Millman (Eds.), *Proceedings of the 9th Python in Science Conference* (pp. 56–61). https://doi.org/10.25080/Majora-92bf1922-00a

Podder, D. (2020). *CO2 emission by vehicles* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/debajyotipodder/co2-emission-by-vehicles

Tukey, J. W. (1977). *Exploratory data analysis*. Addison-Wesley.

U.S. Department of Energy y U.S. Environmental Protection Agency. (s. f.). *Fuel economy data* [Conjunto de datos]. Recuperado el 5 de noviembre de 2026, de https://www.fueleconomy.gov/feg/download.shtml

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021
