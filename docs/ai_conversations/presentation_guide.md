# Guía de sustentación: Emisiones de CO₂ de vehículos (EV09)

Respuesta de Claude (Opus 5.5) al Prompt 1 del apartado 10 de `prompts.md`.

## Estructura (9 a 10 minutos)

| # | Tiempo | Bloque | Qué mostrar | Qué decir |
|---|---|---|---|---|
| 1 | 1 min | Problema y pregunta | Sección 2 del informe | El vehículo que se compra define cuánto CO₂ emite durante toda su vida útil. Pregunta: ¿qué características del vehículo influyen más en sus emisiones por km? Análisis descriptivo y diagnóstico, con 5 subpreguntas. |
| 2 | 1,5 min | Datos y preparación | Sección 3 del informe | Dos fuentes oficiales: Canadá (Kaggle) y EE. UU. (fueleconomy.gov). Limpieza en la EV07 y unión en 14 624 vehículos, 2014-2020, con 12 columnas. Decisiones: los 561 nulos de `gears` son CVT y se conservan; los 465 duplicados se conservan porque solo cambian el CO₂ medio de 253,0 a 252,9 g/km. |
| 3 | 1 min | Metodología | Sección 4 del informe | Pandas, Matplotlib y Seaborn. Univariado con `describe()` y `value_counts()`; bivariado con `corr()`, `groupby()`, `pivot_table()` y `pd.cut()`. Gráficas elegidas según la tabla de la EV08. |
| 4 | 3 min | Resultados: 3 visualizaciones | Figuras 5, 7 y 8 | Ver la sección siguiente. |
| 5 | 1,5 min | Respuesta y recomendaciones | Secciones 6 y 7 | El tamaño del motor es el factor más asociado al CO₂; la clase es el segundo. Recomendaciones: la cilindrada como criterio de clasificación, priorizar motores pequeños, focalizar el control en vans y motores de 8 o más cilindros, evaluar la CVT. |
| 6 | 0,5 min | Limitaciones | Sección 8 | Solo Canadá y EE. UU.; Canadá sin año; sin peso ni tecnología híbrida; las relaciones son asociaciones, no causalidad. |
| 7 | 1 min | Ejemplo de la bitácora | `prompts.md`, apartado 5, Prompt 2 | Le di a la IA mis resultados reales y le pedí que revisara su propia respuesta. Al calcular las cifras en el notebook encontré dos errores: 117,6 en vez de 117,5 g/km, y el rango de premium contra regular. Están corregidos y registrados en la tabla 12.2. |

## Las 3 visualizaciones clave

1. **Figura 5. Cilindrada vs. CO₂ (`engine_size_vs_co2.png`).** Es la respuesta principal: la nube de puntos sube con la cilindrada y r = 0,852. Menciona que elegiste los puntos semitransparentes entre 3 alternativas porque muestran los 14 624 vehículos.
2. **Figura 8. CO₂ por rango de cilindrada y transmisión (`co2_by_engine_range_transmission.png`).** Muestra dos cosas a la vez: el CO₂ sube con el tamaño del motor en todas las transmisiones, y la CVT emite entre 36,5 y 56,4 g/km menos que la automática en el mismo rango.
3. **Figura 7. CO₂ por clase (`co2_by_vehicle_class.png`).** Las vans emiten 186,0 g/km más que los station wagon, y las clases que más emiten son las de motores más grandes (vans 5,13 L, station wagon 2,18 L). Sirve para explicar por qué la clase es el segundo factor.

## 5 preguntas que podría hacer el instructor

**1. ¿Qué hace `pd.cut()` en tu código y por qué lo usaste?**
Divide la cilindrada, que es continua, en 5 rangos (≤ 2,0 L, 2,1-3,0 L, 3,1-4,0 L, 4,1-5,0 L y > 5,0 L) con los límites de `bins=[0, 2, 3, 4, 5, 9]`. Lo usé para comparar combustibles y transmisiones con motores de tamaño parecido. Si los comparo sin eso, la diferencia podría deberse al tamaño del motor y no al combustible o a la caja.

**2. ¿Qué significa r = 0,852? ¿Eso prueba que la cilindrada causa más emisiones?**
Es el coeficiente de correlación de Pearson entre la cilindrada y el CO₂. Va de −1 a 1, y 0,852 es una relación positiva fuerte: cuando una sube, la otra tiende a subir. No prueba causalidad: solo dice que se mueven juntas. Por eso en el informe hablo de «asociación».

**3. ¿Cómo calculaste el límite de 412,0 g/km para los atípicos?**
Con el criterio de Tukey: Q3 + 1,5 × RIC. Q3 es 290,2 y el RIC (Q3 − Q1) es 81,2, entonces 290,2 + 1,5 × 81,2 = 412,0 g/km. Hay 196 vehículos por encima (1,34 %) y ninguno por debajo del límite inferior.

**4. ¿Por qué no usaste el consumo de combustible (`fuel_comb_l100km`) para explicar el CO₂?**
Porque el CO₂ se calcula a partir del combustible que se quema, así que su relación es casi perfecta y no explica nada nuevo: sería como explicar el CO₂ con el mismo CO₂. Mi pregunta es sobre características del vehículo, como el motor, la clase o la transmisión.

**5. ¿Por qué conservaste las 465 filas duplicadas?**
Aparecieron al reducir los datos a 12 columnas comunes: eran vehículos que se diferenciaban en columnas que se quitaron, como la tracción o el consumo en ciudad. Hice una prueba de sensibilidad: con duplicados el CO₂ medio es 253,0 g/km y sin ellos 252,9 g/km. Como el resultado casi no cambia, los conservé y lo documenté.

## Consejos

- Practica con cronómetro: el bloque de resultados es el que más se alarga.
- Ten abiertos el notebook y `prompts.md` por si el instructor pide ver una celda o un prompt.
- Si te preguntan por una línea de código que no recuerdas, explica qué hace paso a paso leyéndola: eso cuenta más que memorizarla.
