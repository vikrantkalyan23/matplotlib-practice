# Matplotlib Practice

A practical introduction to Matplotlib: its history, plotting concepts, applications, module ecosystem, and role in machine learning.

## Contents

- [Introduction and history](#introduction-and-history)
- [Installation and core concepts](#installation-and-core-concepts)
- [Use cases](#use-cases)
- [Practical applications](#practical-applications)
- [Matplotlib modules](#matplotlib-modules)
- [Machine learning and AI applications](#machine-learning-and-ai-applications)
- [Comparison with other libraries](#comparison-with-other-libraries)
- [Pros and cons](#pros-and-cons)
- [Practice roadmap](#practice-roadmap)

## Introduction and history

Matplotlib is an open-source Python library for visualizing data. It turns arrays and other numerical data into charts such as line plots, scatter plots, histograms, heatmaps, and contour plots. It supports static figures, animations, and interactive windows or notebook views. See the [official overview](https://matplotlib.org/stable/index.html).

John D. Hunter began Matplotlib around **2003** while working with EEG data. Its early plotting interface drew inspiration from MATLAB, helping users create familiar plots in Python. Matplotlib is independent of MATLAB and also offers an explicit object-oriented interface. These origins are described in the [project history](https://matplotlib.org/stable/project/history.html) and [copyright history](https://matplotlib.org/stable/project/license.html).

Today, Matplotlib is part of the scientific Python ecosystem alongside NumPy, pandas, and SciPy. It is useful when you need precise control over a figure's labels, layout, scales, annotations, and exported appearance.

## Installation and core concepts

Install the dependencies used by the examples:

```bash
python -m pip install matplotlib numpy
```

The machine learning example also needs scikit-learn:

```bash
python -m pip install scikit-learn
```

### How a figure is organized

| Concept | Meaning |
| --- | --- |
| `Figure` | The whole canvas, containing one or more plots. |
| `Axes` | A plotting area with its own coordinates, data, title, and labels. Despite its name, one `Axes` usually means one plot. |
| `Axis` | An individual coordinate axis, including ticks and tick labels. |
| `Artist` | A drawable element, such as a line, text label, patch, or image. |
| Backend | The component that renders a figure to a screen or file. |

### Two plotting interfaces

The **pyplot interface** manages the current figure and plotting area implicitly:

```python
import matplotlib.pyplot as plt

plt.plot([1, 2, 3], [2, 4, 3])
plt.title("First plot")
plt.show()
```

The **explicit Axes interface** keeps references to the objects you modify. It is particularly useful for reusable code and figures with multiple plots:

```python
import matplotlib.pyplot as plt

fig, ax = plt.subplots(figsize=(6, 4), layout="constrained")
ax.plot([1, 2, 3], [2, 4, 3], marker="o", label="Measurements")
ax.set(title="First plot", xlabel="Time", ylabel="Value")
ax.legend()
ax.grid(alpha=0.3)
fig.savefig("first_plot.png", dpi=150)
plt.show()
plt.close(fig)
```

Save before `show()` because displaying a figure can close it in some environments. In a desktop session, `show()` opens a window; notebooks may display figures inline. On a server without a display, use a noninteractive backend such as `Agg` and save files. See the [interface guide](https://matplotlib.org/stable/users/explain/figure/api_interfaces.html) and [backend guide](https://matplotlib.org/stable/users/explain/figure/backends.html).

## Use cases

| Task | Suitable plot | What it helps reveal |
| --- | --- | --- |
| Track sales, temperature, or sensor readings | Line plot | Trends, cycles, sudden changes |
| Compare categories | Bar chart | Differences between groups |
| Explore numerical distributions | Histogram, box plot, violin plot | Spread, skew, unusual values |
| Investigate relationships | Scatter plot | Associations, clusters, nonlinear patterns |
| Compare matrices | Heatmap with `imshow()` | Correlations, similarities, classification errors |
| Show uncertainty | Error bars, shaded bands | Variability or intervals computed elsewhere |
| Inspect scientific fields | Contour, image, quiver plots | Levels, spatial patterns, vector directions |
| Present results | Annotated subplots | Several views in one report figure |
| Explain change over time | Animation | Evolving simulations or measurements |

A chart can suggest a relationship; it does not establish causation. Choose scales, units, and labels that make the underlying data understandable.

## Practical applications

### 1. Business reporting: sales and monthly change

This example creates two related views and exports a figure suitable for a report.

```python
import matplotlib.pyplot as plt
import numpy as np

months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun"]
sales = np.array([120, 135, 128, 160, 175, 190])  # Thousands of currency units
change = np.diff(sales) / sales[:-1] * 100

fig, axes = plt.subplots(1, 2, figsize=(10, 4), layout="constrained")
axes[0].plot(months, sales, marker="o", color="tab:blue")
axes[0].set(title="Monthly sales", xlabel="Month", ylabel="Sales (thousands)")
axes[0].grid(alpha=0.3)

axes[1].bar(months[1:], change, color="tab:orange")
axes[1].axhline(0, color="black", linewidth=0.8)
axes[1].set(title="Month-over-month change", xlabel="Month", ylabel="Change (%)")

fig.savefig("sales_report.png", dpi=200)
plt.show()
plt.close(fig)
```

### 2. Engineering: inspect sensor readings

A line plot shows the signal over time; a histogram shows how readings are distributed. The generated data here are synthetic.

```python
import matplotlib.pyplot as plt
import numpy as np

rng = np.random.default_rng(42)
time = np.linspace(0, 10, 500)
signal = np.sin(time) + rng.normal(0, 0.15, time.size)

fig, axes = plt.subplots(2, 1, figsize=(7, 6), layout="constrained")
axes[0].plot(time, signal, linewidth=1)
axes[0].set(title="Sensor signal", xlabel="Time (s)", ylabel="Amplitude (a.u.)")
axes[1].hist(signal, bins=30, edgecolor="white")
axes[1].set(title="Reading distribution", xlabel="Amplitude (a.u.)", ylabel="Count")
fig.savefig("sensor_analysis.png", dpi=150)
plt.show()
plt.close(fig)
```

Other practical applications include experimental measurements, financial reporting, geospatial figures with additional mapping libraries, and quality-control reports.

## Matplotlib modules

Matplotlib is a package with many modules and nested submodules. **There is no version-independent list of every module.** The directory below covers the entries in the official API overview, including toolkits and private entries, and groups backend implementations separately. For the complete documented inventory for your version, use the [API reference](https://matplotlib.org/stable/api/index.html) and [Python module index](https://matplotlib.org/stable/py-modindex.html). The `/stable/` links change as documentation releases change.

Except where a full name is shown, module names below have the `matplotlib.` prefix. Each name is a separate module; the grouping is for navigation.

### Plotting and figure composition

| Modules | Purpose |
| --- | --- |
| `matplotlib`, `pyplot` | Configuration; plotting interface |
| `figure`, `axes`, `axis` | Canvas; plots; coordinates |
| `artist`, `lines`, `markers` | Drawable objects; lines; symbols |
| `patches`, `path`, `bezier` | Shapes; paths; curves |
| `collections`, `container` | Grouped artists |
| `image`, `contour`, `quiver`, `streamplot` | Images; fields |
| `text`, `table`, `offsetbox` | Labels; tables; annotations |
| `legend`, `legend_handler` | Legends |
| `gridspec`, `layout_engine`, `inset` | Layouts |
| `spines`, `patheffects`, `hatch` | Borders; effects; patterns |

### Colors, coordinates, and appearance

| Modules | Purpose |
| --- | --- |
| `colors`, `cm`, `colorizer`, `colorbar` | Color mapping |
| `ticker`, `scale`, `dates`, `category`, `units` | Ticks; scales; conversions |
| `transforms`, `projections`, `tri` | Coordinates; triangulation |
| `style`, `rcsetup` | Styling; configuration |
| `font_manager`, `ft2font`, `mathtext`, `texmanager`, `dviread` | Fonts; mathematical typesetting |

### Interaction, rendering, and support

| Modules | Purpose |
| --- | --- |
| `animation`, `widgets` | Animation; controls |
| `backend_bases`, `backend_managers`, `backend_tools`, `backends` | Rendering; interaction infrastructure |
| `sankey` | Flow diagrams |
| `mlab` | Numerical helpers |
| `cbook`, `typing`, `testing` | Utilities; types; testing |
| `sphinxext.mathmpl`, `sphinxext.plot_directive`, `sphinxext.figmpl_directive`, `sphinxext.roles` | Documentation extensions |

`mlab` is not a machine learning framework. Use NumPy, SciPy, or an ML framework for numerical analysis and model computation.

### Backend submodules

Under `matplotlib.backends`, documented implementations include:

- Files/renderers: `backend_agg`, `backend_cairo`, `backend_pdf`, `backend_pgf`, `backend_ps`, `backend_svg`, `backend_mixed`, `backend_template`.
- GTK: `backend_gtk3`, `backend_gtk3agg`, `backend_gtk3cairo`, `backend_gtk4`, `backend_gtk4agg`, `backend_gtk4cairo`.
- Qt: `backend_qt`, `backend_qtagg`, `backend_qtcairo`, `backend_qt5agg`, `backend_qt5cairo`, `qt_compat`.
- Tk/wx: `backend_tkagg`, `backend_tkcairo`, `backend_wx`, `backend_wxagg`, `backend_wxcairo`.
- Browser/notebook: `backend_nbagg`, `backend_webagg`, `backend_webagg_core`.
- Selection: `registry`.

Availability depends on the installed version and optional GUI dependencies. Most users select a backend rather than import its implementation directly.

### Toolkits, legacy interface, and private modules

- `mpl_toolkits.mplot3d`: 3D plotting.
- `mpl_toolkits.axes_grid1`: advanced axes layouts.
- `mpl_toolkits.axisartist`: specialized axes.
- `pylab`: legacy combined namespace; prefer explicit NumPy and pyplot imports.
- Private entries: `matplotlib._afm`, `matplotlib._api` (including `_api.deprecation`), `matplotlib._docstring`, `matplotlib._enums`, `matplotlib._type1font`, `matplotlib._tight_bbox`, `matplotlib._tight_layout`.

Underscore-prefixed modules are internal implementation details and may change. Start learning with `pyplot`, `axes`, `figure`, `colors`, and `ticker`; consult specialized modules as needed.

## Machine learning and AI applications

Matplotlib **visualizes inputs, model outputs, and diagnostics**. Libraries such as scikit-learn, PyTorch, and TensorFlow perform model training and inference.

| Stage or field | Visualization | Practical question |
| --- | --- | --- |
| Exploratory data analysis | Histograms, scatter plots, correlation heatmaps | Are features skewed, related, or unusual? |
| Classification | Confusion matrices, ROC and precision-recall curves | Which classes or thresholds cause errors? |
| Regression | Predicted-versus-observed plots, residual plots | Is there bias or structure in the errors? |
| Deep learning | Training and validation loss/metric curves | Is optimization progressing? Is validation performance worsening? |
| Clustering | Colored scatter plots | How do cluster assignments relate to features? |
| Dimensionality reduction | Plots of PCA, t-SNE, or UMAP coordinates | What patterns appear in a reduced representation? |
| Computer vision | Image grids, masks, bounding-box overlays | Are samples, augmentations, and predictions sensible? |
| NLP | Token-frequency charts, score distributions, embedding projections | What patterns occur in text data or outputs? |
| Explainability | Feature-importance charts, attribution heatmaps | Which features are associated with a prediction? |
| Reinforcement learning | Episode return curves with variability bands | How stable is learning across runs? |
| Model operations | Error, latency, drift, and subgroup metric trends | How does deployed behavior change over time? |

Compute metrics, embeddings, explanations, and drift statistics with appropriate tools first, then plot them. A two-dimensional projection can distort distances; feature importance or an attribution map does not prove causality. Production alerting and monitoring need infrastructure beyond a plotting library.

### 3. Classification: train a model and inspect its errors

This example uses scikit-learn's built-in breast-cancer dataset, reserves a test set, and fits preprocessing only on the training data through a pipeline. It is an educational example, not a clinical tool.

```python
import matplotlib.pyplot as plt
from sklearn.datasets import load_breast_cancer
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import ConfusionMatrixDisplay, classification_report
from sklearn.model_selection import train_test_split
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = load_breast_cancer(return_X_y=True)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)
model = make_pipeline(StandardScaler(), LogisticRegression(max_iter=1000))
model.fit(X_train, y_train)

names = ["malignant", "benign"]  # Dataset labels: 0, 1
print(classification_report(y_test, model.predict(X_test), target_names=names))
fig, ax = plt.subplots(figsize=(5, 4), layout="constrained")
ConfusionMatrixDisplay.from_estimator(
    model, X_test, y_test, display_labels=names, cmap="Blues", ax=ax
)
ax.set_title("Test-set confusion matrix")
fig.savefig("confusion_matrix.png", dpi=150)
plt.show()
plt.close(fig)
```

Rows represent true classes and columns predicted classes. Diagonal entries count correct predictions; off-diagonal entries show misclassifications. A confusion matrix gives information that overall accuracy can hide. See the [scikit-learn display reference](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.ConfusionMatrixDisplay.html).

For deep learning, plot loss values recorded by your training framework against epoch or step. Increasing training performance alongside worsening validation performance can suggest overfitting, but also inspect data quality, evaluation procedures, and other metrics.

## Comparison with other libraries

These are practical selection guidelines; performance depends on the data, rendering backend, and chart design.

| Library | Main approach | Good fit | Tradeoff to consider |
| --- | --- | --- | --- |
| Matplotlib | Explicit control over figure elements | Scientific figures, custom layouts, static reports | Detailed styling often requires more code |
| Seaborn | High-level statistical visualization built on Matplotlib | Fast statistical exploration and grouped comparisons | Specialized layouts may still require Matplotlib |
| Plotly | Interactive graphs with browser rendering | Hover, zoom, interactive reports, Dash applications | Its figure model and export workflow differ from Matplotlib |
| Bokeh | Browser visualization with Python and JavaScript tooling | Linked interactions, dashboards, streaming data views | Python-backed live applications need a server setup |
| Altair | Declarative charts using the Vega-Lite grammar | Expressing relationships through data encodings | Arbitrary drawing can be less direct than editing artists |

For statistical exploration, Seaborn can reduce plotting code while keeping access to Matplotlib customization. For browser interaction, consider Plotly or Bokeh. For precise scientific figure composition, Matplotlib is a useful starting point. Altair suits workflows organized around declarative encodings.

Sources: [Seaborn](https://seaborn.pydata.org/), [Plotly](https://plotly.com/python/), [Bokeh](https://docs.bokeh.org/en/latest/), and [Altair](https://altair-viz.github.io/).

## Pros and cons

### Advantages

- **Detailed control:** customize ticks, scales, labels, colors, annotations, and layouts.
- **Report-ready output:** export raster images such as PNG and vector formats such as SVG and PDF.
- **Scientific ecosystem integration:** work with NumPy arrays and tools that expose Matplotlib axes.
- **Broad chart support:** combine ordinary plots with images, contours, animations, and basic 3D views.
- **Reusable styling:** apply style sheets and configuration to keep figures consistent.
- **Scriptable workflows:** generate repeatable figures in notebooks, scripts, and automated reports.

### Limitations

- **Learning curve:** figures, axes, artists, transforms, and backends take time to understand.
- **Verbosity:** complex layouts and statistical charts can require substantial configuration.
- **Interaction setup:** rich browser interaction and dashboards often need additional tools.
- **Large-data rendering:** dense plots or many artists can become slow; aggregate, sample, or rasterize where appropriate.
- **3D constraints:** `mplot3d` supports basic 3D figures, but specialized rendering tools may better serve complex scenes.
- **Environment differences:** fonts, GUI dependencies, and backends can affect display and export.

## Practice roadmap

1. Create line, scatter, bar, and histogram plots with clear units and labels.
2. Use the explicit `fig, ax` interface and build a multi-panel figure.
3. Add legends, annotations, error bars, and logarithmic scales where appropriate.
4. Practice colormaps, colorbars, dates, and tick formatting.
5. Save a figure as PNG, SVG, and PDF and compare the results.
6. Plot regression residuals or a classifier's confusion matrix on held-out data.
7. Explore an animation, widget, or 3D plot after mastering static figures.

Use the [official tutorials](https://matplotlib.org/stable/tutorials/index.html) and [example gallery](https://matplotlib.org/stable/gallery/index.html) for further practice.
