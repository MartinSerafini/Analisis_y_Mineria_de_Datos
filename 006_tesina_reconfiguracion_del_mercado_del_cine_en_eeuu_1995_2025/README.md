# **Reconfiguración del mercado del cine en Estados Unidos (1995-2025)**

**¿Está muerto el cine de superhéroes?** Un análisis de datos sobre cómo cambiaron en tres décadas el precio de la entrada, la asistencia, la concentración de la taquilla, la estrategia de los grandes estudios y el ciclo de vida de las películas en salas frente al avance del streaming.

**Autor:** Martín Nicolás Serafini
[LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/) · [GitHub](https://github.com/MartinSerafini)

---

## Sobre el proyecto

El trabajo nació como **tesina de grado** de la **Licenciatura en Administración** de la Facultad de Ciencias Económicas de la Universidad de Buenos Aires, en el marco del Proyecto Integrador Final.

Parte de una [versión anterior](https://github.com/MartinSerafini/Analisis_y_Mineria_de_Datos/tree/main/001_Reconfiguracion_del_Mercado_del_Cine_en_EEUU_1995_2024) del análisis, con datos hasta 2024, y retoma algunos de sus datasets como base. Sobre esa base, esta versión:

- **amplía el período** hasta 2025 y suma nuevas fuentes: recaudación diaria por película, el ranking diario completo, fichas de unas 4.800 películas y ventanas de exclusividad en salas;
- **enriquece el análisis** con nuevos ejes: comportamiento por tipo de día y feriado, competencia de los Mundiales y de los grandes estrenos de streaming, estrategia de estrenos de los grandes estudios y el ciclo de vida de las películas del MCU;
- **incorpora un marco teórico** que vincula la evidencia empírica con las asignaturas de la carrera (ver [Marco teórico](#marco-teórico-y-vínculo-con-la-carrera)).

## Pregunta y dimensiones de análisis

El trabajo analiza la transformación estructural del mercado cinematográfico de EE.UU. entre 1995 y 2025 desde tres dimensiones:

1. **Económica:** la entrada de cine se encareció más que el resto de los indicadores de referencia (inflación, ingreso disponible y precio de los sustitutos de entretenimiento en el hogar).
2. **Cambio de hábitos:** el consumo se desplazó hacia el hogar y hacia películas "evento". El público se volvió más selectivo y la competencia por su tiempo de ocio se amplió.
3. **Estrategia empresarial:** los grandes estudios reorientaron su modelo de negocio. Concentraron recursos en franquicias, lanzaron plataformas de streaming propias, empezaron a producir contenido original para ellas y acortaron las ventanas de exclusividad en salas.

## Principales hallazgos

- **La entrada se encareció más rápido que la inflación y el ingreso.** La asistencia por habitante cae desde el pico de 2002, mucho antes de la masificación del streaming.
- **La pandemia no fue un bache sino un quiebre:** la asistencia se estabilizó en un nivel estructuralmente más bajo que el previo a 2020.
- **La taquilla se concentra** en el top 10 y en las películas de franquicia: el público se volvió más selectivo y elige película por película.
- **Los estudios apostaron a las franquicias y a sus propias plataformas.** La estrategia de estrenos de los seis grandes cambió al ritmo de fusiones, adquisiciones y lanzamientos de servicios de streaming. Una parte de la producción que antes iba a salas pasó a destinarse a sus catálogos.
- **Las ventanas de exclusividad se acortaron, pero su impacto fue menor al esperado:** el grueso de la recaudación ya se obtiene en las primeras semanas, así que la "cola larga" pesa poco. El desafío para las distribuidoras es no canibalizar las semanas iniciales.
- **Ni la franquicia más exitosa quedó a salvo.** Después del lanzamiento de Disney+, el MCU no volvió a los niveles de taquilla de su pico (Fase 3).
- **Los nuevos estrenos deberían evaluarse contra el escenario pospandemia** y no contra los parámetros previos a 2020.

<p align="center">
  <img src="figures/grafico_01_precio_vs_asistencia.png" width="49%" alt="Precio de la entrada vs. asistencia, IPC e ingreso real">
  <img src="figures/grafico_03_entradas_por_habitante.png" width="49%" alt="Entradas por habitante y entradas vendidas">
</p>
<p align="center">
  <img src="figures/grafico_06_concentracion_top10.png" width="49%" alt="Concentración de la taquilla en el top 10">
  <img src="figures/grafico_19_mcu_taquilla_por_fase.png" width="49%" alt="MCU: taquilla anual y promedios por fase">
</p>

El desarrollo completo, con la discusión de cada resultado, está en el [informe](informe/Reconfiguracion_mercado_cine_EEUU_1995-2025.pdf).

## Marco teórico y vínculo con la carrera

El eje del análisis es el **comportamiento del consumidor**. Los marcos de estrategia funcionan como soporte contextual.

| Área de la carrera | Aporte al trabajo |
|---|---|
| Marketing y Marketing Digital | Comportamiento del consumidor, valor percibido, fidelización, boca a boca electrónico |
| Planeamiento Estratégico | Fuerzas competitivas (Porter), innovación disruptiva (Christensen), recursos y capacidades (Barney) |
| Teoría de la Demanda y Microeconomía | Precio, demanda y sustitutos; segmentos más y menos elásticos |
| Macroeconomía y Política Económica | Inflación, ingreso disponible real y contexto de crisis |
| Gestión de Tecnologías Digitales | Streaming y transformación digital de la distribución |
| Estadística, Métodos Predictivos y Ciencias de la Decisión | Series temporales, deflactación, interpolación, análisis de atípicos y tendencias |

## Datos y metodología

**Fuentes:** FRED (Federal Reserve Bank of St. Louis), Banco Mundial, Box Office Mojo, The Numbers, Leichtman Research Group y un dataset propio de ventanas de exclusividad.

**Técnicas de obtención:** descarga de series oficiales, web scraping con `requests` y `BeautifulSoup`, lectura de tablas HTML con `pandas.read_html` y extracción de texto desde PDF con `pdfplumber`.

**Decisiones metodológicas principales:**
- Montos ajustados por inflación con el IPC (CPIAUCSL), en dólares del último mes disponible.
- Series anuales y trimestrales llevadas a frecuencia mensual: interpolación lineal para población e ingreso, geométrica (log-lineal) para el precio de la entrada.
- Promedios "pre" y "post" pandemia que excluyen 2020-2021.
- Datos de 2025 provisorios; el cambio de fuente en el precio de 2025 se documenta como quiebre de serie.
- Correcciones manuales trazables y controles de calidad en cada cruce de tablas.

El detalle de cada paso está documentado en los cuadernos.

## Contenido del repositorio

```
006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025/
├── README.md
├── LICENSE
├── requirements.txt
├── informe/
│   └── Reconfiguracion_mercado_cine_EEUU_1995-2025.pdf
├── notebooks/
│   ├── 01_scraping_y_preparacion_datos.ipynb   # obtención, limpieza y armado de datasets
│   └── 02_visualizaciones.ipynb                # análisis, gráficos y tablas
├── figures/                                    # gráficos clave en PNG
└── data/
    ├── README.md                               # diccionario de datos
    ├── raw/                                    # (vacío: insumos no incluidos)
    └── clean/                                  # (vacío: datasets no incluidos)
```

## Cómo ejecutarlo

```bash
git clone https://github.com/MartinSerafini/006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025.git
cd 006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025
pip install -r requirements.txt
```

1. Colocar los insumos en `data/raw/` (ver [`data/README.md`](data/README.md)).
2. Ejecutar `notebooks/01_scraping_y_preparacion_datos.ipynb`: genera los datasets en `data/clean/`. Los scrapers que tardan horas están desactivados por defecto.
3. Ejecutar `notebooks/02_visualizaciones.ipynb`.

En Google Colab, los cuadernos montan Google Drive y buscan los datos en `Mi unidad/006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025/data/`. La carpeta se puede cambiar en la celda de rutas de cada cuaderno.

## Datos

Este repositorio incluye el código, el informe y los gráficos, pero **no los datasets**. Las series de taquilla provienen de Box Office Mojo y The Numbers, cuyos términos de uso restringen su redistribución. Las series macroeconómicas (FRED, Banco Mundial) son públicas y se descargan desde el cuaderno 01.

Si querés acceder a los datasets procesados con fines académicos o de investigación, **escribime por [LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/)**. La estructura y el contenido de cada archivo están documentados en [`data/README.md`](data/README.md).

## Proyecto relacionado: "¿Cómo le fue?"

Una app web construida con los datasets de este trabajo para consultar la taquilla de cada película: ficha, evolución de la recaudación y ranking por rango de fechas (valores históricos en dólares nominales, desde 2003).

👉 [Abrir la app](https://mns2373-como-le-fue-app-hzpyaa.streamlit.app/)

## Cómo citar

> Serafini, Martín Nicolás. 2026. "Reconfiguración del mercado del cine en Estados Unidos (1995-2025)." Trabajo Integrador Final, Licenciatura en Administración, Facultad de Ciencias Económicas, Universidad de Buenos Aires. https://github.com/MartinSerafini/006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025.

## Licencia

- **Código** (cuadernos): [MIT](LICENSE).
- **Informe y gráficos:** [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.es). Se pueden compartir y adaptar citando al autor y sin fines comerciales.
- **Datos:** no incluidos. Los datos de terceros pertenecen a sus respectivas fuentes.**
