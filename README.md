<p align="center"><img src="assets/banner-es.svg" alt="SynthData — Sales &amp; Marketing Intelligence" width="100%" /></p>
<p align="center"><a href="README.md">Español</a> · <a href="README.en.md">English</a></p>
<p align="center"><img src="assets/python.svg" alt="Python" height="28" /> <img src="assets/pandas.svg" alt="Pandas" height="28" /> <img src="assets/numpy.svg" alt="NumPy" height="28" /> <img src="assets/matplotlib.svg" alt="Matplotlib" height="28" /> <img src="assets/seaborn.svg" alt="Seaborn" height="28" /> <img src="assets/plotly.svg" alt="Plotly" height="28" /> <img src="assets/jupyter.svg" alt="Jupyter" height="28" /></p>

# SynthData | Sales & Marketing Intelligence

Proyecto integrador de **Data Analytics con Python** · Talento Tech · Comisión 26216 · Diciembre 2026.

Análisis de extremo a extremo de datos comerciales: desde la auditoría y limpieza hasta la interpretación estadística y la visualización interactiva. El objetivo es identificar productos y períodos de mayor rendimiento, explorar la asociación entre marketing y ventas y evaluar la calidad de los datos disponibles.

**[Notebook de análisis](proyecto_final_synthdata.ipynb) · [Dashboard HTML](outputs/dashboard.html) · [Presentación ejecutiva](docs/presentacion_final.pdf) · [Informe ejecutivo](docs/informe_ejecutivo.md)**

## Resultados clave

| Indicador | Resultado |
|---|---:|
| Ingresos de 2024 (unidades monetarias) | **1.467.093,52** |
| Operaciones válidas | **2.998** |
| Unidades vendidas | **19.495** |
| Ingreso medio por operación | 489,36 |
| Productos de alto rendimiento (P75) | 8 de 30 |
| Campañas registradas | 90 |
| Registros de clientes | 567 |
| Registros de ventas conservados | 98,78 % |

### Hallazgos de negocio

- **Electrodomésticos** lidera los ingresos por categoría: 505.299,63 u. m. (34,44 % del total).
- **Lámpara de mesa** es el producto líder: 82.276,38 u. m.
- **Mayo** registra el mayor ingreso mensual (143.727,25 u. m.) y **junio** el menor (108.480,17 u. m.). La variación entre ambos es −24,52 %; un año de datos no permite afirmar estacionalidad recurrente.
- La correlación de Pearson entre costo publicitario e ingresos anuales por producto es **0,242**: asociación positiva débil, no evidencia de causalidad.

## Dashboard interactivo

<p align="center"><img src="outputs/dashboard_preview.png" alt="Vista previa del dashboard de SynthData" width="100%" /></p>

El tablero Plotly combina cuatro visualizaciones: ingresos mensuales, ranking de productos, costo por canal y dispersión de precio y cantidad. Permite explorar 20 combinaciones de categoría y período (año completo y trimestres).

Para utilizarlo, descargá [dashboard.html](outputs/dashboard.html) y abrilo en el navegador. GitHub no ejecuta el HTML interactivo en su visor de archivos. No hay una demo pública desplegada por el momento.

## Metodología

| Etapa | Actividades |
|---|---|
| 1. Preparación | Carga, estructuras de Python, exploración inicial y auditoría. |
| 2. Limpieza e integración | Normalización de formatos, duplicados, incidencias, cálculo de ingresos, agregación y cruces. |
| 3. Análisis | Estadística descriptiva, EDA, correlaciones y consolidación. |
| 4. Visualización | Matplotlib, Seaborn, Plotly y comunicación de resultados. |

### Calidad de datos y validación

Se preservaron los tres CSV originales; se verificó su integridad mediante MD5. De las 3.035 filas iniciales de ventas, se excluyeron 35 duplicados exactos y 2 operaciones incompletas, sin imputar precios ni cantidades. Las 2.998 operaciones restantes se utilizaron para calcular ingresos.

Los cruces se realizan previa agregación por producto y, cuando corresponde, por mes. Se comprueba la cardinalidad de la unión y la conservación de los totales. El costo mensual se agrupa por fecha de inicio de campaña, no por gasto efectivo. La ejecución se validó localmente y en Google Colab.

[Auditoría de calidad](outputs/auditoria_calidad.csv) · [Estadística descriptiva](outputs/estadisticas.csv) · [Consolidado por producto](outputs/consolidado_producto.csv) · [Consolidado mensual](outputs/consolidado_mensual.csv)

## Visualizaciones

| Análisis exploratorio | Correlaciones |
|---|---|
| ![EDA](outputs/eda.png) | ![Correlaciones](outputs/correlaciones.png) |
| **Ventas con Matplotlib** | **Ventas con Seaborn** |
| ![Matplotlib](outputs/matplotlib_ventas.png) | ![Seaborn](outputs/seaborn_ventas.png) |

## Reproducibilidad

El notebook conserva código, resultados agregados y visualizaciones. Para ejecutarlo desde cero se necesitan los tres CSV originales del curso, obtenidos mediante acceso autorizado; **no se distribuyen en este repositorio**.

En Git Bash (Windows):

```bash
git clone https://github.com/Nat-magui/synthdata-sales-marketing-analytics.git
cd synthdata-sales-marketing-analytics
python -m venv .venv
source .venv/Scripts/activate
python -m pip install -r requirements.txt
mkdir -p data/raw
```

Colocá `ventas.csv`, `marketing.csv` y `clientes.csv` en `data/raw/`. Después ejecutá:

```bash
jupyter notebook proyecto_final_synthdata.ipynb
```

En Google Colab, subí el notebook y los tres archivos CSV a la sesión, o montá Drive y ajustá `BASE`. Ejecutá todas las celdas en orden. El procesamiento genera los archivos en `outputs/`.

## Estructura del repositorio

```text
.
├── assets/                         # Banners e insignias locales
├── docs/
│   ├── informe_ejecutivo.md
│   └── presentacion_final.pdf
├── outputs/                        # Gráficos y resultados seleccionados
│   ├── dashboard.html
│   ├── dashboard_preview.png
│   └── ...
├── proyecto_final_synthdata.ipynb
├── requirements.txt
├── .gitignore
├── README.md
└── README.en.md
```

## Límites y próximos pasos

- Los CSV son material de práctica. No se conoce la moneda ni la escala monetaria del costo publicitario; no se calcula ROI o ROAS real.
- No existe una clave de cliente en ventas: el perfil de clientes se analiza por separado. No se atribuyen ventas a campañas específicas.
- Ocho campañas finalizan en 2025, fuera de la cobertura de ventas de 2024.
- Se recomienda registrar moneda, costos operativos e identificadores de cliente y campaña; ampliar el período de análisis y mantener controles de calidad en origen.

**Privacidad:** los CSV originales y los archivos de registros individuales se excluyen de Git. El dashboard contiene pares de precio y cantidad a nivel de operación; las visualizaciones derivadas y los datos agregados también requieren revisión de permisos antes de hacer público el repositorio. La versión académica completa se conserva por separado.

## Autora

**Magalí Aldana Suárez** · [GitHub @Nat-magui](https://github.com/Nat-magui)

Trabajo Final Integrador de Talento Tech. Proyecto educativo orientado a análisis de datos, calidad de información y comunicación de resultados comerciales.
