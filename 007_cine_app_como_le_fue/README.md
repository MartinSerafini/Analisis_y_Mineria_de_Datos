# **¿Cómo le fue? · Taquilla del cine en Estados Unidos (2003-2025)**

**¿Cuánto recaudó una película, cómo evolucionó su taquilla día a día y quiénes la hicieron?** Una app web para explorar el desempeño comercial de más de 3.400 películas estrenadas en Estados Unidos y la trayectoria de las personas detrás de ellas.

**Autor:** Martín Nicolás Serafini
[LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/) · [GitHub](https://github.com/MartinSerafini)

👉 **[Abrir la app](https://mns2373-como-le-fue-app-hzpyaa.streamlit.app/)** · pensada para usarse desde el celular

---

## Sobre el proyecto

La app nació como complemento de la [tesina de grado sobre la reconfiguración del mercado del cine en EE. UU.](../006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025) (Licenciatura en Administración, Facultad de Ciencias Económicas, Universidad de Buenos Aires) y creció hasta convertirse en un producto independiente: una herramienta de consulta para cualquier persona interesada en la taquilla, no solo un soporte de la investigación.

Integra tres fuentes de datos (Box Office Mojo, IMDb y TMDB) en una interfaz simple, con navegación entre películas y personas, y genera resúmenes descargables listos para compartir o imprimir.

<p align="center">
  <img src="figures/pantallas_app.jpg" width="100%" alt="Pantallas de la app ¿Cómo le fue?">
</p>

## Qué permite hacer

- **Explorar por película.** Buscar entre más de 3.400 títulos y filtrar por distribuidora, año, género y calificación. Cada película muestra su afiche, la taquilla total, la de apertura, el presupuesto y la evolución de la recaudación diaria y acumulada.
- **Ver la información completa de una película:** sinopsis, tráiler, ficha, saga, origen, desempeño en EE. UU. y en el mundo, recepción de la crítica y del público, recorrido (cines, digital, DVD / Blu-ray, TV) con la ventana de exclusividad en salas, equipo técnico y elenco.
- **Explorar por persona.** Buscar actores, directores y equipo técnico, filtrar por rol y ver sus datos, biografía y filmografía, con enlaces cruzados entre películas y personas.
- **Explorar por fecha.** Elegir un período y ver el ranking de las películas que más recaudaron en esas fechas.
- **Descargar** el gráfico de cada película (PNG 16:9) y dos resúmenes en formato A4 (JPG): el *Resumen de la película* y el *Resumen de trayectoria* de cada persona.

Si falta un dato, la app lo indica con «Sin datos.» y sigue funcionando.

### Descargas

Desde la app se pueden descargar, para cada película y cada persona, resúmenes en formato A4 listos para imprimir o compartir, y la evolución de la taquilla de cada película como imagen 16:9.

<p align="center">
  <img src="figures/resumen_pelicula.jpg" width="49%" alt="Resumen de la película: Avengers: Endgame">
  <img src="figures/resumen_trayectoria.jpg" width="49%" alt="Resumen de trayectoria: Robert Downey Jr.">
</p>
<p align="center">
  <img src="figures/grafico_pelicula.png" width="98%" alt="Evolución de la taquilla de Avengers: Endgame">
</p>

## Datos y metodología

| Fuente | Qué aporta |
|---|---|
| **Box Office Mojo** (IMDbPro) | Recaudación diaria y total, rankings, distribuidoras, cines, fechas de estreno y equipo técnico. Es la fuente principal. |
| **IMDb** | Elenco y puntajes del público y de la crítica (Metascore). |
| **TMDB** (The Movie Database) | Sinopsis, afiches, fotos, biografías, presupuesto, sagas, idiomas, países, productoras, fechas de lanzamiento fuera de los cines y tráileres. |

**Técnicas de obtención:** web scraping con `requests` y `BeautifulSoup` (pausas aleatorias, reintentos, registro de errores y puntos de control para retomar la descarga) y consultas a la API de TMDB.

**Preparación de los datos:**
- Vinculación de cada película y cada persona entre las tres fuentes (por título, año, fechas y créditos). Ante diferencias, se conserva el dato de Box Office Mojo.
- Controles de continuidad de los días en cartel y de la recaudación acumulada, reconstrucción de fechas faltantes y eliminación de duplicados.
- Normalización de géneros, calificaciones, idiomas, países y lugares de nacimiento (traducidos al español).
- Series temporales en formato Parquet.

**Resultado:** 3.424 películas, unos 239.000 registros de recaudación diaria por película, 8.395 días de recaudación del mercado y cerca de 46.000 personas.

**Criterios de lectura:** las cifras están en dólares nominales, sin ajuste por inflación. El presupuesto es el informado en TMDB (cifra mundial). Los reestrenos no se cuentan en las filmografías.

## Tecnologías

| Categoría | Herramientas |
|---|---|
| Lenguaje | Python |
| Datos | pandas, NumPy, PyArrow (Parquet) |
| Visualización | Plotly (gráficos interactivos), matplotlib y Pillow (imágenes y resúmenes descargables) |
| Aplicación web | Streamlit, desplegada en Streamlit Community Cloud |
| Adquisición | requests, BeautifulSoup, API de TMDB |
| Diseño | Figma (pantallas), tipografías Inter y Oleo Script |

## Contenido de la carpeta

```
007_cine_app_como_le_fue/
├── README.md
├── LICENSE
├── requirements.txt
├── app.py                    # aplicación: navegación, pantallas, búsquedas, filtros y gráficos
├── informes.py               # resúmenes A4 descargables (película y trayectoria)
├── grafico_descarga.py       # imagen PNG 16:9 de la evolución de cada película
├── preparar_datos.py         # integración de los datos de Box Office Mojo
├── preparar_datos_tmdb.py    # integración de los datos de TMDB e IMDb
├── .streamlit/
│   └── config.toml           # tema visual
├── assets/                   # imagen de inicio y tipografías (con sus licencias)
└── figures/                  # capturas de la app y ejemplos de descargas
```

## Datos

Esta carpeta incluye el código de la app, pero **no los datasets**. Los datos de taquilla provienen de Box Office Mojo e IMDb, cuyos términos de uso restringen su redistribución. La [app publicada](https://mns2373-como-le-fue-app-hzpyaa.streamlit.app/) se ejecuta desde un repositorio privado que sí contiene los datos procesados.

Si querés acceder a los datos procesados con fines académicos o de investigación, **escribime por [LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/)**.

## Cómo ejecutarla localmente

```bash
pip install -r requirements.txt
streamlit run app.py
```

La app necesita los archivos Parquet en la carpeta `data/` (no incluidos, ver [Datos](#datos)). Se generan con `preparar_datos.py` y `preparar_datos_tmdb.py` a partir de los datos de origen.

## Proyecto relacionado

📊 [**Reconfiguración del mercado del cine en Estados Unidos (1995-2025)**](../006_tesina_reconfiguracion_del_mercado_del_cine_en_eeuu_1995_2025): la tesina que dio origen a la app. Analiza el precio de la entrada, la asistencia, la concentración de la taquilla, la estrategia de los grandes estudios y el ciclo de vida de las películas en salas frente al avance del streaming.

## Créditos y atribuciones

This product uses the TMDB API but is not endorsed or certified by TMDB.

Information courtesy of IMDb (https://www.imdb.com). Used with permission.

Datos de taquilla: Box Office Mojo by IMDbPro (https://www.boxofficemojo.com).

## Licencia

© 2026 Martín Nicolás Serafini. Todos los derechos reservados.

Se puede consultar el código y usar libremente la app publicada. No se permite copiar, redistribuir, desplegar ni presentar este trabajo, total o parcialmente, como propio sin autorización escrita del autor (ver [LICENSE](LICENSE)). Para cualquier otro uso, escribime por [LinkedIn](https://www.linkedin.com/in/martin-nicolas-serafini-05224923b/).

Los datos pertenecen a sus fuentes originales (Box Office Mojo, IMDb y TMDB). Las tipografías Inter y Oleo Script se distribuyen bajo la SIL Open Font License 1.1.

## Cómo citar

> Serafini, Martín Nicolás. 2026. "¿Cómo le fue? · Taquilla del cine en Estados Unidos (2003-2025)." Aplicación web. https://github.com/MartinSerafini/Analisis_y_Mineria_de_Datos/tree/main/007_cine_app_como_le_fue.
