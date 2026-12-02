# Diccionario de datos: `vehicles_consolidated.csv`

Respuesta de Claude (Opus 5.5) al Prompt 1 del apartado 2 de `prompts.md`. Pendiente de verificar en `notebooks/analytical_report.ipynb`.

| Variable | Descripción | Tipo en Pandas | Tipo de variable estadística | Unidad |
|---|---|---|---|---|
| `source` | País de origen del registro: `Canada` (Kaggle, Gobierno de Canadá) o `USA` (EPA, fueleconomy.gov) | str | Cualitativa nominal (dicotómica) | — |
| `year` | Año de modelo del vehículo. Solo existe en los datos de EE. UU. | float64 | Cuantitativa discreta (escala de intervalo) | Año |
| `make` | Marca del fabricante (51 marcas) | str | Cualitativa nominal | — |
| `model` | Nombre del modelo del vehículo | str | Cualitativa nominal | — |
| `vehicle_group` | Clase de vehículo armonizada en 8 grupos: Car, SUV, Pickup, Two-seater, Station wagon, Special purpose, Van, Minivan | str | Cualitativa nominal | — |
| `engine_size_l` | Cilindrada del motor | float64 | Cuantitativa continua (de razón) | Litros (L) |
| `cylinders` | Número de cilindros del motor | int64 | Cuantitativa discreta | Cilindros |
| `transmission_type` | Tipo de transmisión: Automatic, Manual o CVT | str | Cualitativa nominal | — |
| `gears` | Número de marchas de la caja. Nulo en algunas CVT | float64 | Cuantitativa discreta | Marchas |
| `fuel_type` | Tipo de combustible: Regular gasoline, Premium gasoline, Diesel, Ethanol (E85), Midgrade gasoline, Natural gas | str | Cualitativa nominal | — |
| `fuel_comb_l100km` | Consumo combinado de combustible (ciudad y carretera) | float64 | Cuantitativa continua (de razón) | L/100 km |
| `co2_g_km` | Emisiones de CO₂ por el escape | float64 | Cuantitativa continua (de razón) | g/km |

## Problemas de calidad por verificar

- **`gears`, 561 nulos:** según la IA, todos son de transmisión CVT (no aplica). Propuesta: conservar, no imputar.
- **465 filas duplicadas exactas:** probablemente aparecieron al reducir a 12 columnas (configuraciones reales distintas). Propuesta: conservar y hacer una prueba de sensibilidad.
