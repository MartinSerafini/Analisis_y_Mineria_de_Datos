# Datos

Esta carpeta **no contiene datasets**. Acá se documenta qué archivos usa el proyecto, de dónde provienen y qué contiene cada uno, para que se pueda entender y reproducir el trabajo.

> **Acceso a los datos.** Las series de taquilla provienen de Box Office Mojo y The Numbers, cuyos términos de uso restringen su redistribución. Si necesitás los datasets procesados con fines académicos o de investigación, escribime por [LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/).

## Estructura

```
data/
├── raw/     # insumos descargados a mano y archivos intermedios de los scrapers
└── clean/   # datasets finales que genera el cuaderno 01 y consume el cuaderno 02
```

Las dos carpetas están excluidas del control de versiones (`.gitignore`).

---

## 1. Insumos (`data/raw/`)

### Archivos descargados a mano

| Archivo | Contenido | Fuente |
|---|---|---|
| `downloaded_API_SP.POP.TOTL_DS2_es_csv_v2_1282.csv` | Población total por país y año | [Banco Mundial, SP.POP.TOTL](https://datos.bancomundial.org/indicador/SP.POP.TOTL?locations=US) |
| `6-8.1.1 movie ticket prices.pdf` | Precio promedio histórico de la entrada, 1948-2017 | [Tesoro del Estado de Illinois](https://illinoistreasurergovprod.blob.core.usgovcloudapi.net/twocms/media/doc/6-8.1.1%20movie%20ticket%20prices.pdf) |
| `scrapping_PrecioEntradas1977_2025.csv` | Serie anual unificada del precio de la entrada (PDF 1977-2017 + The Numbers 2018-2025) | Elaboración propia |
| `AI_Generated_Releases_Cinemas_Digital_Streaming.csv` | Películas de cómics: fecha de estreno en cines y de disponibilidad doméstica | Elaboración propia |

### Archivos intermedios de los scrapers

Los scrapers más pesados se ejecutaron en local y por tramos de años. Sus salidas se consolidan en el cuaderno 01.

| Patrón | Contenido | Sección del cuaderno 01 |
|---|---|---|
| `df_rec_x_dia_comp_{desde}_{hasta}.csv` | Recaudación diaria por película, por tramo de años | 5 → 12 |
| `log_incidencias_{desde}_{hasta}.csv` | Películas sin datos y motivo (sin enlace, sin estreno doméstico, error de red, sin tabla) | 5 |
| `df_datos_peliculas_all_*.csv` | Fichas de películas sin procesar | 13 |
| `df_rec_diaria_detalle_*.csv` | Ranking diario completo, por año | 14 |

---

## 2. Datasets finales (`data/clean/`)

### Indicadores macroeconómicos

| Archivo | Columnas | Frecuencia y período | Fuente |
|---|---|---|---|
| `consumer_price_all.csv` | `observation_date`, `CPIAUCSL` | Mensual, desde 1947 | FRED: IPC general (CPI-U, All Items) |
| `cons_price_admission.csv` | `observation_date`, `CUUR0000SS62031` | Mensual, desde 12/1997 | FRED: IPC de admisiones a cine, teatro y conciertos |
| `cons_price_video_audio.csv` | `observation_date`, `CUSR0000SERA` | Mensual, desde 1994 | FRED: IPC de audio y video |
| `pers_income_pc.csv` | `observation_date`, `A792RC0Q052SBEA` | Trimestral, desde 1947 | FRED: ingreso personal per cápita (nominal) |
| `pers_income_pc_m.csv` | `observation_date`, `A792RC0Q052SBEA` | Mensual (interpolada) | Derivada de la anterior |
| `real_dispo_inc_pc.csv` | `observation_date`, `A229RX0` | Mensual, desde 1959 | FRED: ingreso disponible real per cápita |
| `pob_eeuu_m.csv` | `period`, `Population`, `year` | Mensual (interpolada), 1960-2025 | Banco Mundial |

### Mercado cinematográfico

| Archivo | Columnas principales | Granularidad | Registros aprox. |
|---|---|---|---|
| `precio_entradas.csv` | `Year`, `Price`, `period` | Mes, 1977-2025 | 580 |
| `ranking_cine.csv` | `Year`, `Rank`, `Release Group`, `Worldwide`, `Domestic`, `Foreign`, `BOM_link` | Película × año (top 200 mundial), 1977-2025 | 9.050 |
| `recaudacion_anual.csv` | `Year`, `Total Gross`, `Releases`, `Average`, `#1 Release` | Año | 50 |
| `recaudacion_mensual.csv` | `Year`, `Cumulative Gross`, `Releases`, `Average`, `#1 Release`, `#1_Gross`, `period`, `%_#1_Total` | Mes | 600 |
| `recaudacion_diaria.csv` | `Year`, `Day`, `Day#`, `Top_10_Gross`, `Releases`, `#1_Release`, `#1_Gross`, `Date_Normalized`, `Event_Primary`, `Event_Secondary` | Día (top 10 conjunto), 1989-2025 | 13.140 |
| `recaudacion_feriados.csv` | `Year`, `Holiday`, `Cumulative Gross`, `Releases`, `#1_Release`, `#1_Gross` | Feriado × año, 1989-2025 | 860 |
| `rec_day_rel.csv` | `release`, `year`, `date_norm`, `dow`, `rank`, `daily`, `theaters`, `avg`, `to date`, `day`, `holiday` | Película × día | 268.000 |
| `ranking_diario.csv` | `date`, `td`, `release`, `daily`, `%± yd`, `%± lw`, `theaters`, `distributor`, entre otras | Película × día (ranking completo), 2002-2025 | 374.000 |
| `datos_peliculas.csv` | `release`, `year`, `domestic_distributor`, `mpaa`, `running_time_min`, `release_date_start`, `release_date_end`, `release_date_start_wide`, `opening_bo`, `theaters`, `n_genres`, `genre_*`, `days_in_theaters`, `manual_fix` | Película | 4.800 |
| `lanzamientos_comp.csv` | `year`, `domestic_distributor`, `releases` | Distribuidora × año | — |
| `franquicias_releases.csv` | `Franchise`, `Release`, `Release_Date`, `Distributor`, `BOM_Link` | Película (53 franquicias) | 540 |
| `cbm_releases.csv` | `Release`, `Studio`, `Release_Cinema`, `Release_Digital_Streaming`, `BOM_Link` | Película de cómics | 92 |
| `cbm_recaudacion_diaria.csv` | `Release`, `Studio`, `Release_Cinema`, `Release_Digital_Streaming`, `DOW`, `Rank`, `Daily`, `Theaters`, `Day` | Película de cómics × día | 8.800 |

### Datasets construidos por fuera del cuaderno 01

| Archivo | Contenido | Fuente |
|---|---|---|
| `streaming_hogares_eeuu.csv` | `year`, `pct_hogares`: % de hogares con al menos una suscripción de streaming, 2007-2025 | Leichtman Research Group |
| `estrenos_estudios_eeuu_1995_2025.csv` | Estrenos *wide release* por año de los seis grandes estudios (`warner_bros`, `walt_disney`, `20th_century_fox`, `paramount`, `sony_pictures`, `universal`) y totales (`total_major_6`, `total_otros_estudios`, `total_general`), más la columna `estado_dato` con el estado de cada registro | The Numbers |
| `Releases_Cinemas_Digital.csv` | Versión depurada del dataset de ventanas de exclusividad de las películas de cómics (fechas en formato día/mes/año) | Elaboración propia |

---

## 3. Notas metodológicas

- **Montos en dólares nominales.** El ajuste por inflación se hace en el cuaderno 02 con el IPC general (CPIAUCSL) y lleva todo a dólares del último mes disponible.
- **Interpolaciones:**
  - Población e ingreso trimestral: interpolación lineal a frecuencia mensual. La población se fecha a mitad de año y el ingreso al cierre de cada trimestre.
  - Precio de la entrada: interpolación geométrica (log-lineal), con el dato anual fechado en diciembre.
  - IPC: el único faltante (octubre de 2025) se completa con el promedio de los meses adyacentes.
- **Extrapolación de la población** a julio-diciembre de 2025 (cuaderno 02): incremento del último año conocido, dividido por 12.
- **Datos 2025 provisorios** en todas las series. El precio de la entrada de 2025 proviene de una fuente distinta (EntTelligence, vía Deadline), lo que constituye un quiebre de serie.
- **Valores sin dato:** en la recaudación de Box Office Mojo, el guion (`-`) se registra como 0.
- **Fechas reconstruidas:** en `rec_day_rel.csv`, el año de cada fecha se reconstruye a partir del orden cronológico. Los saltos de más de 45 días se revisaron como posibles reestrenos.
- **Correcciones manuales** registradas en la columna `manual_fix` de `datos_peliculas.csv`.
