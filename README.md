# 🌍 Visualización Interactiva del Mundo — Gapminder con Plotly

> ⚠️ **Nota:** Este proyecto fue desarrollado como un **ejercicio de aprendizaje** para practicar visualización de datos interactiva con Plotly. El dataset Gapminder es ampliamente conocido en la comunidad de datos, por lo que el valor aquí está en la exploración de las herramientas y no en la originalidad de los datos.

---

## 📌 Descripción

Exploración visual de **55 años de historia global** (1952–2007) usando datos de la [Fundación Gapminder](https://www.gapminder.org/). El proyecto cubre expectativa de vida, PIB per cápita y población de 142 países a través de 6 gráficos interactivos y animados.

El objetivo principal fue practicar:
- Gráficos animados con `plotly.express`
- Mapas coropléticos
- Subplots con `plotly.graph_objects`
- Exportación de gráficos como archivos HTML interactivos

---

## 📊 Visualizaciones

| # | Gráfico | Descripción |
|---|---------|-------------|
| 1 | 🫧 Burbuja animada | PIB per cápita vs Expectativa de vida, animado por año |
| 2 | 🗺️ Mapa mundial | Expectativa de vida por país en 2007 |
| 3 | 📈 Líneas históricas | Evolución de salud y riqueza por continente |
| 4 | 🏆 Barras horizontales | Top 15 países por PIB per cápita en 2007 |
| 5 | 📦 Box plot animado | Distribución de expectativa de vida por continente |
| 6 | 🌐 Sunburst | Composición de la población mundial por país y continente |

---

## 🖥️ Ver los gráficos sin ejecutar el notebook

Los gráficos están exportados como archivos **HTML interactivos** en la carpeta `graficos_interactivos/`. Solo descarga el archivo y ábrelo en tu navegador:

```
📁 graficos_interactivos/
 ┣ 01_burbuja_animada.html       ← Presiona Play y ve el mundo cambiar
 ┣ 02_mapa_mundial.html
 ┣ 03_evolucion_historica.html
 ┣ 04_top15_pib.html
 ┣ 05_boxplot_animado.html
 ┗ 06_sunburst_poblacion.html
```

> No requieren instalación — funcionan directamente en cualquier navegador moderno.

---

## 🗂️ Dataset

El dataset está integrado directamente en `plotly.express.data` — **no requiere descarga externa**.

```python
import plotly.express as px
df = px.data.gapminder()
```

| Variable | Descripción |
|----------|-------------|
| `country` | País |
| `continent` | Continente |
| `year` | Año (1952–2007, cada 5 años) |
| `lifeExp` | Expectativa de vida al nacer (años) |
| `pop` | Población total |
| `gdpPercap` | PIB per cápita (USD ajustado por inflación) |

---

## 🛠️ Tecnologías

- **Python 3**
- **Plotly Express** — gráficos de alto nivel e interactivos
- **Plotly Graph Objects** — gráficos personalizados y subplots
- **pandas** — manipulación de datos
- **Jupyter Notebook** — entorno de desarrollo

---

## ▶️ Ejecutar el proyecto

```bash
# Instalar dependencias
pip install plotly pandas jupyter

# Abrir el notebook
jupyter notebook Gapminder_Plotly.ipynb
```

Al ejecutar todas las celdas, los gráficos HTML se guardarán automáticamente en la carpeta `graficos_interactivos/`.

---

## 📁 Archivos del Repositorio

```
📦 gapminder-visualizacion-interactiva
 ┣ 📓 Gapminder_Plotly.ipynb           # Notebook con el análisis completo
 ┣ 📁 graficos_interactivos/           # Gráficos exportados en HTML
 ┗ 📄 README.md                        # Este archivo
```

---

## 👩‍💻 Autora

**Deisy Viviana Hurtado Vega**
deisyviviana80@gmail.com

---

*Este repositorio forma parte de mi portafolio de proyectos de análisis de datos.*
