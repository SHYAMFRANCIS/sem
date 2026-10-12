---
title: "UNIT II — Visualizing Using Matplotlib"
unit: 2
subject: "Data Exploration and Visualization (DEV)"
source: "DEV Unit II VISUALIZING USING MATPLOTLIB.pdf (41 pages)"
tags: [DEV, data-exploration, matplotlib, unit-2, visualization]
---

# UNIT II — Visualizing Using Matplotlib

## 1. Introduction & Scope of Unit II

Unit II is about **producing the visual output** that turns numbers into understanding. The
syllabus line at the top of the handout (Unit II, p.1) fixes the scope exactly:

> Importing Matplotlib – Simple line plots – Simple scatter plots – visualizing errors – density
> and contour plots – Histograms – legends – colors – subplots – text and annotation –
> customization – three dimensional plotting - Geographic Data with Basemap - Visualization
> with Seaborn.

> [!note] Source typo preserved verbatim
> The large heading on p.1 of the PDF reads **"VISUALIZATION WITH MARPLOTLIB"** (note
> *MARPLOTLIB*). This is a typo in the original document. The correct spelling throughout this
> note is **Matplotlib**.

### Why Matplotlib still matters (Unit II, p.1)

The notes are refreshingly honest about the library's reputation:

- One of Matplotlib's most important features is its ability to **play well with many operating
  systems and graphics backends**.
- It supports **dozens of backends and output types** — "you can count on it to work regardless
  of which operating system you are using or which output format you wish."
- This cross-platform, everything-to-everyone approach led to a large user base → an active
  developer base → ubiquity in scientific Python.
- The counter-argument: "Newer tools like ggplot and ggvis in the R language, along with web
  visualization toolkits based on D3js and HTML5 canvas, often make Matplotlib feel **clunky and
  old-fashioned**."
- The author's verdict: "we cannot ignore Matplotlib's strength as a **well-tested, cross-platform
  graphics engine**."
- Recent versions make it "relatively easy to set new global plotting styles", but "it is still
  often useful to **dive into Matplotlib's syntax** to adjust the final plot output."

### Where this unit fits

| Role | Unit |
|---|---|
| Get, clean and profile the data | [[Unit-I-Exploratory-Data-Analysis]] |
| **Turn the profiled data into pictures** | **Unit II (this note)** |
| Distribution-level statistics | [[Unit-III-Univariate-Analysis]] |
| Relationships between two variables | [[Unit-IV-Bivariate-Analysis]] |

Formulas behind the quantities plotted here are collected in the *Formulas* sections of [[Unit-III-Univariate-Analysis]] and [[Unit-V-Multivariate-and-Time-Series-Analysis]].

---

## 2. Importing Matplotlib

### Aim
Get Matplotlib into a Python session in the standard way and pick a global visual style.

### Concept
"Just as we use the `np` shorthand for NumPy and the `pd` shorthand for Pandas, we will use some
standard shorthands for Matplotlib imports" (Unit II, p.1). There are **two** shorthands, and they
are not interchangeable in what they give you.

### Syntax

```python
import matplotlib as mpl          # the top-level package
import matplotlib.pyplot as plt   # the plotting interface - this is the one you use
```

### Program

```python
import matplotlib as mpl
import matplotlib.pyplot as plt
plt.style.use('classic')
plt.style.use('default')
print("imports fine")
```

### Output (actually executed)

```
imports fine
```

### Explanation

| Shorthand | What you get | Use it for |
|---|---|---|
| `matplotlib as mpl` | the whole package: sub-modules, `rcParams`, backend management | `mpl.rcParams`, `mpl.get_cmap`, `mpl.matplotlib_fname()` |
| `matplotlib.pyplot as plt` | the stateful, MATLAB-flavoured plotting namespace | virtually every plotting call you will write |

`pyplot` is itself a sub-module of `matplotlib`, so `import matplotlib as mpl` alone is **not**
enough to get `plt`.

### Styles — `plt.style.use`

The `plt.style` directive chooses aesthetic styles for figures (Unit II, p.2):

```python
plt.style.use('classic')   # classic Matplotlib style used in the notes
```

> [!note] Correction — the `'seaborn-*'` style names have been renamed
> The notes call `plt.style.use('seaborn-whitegrid')` (p.9, p.13, p.18) and
> `plt.style.use('seaborn-white')` (p.22). **Both now raise `OSError` on current Matplotlib** —
> verified on Matplotlib 3.11.2:
>
> ```
> FAIL seaborn-whitegrid -> OSError 'seaborn-whitegrid' is not a valid package style, path of
>       style file, URL of style file, or library style name
> FAIL seaborn-white -> OSError ...same...
> ```
>
> The styles still exist under versioned names. Use `plt.style.use('seaborn-v0_8-whitegrid')` and
> `plt.style.use('seaborn-v0_8-white')` — both verified working. The reason is the Matplotlib 2.0
> style change: the *old* seaborn styles were frozen as `seaborn-v0_8*` so that scripts pinning
> them keep producing the old look.
>
> Throughout this note the runnable programs use `plt.style.use('default')`, which was verified to
> load on Matplotlib 3.11.2. `classic` is also still valid.

The notes also state (Unit II, p.2) that these stylesheets are "supported as of Matplotlib version
1.5; if you are using an earlier version of Matplotlib, only the default style is available."

### Important parameters / variants

`plt.style.available` lists every style name. Verified subset on Matplotlib 3.11.2:

```
['classic', 'seaborn-v0_8', 'seaborn-v0_8-bright', 'seaborn-v0_8-colorblind',
 'seaborn-v0_8-dark', 'seaborn-v0_8-dark-palette', 'seaborn-v0_8-darkgrid',
 'seaborn-v0_8-deep', 'seaborn-v0_8-muted', 'seaborn-v0_8-notebook',
 'seaborn-v0_8-paper', 'seaborn-v0_8-pastel', 'seaborn-v0_8-poster',
 'seaborn-v0_8-talk', 'seaborn-v0_8-ticks', 'seaborn-v0_8-white',
 'seaborn-v0_8-whitegrid']
```

### Applications
Setting the style **once at the top of a session** is what makes every later figure consistent —
the notes treat it as the first thing to do before drawing anything.

---

## 3. Three Execution Contexts + Saving Figures to File

### Aim
Decide how to make a figure *appear* (interactive window vs embedded image vs file), depending on
where the code is running.

### Concept
"The best use of Matplotlib differs depending on how you are using it; roughly, the three
applicable contexts are using Matplotlib in **a script**, in an **IPython terminal**, or in an
**IPython notebook**" (Unit II, p.2).

```mermaid
graph TD
    S["Where is the code running?"] --> Q{"Choose your context"}
    Q -->|"Plain script myplot.py"| A["Call plt.show once at the very end"]
    Q -->|"IPython terminal"| B["Run the percent matplotlib magic once after starting ipython"]
    Q -->|"IPython notebook"| C["Run percent matplotlib inline once per kernel"]
    B --> D["Every plt call updates the live window, use plt.draw to force a redraw"]
    C --> E["Each cell embeds a PNG image of the resulting graphic"]
    A --> F["Save the figure with fig.savefig at any time"]
    D --> F
    E --> F
```

### 3.1 Plotting from a script

"If you are using Matplotlib from within a script, the function `plt.show()` is your friend"
(Unit II, p.2).

`plt.show()` "starts an event loop, looks for all currently active figure objects, and opens one
or more interactive windows that display your figure or figures."

```python
# ------- file: myplot.py ------

import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)
plt.plot(x, np.sin(x))

plt.plot(x, np.cos(x))
plt.show()
```

Run it with:

```
$ python myplot.py
```

Three cautions from the notes:

1. `plt.show()` "does a lot under the hood, as it must interact with your system's interactive
   graphical backend."
2. "The details of this operation can vary greatly from system to system and even installation to
   installation, but matplotlib does its best to hide all these details from you."
3. **"The `plt.show()` command should be used only once per Python session, and is most often seen
   at the very end of the script. Multiple `show()` commands can lead to unpredictable
   backend-dependent behavior, and should mostly be avoided."** (Unit II, p.2)

### 3.2 Plotting from an IPython shell

Enable Matplotlib mode with the `%matplotlib` magic after starting `ipython`:

```text
In [1]: %matplotlib

Using matplotlib backend: TkAgg

In [2]: import matplotlib.pyplot as plt
```

The printed backend line (`TkAgg` in the notes) tells you which graphical backend was selected.

> "At this point, any `plt` plot command will cause a figure window to open, and further commands
> can be run to update the plot. Some changes (such as **modifying properties of lines that are
> already drawn**) will not draw automatically: to force an update, use `plt.draw()`. Using
> `plt.show()` in Matplotlib mode is not required." (Unit II, p.3)

### 3.3 Plotting from an IPython notebook

The notebook is "a browser-based interactive data analysis tool that can combine narrative, code,
graphics, HTML elements, and much more into a single executable document."

```python
%matplotlib notebook    # interactive plots embedded within the notebook
%matplotlib inline      # static images of your plot embedded in the notebook
```

The notes say: "For this book, we will generally opt for `%matplotlib inline`."

After running the magic (**"it needs to be done only once per kernel/session"**), any cell that
creates a plot embeds a PNG of the graphic:

```python
import numpy as np
x = np.linspace(0, 10, 100)
fig = plt.figure()
plt.plot(x, np.sin(x), '-')
plt.plot(x, np.cos(x), '--');
```

### 3.4 Saving Figures to File

> [!note] `plt` must already be imported for this cell
> The notebook cell on p.4 uses `plt` without importing it — that is an artefact of the surrounding
> notebook session. As a standalone script you need `import matplotlib.pyplot as plt` first.

"One nice feature of Matplotlib is the ability to save figures in a wide variety of formats.
Saving a figure can be done using the `savefig()` command."

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)
fig = plt.figure()
plt.plot(x, np.sin(x), '-')
plt.plot(x, np.cos(x), '--')

fig.savefig('my_figure.png')
```

**Program (actually executed, headless via `matplotlib.use('Agg')`):**

```python
import matplotlib
matplotlib.use('Agg')          # headless: draw to file instead of a window
import matplotlib.pyplot as plt
import numpy as np, os

x = np.linspace(0, 10, 100)
fig = plt.figure()
plt.plot(x, np.sin(x), '-')
plt.plot(x, np.cos(x), '--')
fig.savefig('/tmp/opencode/my_figure.png')
print("saved:", os.path.getsize('/tmp/opencode/my_figure.png'), "bytes")
```

**Output (actually produced):**

```
saved: 23053 bytes
```

In a notebook you can then display the file with IPython's `Image` object (Unit II, p.5):

```python
from IPython.display import Image
Image('my_figure.png')
```

**Format inference.** "In `savefig()`, the file format is inferred from the **extension** of the
given filename. Depending on what backends you have installed, many different file formats are
available."

**Supported file types on your system** — ask the figure's *canvas* object:

```python
fig.canvas.get_supported_filetypes()
```

**Output printed in the notes (Unit II, p.5):**

```python
{'eps': 'Encapsulated Postscript',
 'jpeg': 'Joint Photographic Experts Group',
 'jpg': 'Joint Photographic Experts Group',
 'pdf': 'Portable Document Format',
 'pgf': 'PGF code for LaTeX',
 'png': 'Portable Network Graphics',
 'ps': 'Postscript',
 'raw': 'Raw RGBA bitmap',
 'rgba': 'Raw RGBA bitmap',
 'svg': 'Scalable Vector Graphics',
 'svgz': 'Scalable Vector Graphics',
 'tif': 'Tagged Image File Format',
 'tiff': 'Tagged Image File Format'}
```

**Actual output on the verification machine (Matplotlib 3.11.2) — a `dict` of `str: str`:**

```python
{'avif': 'AV1 Image File Format',
 'eps': 'Encapsulated Postscript',
 'gif': 'Graphics Interchange Format',
 'jpeg': 'Joint Photographic Experts Group',
 'jpg': 'Joint Photographic Experts Group',
 'pdf': 'Portable Document Format',
 'pgf': 'PGF code for LaTeX',
 'png': 'Portable Network Graphics',
 'ps': 'Postscript',
 'raw': 'Raw RGBA bitmap',
 'rgba': 'Raw RGBA bitmap',
 'svg': 'Scalable Vector Graphics',
 'svgz': 'Scalable Vector Graphics',
 'tif': 'Tagged Image File Format',
 'tiff': 'Tagged Image File Format',
 'webp': 'WebP Image Format'}
```

> The modern list is a superset of the one printed in the notes: `avif`, `gif` and `webp` have been
> added by newer backends. **The list is backend-dependent** — that is precisely why the notes tell
> you to query it rather than memorise it.

Finally (Unit II, p.5): "Note that when saving your figure, it's **not necessary** to use
`plt.show()` or related commands discussed earlier."

### Interpretation / exam angle
The three contexts differ only in *how the image reaches the user*: a **window** (script), a
**live-updating window** (IPython shell), an **embedded image** (notebook) — and in all three the
**file output path (`fig.savefig`) is independent of display**.

---

## 4. Two Interfaces for the Price of One

> A potentially confusing feature of Matplotlib is its **dual interfaces** (Unit II, p.6):
> - a convenient **MATLAB-style state-based interface**, and
> - a more powerful **object-oriented interface**.

### Aim
Pick the right interface for the job.

### Concept
"Matplotlib was originally written as a Python alternative for MATLAB users, and much of its syntax
reflects that fact" (Unit II, p.7).

### 4.1 MATLAB-style Interface

The MATLAB-style tools live in the `pyplot` (`plt`) interface.

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)

plt.figure()                  # create a plot figure
plt.subplot(2, 1, 1)          # (rows, columns, panel number)
plt.plot(x, np.sin(x))
plt.subplot(2, 1, 2)
plt.plot(x, np.cos(x));
```

*(Verified — runs clean; saved to `/tmp/opencode/b6.png`.)*

> It is important to note that this interface is **stateful**: it keeps track of the "current"
> figure and axes, which are where all `plt` commands are applied. You can get a reference to these
> using the `plt.gcf()` (**g**et **c**urrent **f**igure) and `plt.gca()` (**g**et **c**urrent
> **a**xes) routines.

> "While this stateful interface is fast and convenient for simple plots, it is easy to run into
> problems. For example, once the second panel is created, **how can we go back and add something to
> the first?** This is possible within the MATLAB-style interface, but a bit clunky. Fortunately,
> there is a better way." (Unit II, p.7)

### 4.2 Object-oriented interface

"The plotting functions are **methods of explicit `Figure` and `Axes` objects**."

```python
import matplotlib.pyplot as plt
import numpy as np

x = np.linspace(0, 10, 100)

# First create a grid of plots
# ax will be an array of two Axes objects
fig, ax = plt.subplots(2)

# Call plot() method on the appropriate object
ax[0].plot(x, np.sin(x))
ax[1].plot(x, np.cos(x));
```

*(Verified — runs clean; saved to `/tmp/opencode/b7.png`.)*

"For more simple plots, the choice of which style to use is largely a matter of preference, but the
object-oriented approach can become a **necessity** as plots become more complicated. The
difference is as small as switching `plt.plot()` to `ax.plot()`, but there are a few gotchas that we
will highlight as they come up."

### Comparison table (listed syllabus comparison)

| Aspect | MATLAB-style (state-based) | Object-oriented |
|---|---|---|
| Namespace | `matplotlib.pyplot` → `plt` | `Figure` / `Axes` objects from `plt.subplots()` |
| Creation | `plt.figure()`, `plt.subplot(2,1,1)` | `fig, ax = plt.subplots(rows, cols)` |
| Plotting call | `plt.plot(x, y)` | `ax.plot(x, y)` |
| Which axes gets the line? | the implicit **"current" axes** | the **explicit** `ax` you name |
| Tracks hidden state? | Yes — "keeps track of the 'current' figure and axes" | No |
| Introspect / re-select a panel | Clunky — use `plt.gcf()` / `plt.gca()` to fish it back out | Trivial — `ax[0]`, `ax[1]` |
| Axes returned by `subplots` | none (void) | array of `Axes` objects |
| Good for | quick, simple, one-off plots | multi-panel figures, fine control, anything you edit later |
| Origin | written as a Python alternative for MATLAB users | the "better way" for complicated plots |
| Source | Unit II, p.7 | Unit II, p.8 |

### Interpretation
Rule of thumb from the notes: **one plot → either; several plots you will keep editing → object
oriented.**

---

## 5. The Figure and Axes Relationship

### Aim
Understand the two objects every Matplotlib plot hangs off, and why `fig` ≠ `ax`.

### Concept

> "For all Matplotlib plots, we start by creating a **figure and an axes**" (Unit II, p.9).

- "the **figure** (an instance of the class `plt.Figure`) can be thought of as a **single container**
  that contains all the objects representing axes, graphics, text, and labels."
- "The **axes** (an instance of the class `plt.Axes`) ... is a **bounding box with ticks and labels**,
  which will eventually contain the plot elements that make up our visualization."
- "we'll commonly use the variable name **`fig`** to refer to a figure instance, and **`ax`** to refer
  to an axes instance or group of axes instances." (Unit II, p.9)

> Note the plural naming trap: the **class** is `Axes` (one object), but the name `axes` in prose is
> used for the whole thing. A single "axes" holds ticks, labels *and* the data lines — it is **not**
> a synonym for a single axis line.

```mermaid
graph TD
    A["Figure — plt.Figure — one container for everything"] --> B["Axes — plt.Axes — bounding box with ticks and labels"]
    B --> C["ax.plot lines"]
    B --> D["ax.scatter points"]
    B --> E["ax.hist bars"]
    B --> F["ax.contour and ax.imshow regions"]
    B --> G["ax.errorbar error bars"]
    B --> H["ax.text and ax.annotate labels"]
```

### Syntax

```python
fig = plt.figure()   # an empty Figure
ax  = plt.axes()     # a single Axes drawn on that Figure
```

### Program

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

fig = plt.figure()
ax = plt.axes()
x = np.linspace(0, 10, 1000)
ax.plot(x, np.sin(x))
fig.savefig('/tmp/opencode/b8.png')
print(type(fig).__name__, type(ax).__name__)
```

**Output (actually produced):** `Figure Axes`

*(Run completed without error.)*

### Explanation — the alternative

"Alternatively, we can use the **pylab interface** and let the figure and axes be **created for us
in the background**" (Unit II, p.9):

```python
plt.plot(x, np.sin(x))
```

Both of the following produce a figure; the first is explicit, the second is implicit:

```python
fig = plt.figure()          # explicit
ax  = plt.axes()
ax.plot(x, np.sin(x))

plt.plot(x, np.sin(x))      # implicit - pyplot creates figure + axes for you
```

**Worked flow (from the notes, Unit II, p.4–p.9):**

```mermaid
graph TD
    A["Import matplotlib.pyplot as plt"] --> B["Optional plt.style.use to set a global style"]
    B --> C["Create the Figure with plt.figure or plt.subplots"]
    C --> D["Draw data with plot scatter hist contour errorbar"]
    D --> E["Style with color linestyle markersize labels"]
    E --> F["Add meaning with legend title text annotate axvline"]
    F --> G["Show with plt.show or write with fig.savefig"]
    G --> H["Optional global tweaks via the matplotlibrc file"]
```

### Interpretation
`fig` owns the canvas (the whole image file). `ax` owns the *plotting area* inside it. Anything you
want drawn must be attached to an `ax`; anything about the page as a whole (size, DPI, format) is a
`fig` job.

---

## 6. Simple Line Plots

### Aim
Draw one or more lines, and control their **colour** and **line style**.

### Concept
"The `plt.plot()` function takes additional arguments that can be used to specify these" (Unit II,
p.11). Two of the most-used keyword arguments are `color=` and `linestyle=`.

```mermaid
graph TD
    Q{"What are you plotting?"} -->|"A continuous series"| A["Use plot — lines join the points"]
    Q -->|"Independent observations"| B["Use scatter or plot with a marker code"]
    A --> C["Adjust with color and linestyle"]
    C --> D["Label it and add a legend"]
    B --> D
```

### Syntax

```python
ax.plot(x, y, color=..., linestyle=...)
```

### Program — colours (Unit II, p.11)

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')
x = np.linspace(0, 10, 100)

plt.plot(x, np.sin(x - 0), color='blue')          # specify color by name
plt.plot(x, np.sin(x - 1), color='g')             # short color code (rgbcmyk)
plt.plot(x, np.sin(x - 2), color='0.75')          # Grayscale between 0 and 1
plt.plot(x, np.sin(x - 3), color='#FFDD44')       # Hex code (RRGGBB from 00 to FF)
plt.plot(x, np.sin(x - 4), color=(1.0, 0.2, 0.3)) # RGB tuple, values 0 to 1
plt.plot(x, np.sin(x - 5), color='chartreuse')    # all HTML color names supported
fig = plt.gcf()
fig.savefig('/tmp/opencode/b11.png')
print("all six color specifications accepted")
```

**Output (actually produced):** `all six color specifications accepted`

> "If no color is specified, Matplotlib will automatically **cycle through a set of default
> colors** for multiple lines." (Unit II, p.11)

#### Colour specification table

| Form | Example | Meaning |
|---|---|---|
| Colour name | `color='blue'` | any of the basic named colours |
| Short code | `color='g'` | one letter from **rgbcmyk** |
| Grey level | `color='0.75'` | grayscale string `'0'`–`'1'` (black → white) |
| Hex code | `color='#FFDD44'` | `#RRGGBB`, each byte `00`–`FF` |
| RGB tuple | `color=(1.0, 0.2, 0.3)` | three floats from `0` to `1` |
| HTML name | `color='chartreuse'` | "all HTML color names supported" |

The single-character codes reflect the standard abbreviations in **RGB** (Red/Green/Blue) and
**CMYK** (Cyan/Magenta/Yellow/blacK), "commonly used for digital color graphics" (Unit II, p.13).

### Program — line styles (Unit II, p.12)

```python
plt.plot(x, x + 0, linestyle='solid')
plt.plot(x, x + 1, linestyle='dashed')
plt.plot(x, x + 2, linestyle='dashdot')
plt.plot(x, x + 3, linestyle='dotted')
# For short, you can use the following codes:
plt.plot(x, x + 4, linestyle='-')  # solid
plt.plot(x, x + 5, linestyle='--') # dashed
plt.plot(x, x + 6, linestyle='-.') # dashdot
plt.plot(x, x + 7, linestyle=':')   # dotted
plt.savefig('/tmp/opencode/b12.png')
print("all eight line styles accepted")
```

**Output (actually produced):** `all eight line styles accepted`

#### Line style table

| Long keyword | Short code | Appearance |
|---|---|---|
| `linestyle='solid'` | `'-'` | continuous |
| `linestyle='dashed'` | `'--'` | medium dashes |
| `linestyle='dashdot'` | `'-.'` | dash then dot |
| `linestyle='dotted'` | `':'` | dots |

### Program — combined codes (Unit II, p.12)

"Line style and color codes can be combined into a **single non-keyword argument**":

```python
plt.plot(x, x + 0, '-g')  # solid green
plt.plot(x, x + 1, '--c') # dashed cyan
plt.plot(x, x + 2, '-.k') # dashdot black
plt.plot(x, x + 3, ':r')  # dotted red
plt.savefig('/tmp/opencode/b13.png')
print("combined style+color strings accepted")
```

**Output (actually produced):** `combined style+color strings accepted`

#### Combined-code table

| Combined string | Line style | Colour |
|---|---|---|
| `'-g'` | solid | green |
| `'--c'` | dashed | cyan |
| `'-.k'` | dash-dot | black |
| `':r'` | dotted | red |
| `'-ok'` (p.14) | solid **with circle markers** | black |

### Multiple lines in one figure

"To create a single figure with multiple lines, we can simply **call the plot function multiple
times**" (Unit II, p.10):

```python
plt.plot(x, np.sin(x))
plt.plot(x, np.cos(x))
```

### Explanation / Interpretation
There are three nesting levels of style control, from coarse to fine:

1. **Global** — `plt.style.use('classic')` sets the look of everything.
2. **Per-figure** — `figsize`, `dpi`, `facecolor` on the Figure.
3. **Per-line** — `color`, `linestyle`, `linewidth`, `markersize` on each `plot` call.

"There are many other keyword arguments that can be used to fine-tune the appearance of the plot;
for more details, I'd suggest **viewing the docstring of the `plt.plot()` function** using IPython's
help tools" (Unit II, p.12).

### Applications
Grey-scale-safe and print-safe line sets; the `$`-prefixed `label` strings used for legends (see
[[#15. Customization]]).

---

## 7. Simple Scatter Plots

### Aim
Show points as *individual* marks, and encode extra variables in size and colour.

### Concept
"Another commonly used plot type is the simple scatter plot, a close cousin of the line plot.
Instead of points being **joined by line segments**, here the points are represented individually
with a **dot, circle, or other shape**" (Unit II, p.13).

### 7.1 Scatter plots with `plt.plot`

"It turns out that this same function can produce scatter plots as well":

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')
x = np.linspace(0, 10, 30)
y = np.sin(x)
plt.plot(x, y, 'o', color='black')
plt.savefig('/tmp/opencode/b14.png')
print("scatter-via-plot ok")
```

**Output (actually produced):** `scatter-via-plot ok`

> "The **third argument** in the function call is a character that represents the **type of symbol**
> used for the plotting. Just as you can specify options such as `'-'`, `'--'` to control the line
> style, the **marker style** has its own set of short string codes." (Unit II, p.13)

```python
rng = np.random.RandomState(0)
for marker in ['o', '.', ',', 'x', '+', 'v', '^', '<', '>', 's', 'd']:
    plt.plot(rng.rand(5), rng.rand(5), marker,
             label="marker='{0}'".format(marker))
plt.legend(numpoints=1)
plt.xlim(0, 1.8)
plt.savefig('/tmp/opencode/b15.png')
print("11 markers drawn")
```

**Output (actually produced):** `11 markers drawn`

*(Verified — the file `/tmp/opencode/b15.png` is produced without error.)*

| Marker code | Shape |
|---|---|
| `'o'` | circle |
| `'.'` | point |
| `','` | pixel |
| `'x'` | cross |
| `'+'` | plus |
| `'v'` | triangle down |
| `'^'` | triangle up |
| `'<'` | triangle left |
| `'>'` | triangle right |
| `'s'` | square |
| `'d'` | diamond |

"For even more possibilities, these character codes can be used **together with line and color
codes** to plot points along with a line connecting them":

```python
plt.plot(x, y, '-ok')
plt.savefig('/tmp/opencode/b16.png')
print("-ok ok")
```

*(Verified.)*

Additional keyword arguments specify a wide range of line and marker properties:

```python
plt.plot(x, y, '-p', color='gray',
         markersize=15, linewidth=4,
         markerfacecolor='white',
         markeredgecolor='gray',
         markeredgewidth=2)
plt.ylim(-1.2, 1.2)
plt.savefig('/tmp/opencode/b17.png')
print("styled markers ok")
```

*(Verified.)* — this is how you produce a pentagon `'p'` with a hollow white face and a thick grey
rim.

### 7.2 Scatter plots with `plt.scatter`

"A second, more powerful method of creating scatter plots is the `plt.scatter` function":

```python
plt.scatter(x, y, marker='o');
plt.savefig('/tmp/opencode/b18.png')
print("plt.scatter ok")
```

*(Verified.)*

> The **primary difference**: "`plt.scatter` ... can be used to create scatter plots where the
> **properties of each individual point (size, face color, edge color, etc.) can be individually
> controlled or mapped to data**." (Unit II, p.16)

```python
rng = np.random.RandomState(0)
x = rng.randn(100)
y = rng.randn(100)
colors = rng.rand(100)
sizes = 1000 * rng.rand(100)
plt.scatter(x, y, c=colors, s=sizes, alpha=0.3,
            cmap='viridis')
plt.colorbar()  # show color scale
plt.savefig('/tmp/opencode/b19.png')
print("c[:4] =", colors[:4].round(4).tolist())
print("s[:4] =", sizes[:4].round(2).tolist())
```

**Output (actually produced):**

```
c[:4] = [0.9619, 0.2921, 0.2408, 0.1003]
s[:4] = [392.68, 956.41, 187.13, 903.98]
```

> [!note] Correction — a mangled line in the extraction
> On p.16 the notes print:
> ```
> rng = np.random.RandomState(0)x
>  = rng.randn(100)
> ```
> A stray `x` was glued onto the end of line 1 and the variable name fell off the start of line 2.
> The intended (and working) code is:
> ```python
> rng = np.random.RandomState(0)
> x = rng.randn(100)
> ```
> As written, the first line is a `SyntaxError` and the second is a `NameError`.

**Interpretation:** "Notice that the **`color` argument is automatically mapped to a color scale**
(shown here by the `colorbar()` command), and that the **`size` argument is given in pixels**."
The colour and size of points can be used "to convey information in the visualization, in order to
visualize **multidimensional data**."

### 7.3 The Iris example — four dimensions in one plot (Unit II, p.17)

> **Unverified block.** Requires `scikit-learn`, which is not installed on the verification
> machine. Presented as printed in the notes.

```python
from sklearn.datasets import load_iris
iris = load_iris()
features = iris.data.T
plt.scatter(features[0], features[1], alpha=0.2, s=100*features[3], c=iris.target,
            cmap='viridis')
plt.xlabel(iris.feature_names[0])
plt.ylabel(iris.feature_names[1]);
```

**Explanation (verbatim point of the notes):** "this scatter plot has given us the ability to
**simultaneously explore four different dimensions** of the data: the (x, y) location of each point
corresponds to the **sepal length and width**, the **size** of the point is related to the
**petal width**, and the **color** is related to the particular **species** of flower."

"Multicolor and multifeature scatter plots like this can be useful for both **exploration and
presentation** of data."

### 7.4 `plot` versus `scatter`: a note on efficiency

> "Aside from the different features available in `plt.plot` and `plt.scatter`, **`plt.plot` can be
> noticeably more efficient than `plt.scatter`**."
> - "The reason is that `plt.scatter` has the capability to render a **different size and/or color
>   for each point**, so the renderer must do the **extra work of constructing each point
>   individually**."
> - "In `plt.plot`, on the other hand, the points are always essentially **clones of each other**,
>   so the work of determining the appearance of the points is done **only once for the entire set
>   of data**."
> - "For large datasets, the difference between these two can lead to **vastly different
>   performance**, and for this reason, **`plt.plot` should be preferred over `plt.scatter` for
>   large datasets**." (Unit II, p.17)

#### `plt.plot()` vs `plt.scatter()` comparison table

| Aspect | `plt.plot()` / `ax.plot()` | `plt.scatter()` / `ax.scatter()` |
|---|---|---|
| Primary role | **line plots** (default) and scatter plots via a marker code | **scatter plots** only |
| Marker selection | third positional character `'o'`, `'-ok'`, `'-p'` | keyword `marker='o'` |
| Per-point colour | No — one colour for the whole series | Yes — `c=colors` array, auto-mapped to a colour scale |
| Per-point size | No — one `markersize` for the series | Yes — `s=sizes` array, **in pixels** |
| Transparency | `alpha=` on the whole artist | `alpha=` on the whole scatter, but visually essential when points overlap |
| Colour scale legend | manual | `plt.colorbar()` shows the scale |
| Rendering cost | appearance resolved **once** for all points | each point **constructed individually** |
| Recommended for | **large datasets** (per the notes) | small/medium sets where size and colour must encode variables |

> [!note] Correction — the performance gap did not reproduce on this machine
> The efficiency claim is the notes' claim (Python Data Science Handbook, written against older
> Matplotlib). I measured it on **Matplotlib 3.11.2** with `canvas.draw()` timing:
> ```
> n=1000 :  plot 39.3 ms,  scatter 31.9 ms,  ratio 0.81x
> n=50000:  plot 75.8 ms,  scatter 63.2 ms,  ratio 0.83x
> ```
> `scatter` was **not** slower. Modern renderers optimise the uniform-`scatter` path, so the
> "vastly different performance" warning no longer holds in this configuration. **For the exam,
> state the notes' rule** (`plot` preferred for large data) **and know that the reasoning behind it
> is per-point renderer work.**

### Interpretation
Choose by *question*: "is x a continuum?" → `plot`; "are these independent observations, and do I
have extra variables to show?" → `scatter`.

---

## 8. Visualizing Errors

### Aim
Show how uncertain each measurement is, so a plot carries the full story.

### Concept
> "For any scientific measurement, **accurate accounting for errors is nearly as important, if not
> more important, than accurate reporting of the number itself**." (Unit II, p.18)

### The motivating example (Unit II, p.18) — the Hubble constant

This example is **in the source** and is the single best justification for error bars:

| Statement | Value |
|---|---|
| Literature value of the Hubble constant | ≈ **71** (km/s)/Mpc |
| My measured value | **74** (km/s)/Mpc |
| Are they consistent? | *"The only correct answer, given this information, is: **there is no way to know**."* |

Now augment with reported uncertainties:

| Source | Value with uncertainty |
|---|---|
| Literature | 71 **± 2.5** (km/s)/Mpc |
| My method | 74 **± 5** (km/s)/Mpc |

> "Now are the values consistent? **That is a question that can be quantitatively answered.**"

(In fact the intervals 68.5–73.5 and 69–79 do overlap, so they *are* consistent — but the notes'
point is structural: **only the error bars make the question answerable at all**.)

"In visualization of data and results, showing these errors effectively can make a plot convey much
more complete information."

### 8.1 Basic Errorbars

"A basic errorbar can be created with a single Matplotlib function call":

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')
x = np.linspace(0, 10, 50)
dy = 0.8
y = np.sin(x) + dy * np.random.randn(50)
plt.errorbar(x, y, yerr=dy, fmt='.k')
plt.savefig('/tmp/opencode/b21.png')
print("basic errorbar ok")
```

**Output (actually produced):** `basic errorbar ok`

> "Here the **`fmt`** is a format code controlling the appearance of lines and points, and has the
> **same syntax as the shorthand** used in `plt.plot`" (see Sections 6 and 7).

### 8.2 Errorbar options

"The `errorbar` function has many options to fine-tune the outputs. Using these additional options
you can easily customize the aesthetics of your errorbar plot."

```python
plt.errorbar(x, y, yerr=dy, fmt='o', color='black', ecolor='lightgray',
             elinewidth=3, capsize=0)
plt.savefig('/tmp/opencode/b22.png')
print("styled errorbar ok")
```

**Output (actually produced):** `styled errorbar ok`

> "I often find it helpful, **especially in crowded plots**, to make the errorbars **lighter than the
> points** themselves."

#### Errorbar parameters used in the notes

| Parameter | Role |
|---|---|
| `yerr` | vertical error magnitude |
| `xerr` | horizontal errors — "you can also specify horizontal errorbars (`xerr`)" (p.19) |
| `fmt` | shorthand format code, same syntax as `plot` |
| `color` | colour of the marker/line |
| `ecolor` | colour of the error bars themselves |
| `elinewidth` | thickness of the error bars |
| `capsize` | length of the little end caps on the bars |
| — | "**one-sided errorbars**, and many other variants" (p.19) |

> "For more information on the options available, refer to the docstring of `plt.errorbar`."

### 8.3 Continuous Errors — `plt.fill_between`

> "In some situations it is desirable to show errorbars on **continuous quantities**. Though
> Matplotlib does not have a built-in convenience routine for this type of application, it's
> relatively easy to **combine primitives** like `plt.plot` and `plt.fill_between` for a useful
> result." (Unit II, p.20)

The notes demonstrate this with a **Gaussian process regression** — "a method of fitting a very
flexible **non-parametric** function to data with a **continuous measure of the uncertainty**."

> **Unverified block.** Requires `scikit-learn`, which is not installed here. Presented as printed
> in the notes, with the correction below.

```python
from sklearn.gaussian_process import GaussianProcess
# define the model and draw some data
model = lambda x: x * np.sin(x)
xdata = np.array([1, 3, 5, 6, 8])
ydata = model(xdata)
# Compute the Gaussian process fit
gp = GaussianProcess(corr='cubic', theta0=1e-2, thetaL=1e-4, thetaU=1E-1,
                     random_start=100)
gp.fit(xdata[:, np.newaxis], ydata)
xfit = np.linspace(0, 10, 1000)
yfit, MSE = gp.predict(xfit[:, np.newaxis], eval_MSE=True)
dyfit = 2 * np.sqrt(MSE)
# 2*sigma ~ 95% confidence region
```

> [!note] Correction — the `GaussianProcess` import is obsolete
> The notes import `from sklearn.gaussian_process import GaussianProcess`. That class **no longer
> exists in scikit-learn**; it was replaced by the estimator API. The modern equivalent is:
> ```python
> from sklearn.gaussian_process import GaussianProcessRegressor
> from sklearn.gaussian_process.kernels import Cubic, ConstantKernel
> ```
> and correspondingly `gp = GaussianProcessRegressor(kernel=..., alpha=1e-10,
> n_restarts_optimizer=100)` in place of `corr=`, `theta0=`, `thetaL=`, `thetaU=`,
> `random_start=`. **Unverified** — scikit-learn is not installed on the verification machine.
>
> Also note the line-break damage in the extraction at p.20:
> `model = lambda x: x * np.sin(x)xdata = np.array([1, 3, 5, 6, 8]) ydata = model(xdata)`
> has been restored above to three separate statements.

"We now have `xfit`, `yfit`, and `dyfit`, which sample the continuous fit to our data. We could pass
these to the `plt.errorbar` function as above, but **we don't really want to plot 1,000 points with
1,000 errorbars**. Instead, we can use the `plt.fill_between` function with a light color:"

```python
plt.plot(xdata, ydata, 'or')
plt.plot(xfit, yfit, '-', color='gray')
plt.fill_between(xfit, yfit - dyfit, yfit + dyfit,
                 color='gray', alpha=0.2)
plt.xlim(0, 10)
```

> **Partial verification.** The three plotting calls above were executed successfully against
> **stand-in** `xfit` / `yfit` / `dyfit` arrays (the Gaussian process fit itself needs scikit-learn
> and was **not** run). This confirms the `fill_between` syntax and argument order; it does not
> verify the GP output.

**Explanation — how `fill_between` works:**

> "we pass an **x value, then the lower y-bound, then the upper y-bound**, and the result is that
> the **area between these regions is filled**."

**Interpretation — what the picture means (verbatim):**

- "in regions **near a measured data point**, the model is **strongly constrained** and this is
  reflected in the **small model errors**."
- "In regions **far from a measured data point**, the model is **not strongly constrained**, and the
  model errors **increase**."

So the grey band is a *direct visual readout of data density*: narrow where you have data, wide
where you are extrapolating. This is the "hat" of a Gaussian process and is exactly why error
visualisation matters — it shows the model **do not** trust.

"For more information on the options available in `plt.fill_between()` (and the closely related
`plt.fill()` function), see the function docstring."

### Applications
Any regression with a confidence band; any fit whose validity region is smaller than the plot.

---

## 9. Density and Contour Plots

> [!warning] Read this before the section title
> The syllabus and the notes both call this **"Density and Contour Plots"**, but what the notes
> actually deliver is **contour / colour-coded region plotting of a 3-D function** — `contour`,
> `contourf`, `imshow`. They do **not** cover `plt.hexbin` and do **not** cover a true 2-D
> **KDE** density plot. Keep that distinction if the examiner uses the word "density" strictly.

### Aim
Show three-dimensional data ($z = f(x,y)$) in a two-dimensional plot using contours and colour.

### Concept

> "Sometimes it is useful to display three-dimensional data in two dimensions using **contours or
> color-coded regions**. There are **three** Matplotlib functions that can be helpful for this task:
> `plt.contour` for contour plots, `plt.contourf` for filled contour plots, and `plt.imshow` for
> showing images." (Unit II, p.22)

### Visualizing a Three-Dimensional Function

> **Correction applied.** On p.22 the function body was flattened onto one line by the PDF
> extraction (`def f(x, y): return np.sin(x) ** 10 + ...`). It is restored here to proper
> indentation:

```python
def f(x, y):
    return np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)
```

*(Verified — this exact form executes.)*

> A contour plot "takes **three arguments**: a **grid of x values**, a **grid of y values**, and a
> **grid of z values**. The x and y values represent **positions** on the plot, and the z values
> will be represented by the **contour levels**." (p.22)

"Perhaps the most straightforward way to prepare such data is to use the **`np.meshgrid`** function,
which builds two-dimensional grids from one-dimensional arrays":

```python
x = np.linspace(0, 5, 50)
y = np.linspace(0, 5, 40)

X, Y = np.meshgrid(x, y)
Z = f(X, Y)
```

**Verified:** `Z shape: (40, 50)`, `min = -0.9971`, `max = 1.05`.

### Program — line-only contour (p.22)

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')

def f(x, y):
    return np.sin(x) ** 10 + np.cos(10 + y * x) * np.cos(x)

x = np.linspace(0, 5, 50)
y = np.linspace(0, 5, 40)
X, Y = np.meshgrid(x, y)
Z = f(X, Y)

plt.contour(X, Y, Z, colors='black')
plt.savefig('/tmp/opencode/b24.png')
print("contour ok")
```

**Output (actually produced):** `contour ok`

> "Notice that by default when a **single color** is used, **negative values are represented by
> dashed lines, and positive values by solid lines**." (p.22)

### Colour-coded contours with a colormap (p.23)

"Alternatively, the lines can be color-coded by specifying a colormap with the **`cmap`** argument.
Here, we'll also specify that we want more lines to be drawn — **20 equally spaced intervals** within
the data range":

```python
plt.contour(X, Y, Z, 20, cmap='RdGy')
plt.savefig('/tmp/opencode/b25.png')
print("colour-coded contour ok")
```

**Output (actually produced):** `colour-coded contour ok`

### Three `imshow()` gotchas (p.23) — reproduced verbatim

> "There are a few potential gotchas with `imshow()`, however:
>
> - `plt.imshow()` **doesn't accept an x and y grid**, so you must **manually specify the `extent`
>   `[xmin, xmax, ymin, ymax]`** of the image on the plot.
> - `plt.imshow()` **by default follows the standard image array definition where the origin is in
>   the upper left**, not in the lower left as in most contour plots. This **must be changed** when
>   showing gridded data.
> - `plt.imshow()` will **automatically adjust the axis aspect ratio** to match the input data;
>   this can be changed by setting, for example, `plt.axis(aspect='image')` to make x and y units
>   match."

> [!note] Correction — `plt.axis(aspect='image')` no longer parses
> On Matplotlib 3.11.2 the notes' third gotcha raises:
> ```
> TypeError: axis() got an unexpected keyword argument 'aspect'
> ```
> The working modern equivalents are `plt.axis('image')` or `plt.axis('equal')` — **`plt.axis('image')`
> was verified to run.** (`ax.set_aspect('image')` does *not* work; `set_aspect` wants a float.)
> The first two gotchas are unchanged and were confirmed: `imshow`'s `origin` default is still `None`
> (= upper-left, per the array convention).

### Combining contour + image + labels + colorbar (p.23)

> "it can sometimes be useful to **combine contour plots and image plots**. For example, here we'll
> use a **partially transparent background image** (with transparency set via the **`alpha`**
> parameter) and **overplot contours with labels on the contours themselves** (using the
> **`plt.clabel()`** function)"

```python
contours = plt.contour(X, Y, Z, 3, colors='black')
plt.clabel(contours, inline=True, fontsize=8)
plt.imshow(Z, extent=[0, 5, 0, 5], origin='lower', cmap='RdGy', alpha=0.5)
plt.colorbar()
plt.savefig('/tmp/opencode/b26.png')
print("contour + clabel + imshow + colorbar ok")
```

**Output (actually produced):** `contour + clabel + imshow + colorbar ok`

> "The combination of these three functions — `plt.contour`, `plt.contourf`, and `plt.imshow` —
> gives **nearly limitless possibilities** for displaying this sort of three-dimensional data within
> a two-dimensional plot."

### Filled contours (p.23)

> "Our plot is looking nicer, but the **spaces between the lines may be a bit distracting**. We can
> change this by switching to a **filled contour plot** using the `plt.contourf()` function
> (**notice the `f` at the end**), which uses largely the same syntax as `plt.contour()`. Additionally,
> we'll add a `plt.colorbar()` command, which **automatically creates an additional axis with labeled
> color information** for the plot."

```python
plt.contourf(X, Y, Z, 20, cmap='RdGy')
plt.colorbar()
plt.savefig('/tmp/opencode/b27.png')
print("contourf + colorbar ok")
```

**Output (actually produced):** `contourf + colorbar ok`

### Function summary table

| Function | Produces | Key extra arguments (per the notes) |
|---|---|---|
| `plt.contour(X, Y, Z, levels, cmap=..., colors=...)` | line-only contours | a **single colour** ⇒ dashed = negative, solid = positive; `cmap` to colour-code; integer `levels` for number of intervals |
| `plt.contourf(X, Y, Z, levels, cmap=...)` | **filled** contours (the `f` = fill) | same syntax as `contour` |
| `plt.imshow(Z, extent=..., origin=..., cmap=..., alpha=...)` | image / colour-coded regions | `extent=[xmin,xmax,ymin,ymax]` required; `origin='lower'` for gridded data; `alpha` for transparency |
| `plt.clabel(contours, inline=True, fontsize=8)` | contour value labels | operates on the object returned by `contour` |
| `plt.colorbar()` | labelled colour axis | auto-creates an extra axes |

### Interpretation
`contour` says "here are the iso-lines"; `contourf` + `colorbar` says "here is the value everywhere".
The notes chose **`RdGy`** ("short for Red-Gray"), "which is a good choice for **centered data**" —
i.e. data with meaningful zero.

---

## 10. Histograms

### Aim
Show the **distribution** of a numeric variable.

### Concept
> "A histogram is basically used to represent data provided in a form of some groups. It is accurate
> method for the graphical representation of **numerical data distribution**. It is a type of **bar
> plot** where **X-axis represents the bin ranges** while **Y-axis gives information about
> frequency**." (p.24)

> "To create a histogram the first step is to create **bin** of the ranges, then distribute the whole
> range of the values into a series of intervals, and **count the values which fall into each of the
> intervals**. **Bins are clearly identified as consecutive, non-overlapping intervals of
> variables.** The `matplotlib.pyplot.hist()` function is used to compute and create histogram of
> `x`."

### The full `plt.hist()` parameter table (Unit II, p.24) — reproduced

| Attribute | parameter |
|---|---|
| `x` | array or sequence of array |
| `bins` | optional parameter contains integer or sequence or strings |
| `density` | optional parameter contains boolean values |
| `range` | optional parameter represents upper and lower range of bins |
| `histtype` | optional parameter used to create type of histogram [bar, barstacked, step, stepfilled], default is "bar" |
| `align` | optional parameter controls the plotting of histogram [left, right, mid] |
| `weights` | optional parameter contains array of weights having same dimensions as x |
| `bottom` | location of the baseline of each bin |
| `rwidth` | optional parameter which is relative width of the bars with respect to bin width |
| `color` | optional parameter used to set color or sequence of color specs |
| `label` | optional parameter string or sequence of string to match with multiple datasets |
| `log` | optional parameter used to set histogram axis on log scale |

> **Note:** these are the twelve the notes list. The current signature (verified on 3.11.2) also
> accepts `cumulative`, `orientation`, `stacked` and `data`.

### Program — creating a histogram (p.24)

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')

# Creating dataset
a = np.array([22, 87, 5, 43, 56, 73, 55, 54, 11, 20, 51, 5, 79, 31, 27])

# Creating histogram
fig, ax = plt.subplots(figsize=(10, 7))
ax.hist(a, bins=[0, 25, 50, 75, 100])

# Show plot
plt.savefig('/tmp/opencode/b28.png')
print("histogram ok")
```

**Output (actually produced):** `histogram ok`

**Verification of the counts** (`hist` returns `(n, bins, patches)`):

```
counts: [5. 3. 5. 2.]   edges: [ 0. 25. 50. 75. 100.]
type of patches: BarContainer (length 4)
```

So 15 values landed in `[0,25)`, `[25,50)`, `[50,75)`, `[75,100]` — 5 + 3 + 5 + 2 = 15 = `len(a)`.

### Customization of Histogram (p.26)

> "Matplotlib provides a range of different methods to customize histogram. `matplotlib.pyplot.hist()`
> function itself provides many attributes with the help of which we can modify a histogram. The
> `hist()` function **provides a patches object** which gives access to the properties of the created
> objects, using this we can modify the plot according to our will."

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

from matplotlib import colors
from matplotlib.ticker import PercentFormatter

plt.style.use('default')

# Creating dataset
np.random.seed(23685752)

N_points = 10000

n_bins = 20

# Creating distribution
x = np.random.randn(N_points)
y = .8 ** x + np.random.randn(10000) + 25

# Creating histogram
fig, axs = plt.subplots(1, 1,
                        figsize=(10, 7),
                        tight_layout=True)

axs.hist(x, bins=n_bins)

# Show plot
plt.savefig('/tmp/opencode/b29.png')
print("20-bin histogram of 10000 standard normals ok")
```

**Output (actually produced):** `20-bin histogram of 10000 standard normals ok`

> [!note] Note on `patches` — the terminology changed
> The notes (p.26) say `hist()` "provides a **patches object**". On Matplotlib 3.11.2 `hist()` returns
> a **`BarContainer`** — verified as `type(...).__name__ == 'BarContainer'` with `len == 4` for a
> 4-bin histogram. A `BarContainer` *is* the container of the bar patches, so the notes' intent
> still holds, but the type name to quote in an exam is `BarContainer`. Note the notes also import
> `matplotlib.colors` and `matplotlib.ticker.PercentFormatter` but never use them in the shown
> example — they are there to hint at the `density=True` + percent-axis customisation route.

### Interpretation
`bins` is the single most consequential argument: too few and you lose shape, too many and you see
noise. Everything else in the table (`rwidth`, `align`, `bottom`, `histtype`) is presentation; `bins`,
`range`, `density` and `weights` are **semantics**.

---

## 11. Legends

### Aim
Tell the reader what each mark in the plot means.

### Concept
> "A legend is basically an **area in the plot which describes the elements present in the graph**.
> Matplotlib provides an inbuilt method named **`legend()`** for this purpose." (p.27)

### 11.1 Simple legend

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

plt.style.use('default')

# Import libraries
import matplotlib.pyplot as plt

# Creating plot
plt.plot([1, 2, 3, 4])

plt.title('simple legend example ')

# Creating legend
plt.legend(['simple legend example'])

# Show plot
plt.savefig('/tmp/opencode/b30.png')
print("simple legend ok")
```

**Output (actually produced):** `simple legend ok`

When you supply a **list of strings** and nothing else, Matplotlib pairs them positionally with the
existing line handles, in the order they were created. The alternative — used in Section 6 and
Section 15 — is to put the text on the artist itself with `label=` and call a bare `plt.legend()`:

```python
plt.plot(x, y, label="series A")
plt.legend()
```

### 11.2 Creating a legend with a colour box (p.28)

> "To create a legend with a color box, **patches** are used provided by the **`matplotlib.patches`**
> module. A **patch is nothing but a 2D artist with face color and edge color**."

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import matplotlib.patches as mpatches

plt.style.use('default')

# Creating plot
plt.plot([1, 2, 3, 4], color='blue')

plt.title('simple legend example ')

# Creating legend with color box
blue_patch = mpatches.Patch(color='blue', label='blue legend')

plt.legend(handles=[blue_patch])

# Show plot
plt.savefig('/tmp/opencode/b31.png')
print("colour-box legend ok; handle type:", type(blue_patch).__name__)
```

**Output (actually produced):** `colour-box legend ok; handle type: Patch`

### Explanation
When you build a legend by hand you pass **`handles=`** — a list of artists you want *represented*,
rather than letting Matplotlib auto-collect the current lines. A `Patch` is a bare rectangle used
purely as a legend swatch; it is never added to the axes.

This is also the trick used in Section 7's marker gallery:

```python
plt.legend(numpoints=1)     # force one marker glyph per entry, not a line segment
```

### When to use which

| Situation | Call |
|---|---|
| each plotted line already has a `label=` | `plt.legend()` |
| you want to name lines by hand | `plt.legend(['name A', 'name B'])` |
| the "series" is a colour region, not a line | build `mpatches.Patch(...)` and pass `handles=` |
| markers only, no connecting line | `plt.legend(numpoints=1)` |

---

## 12. Colors and Colormaps

### Aim
Map data values onto colour systematically, and find the right map.

### Concept
A **colormap** is a function from a scalar to a colour. In the notes it appears as the `cmap=`
argument of `contour`, `contourf`, `imshow` and `scatter`, and is explained on p.23:

> "Here we chose the **RdGy** (short for **Red-Gray**) colormap, which is a **good choice for
> centered data**. Matplotlib has a wide range of colormaps available, which you can easily browse
> in IPython by doing a **tab completion on the `plt.cm` module**"

```text
In [1]: plt.cm.<TAB>
        # press TAB here — the module autocompletes to every registered colormap
```

Verified: `plt.cm` is the `matplotlib.cm` module and both `viridis` and `RdGy` are reachable as
attributes.

### The two colormaps named in the notes

| Colormap | Family | Where the notes use it | Why |
|---|---|---|---|
| **`viridis`** | sequential, perceptually uniform, colour-blind friendly | `plt.scatter(..., cmap='viridis')` with `plt.colorbar()` (p.16, p.17) | maps an unordered magnitude onto colour with monotonically increasing lightness |
| **`RdGy`** | diverging, red ↔ grey | `plt.contour(..., cmap='RdGy')`, `plt.contourf(...)`, `plt.imshow(...)` (p.23) | "a good choice for **centered data**" — zero is the neutral middle |

### How to attach a colour scale

```python
plt.scatter(x, y, c=colors, s=sizes, alpha=0.3, cmap='viridis')
plt.colorbar()          # show color scale
```

> "Notice that the **color argument is automatically mapped to a color scale** (shown here by the
> `colorbar()` command)" (p.16)

`plt.colorbar()` "automatically creates an **additional axis with labeled color information** for
the plot" (p.23) — remember this when you later meet subplots, because it consumes an axes slot.

---

## 13. Subplots

> [!warning] Not sufficiently covered in the provided notes
> The PDF names this topic but gives only **2 lines** and a figure image — no worked example, no
> `plt.subplots(rows, cols)` walkthrough, no discussion of `sharex`/`sharey`, `figsize`, `tight_layout`
> or `gridspec`. Here is what the notes actually say: *"There are many cases where you will want to
> generate a plot that contains several smaller plots within it. That is exactly what a subplot is! A
> common version of the subplot is the 4x4 subplot. An example of the 4x4 subplot is below:"*
> followed by an image. You will need another source for exam depth here.

### What the notes *do* give you

Three usable pieces, scattered elsewhere in the document:

1. **`plt.subplot(2, 1, 1)`** — Unit II, p.7, under MATLAB-style Interface. The parameter tuple is
   documented in a comment: `# (rows, columns, panel number)`. **Cross-reference this** — it is the
   *only* explicitly-parameterised subplot call in the entire PDF.
2. **`fig, ax = plt.subplots(2)`** — Unit II, p.8. The notes comment it: `# ax will be an array of
   two Axes objects`, then use `ax[0].plot(...)` and `ax[1].plot(...)`. This is the canonical modern
   form and it is fully worked.
3. **`fig, axs = plt.subplots(1, 1, figsize=(10, 7), tight_layout=True)`** — Unit II, p.26, inside
   the histogram example, showing `figsize` and `tight_layout` on a `subplots` call.

Both of those were verified to run during this note's checks.

### Minimum working pattern (verified)

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')
x = np.linspace(0, 10, 100)

fig, ax = plt.subplots(2)       # 2 rows, 1 column
ax[0].plot(x, np.sin(x))
ax[1].plot(x, np.cos(x))
plt.savefig('/tmp/opencode/b7.png')
print("2x1 subplot ok")
```

**Output (actually produced):** `2x1 subplot ok`

### Interpretation
The 4×4 figure in the notes is a **grid**, and the lesson it is illustrating is layout, not API
detail. Use `plt.subplots(rows, cols, figsize=(w, h), tight_layout=True)` and index `ax` as a 2-D
NumPy array (`ax[1, 2]`) — the notes only demonstrate the 1-D `ax[i]` case.

---

## 14. Text and Annotation

> "Matplotlib offers the ability to **place text within a chart**. The only condition is it requires
> the **positioning co-ordinate of the x and y-axis** to place the text." (p.30)

The notes divide annotation into two families: **annotate using text** (methods 1–3) and **annotate
using shapes** (methods 4–7).

```mermaid
graph TD
    Q{"What do you need to mark?"} -->|"A labelled data point"| A["1 — plt.annotate with arrowprops"]
    Q -->|"Free-floating text"| B["2 — ax.text or plt.text"]
    Q -->|"A titled caption box"| C["3 — ax.text with a bbox"]
    Q -->|"An event on the time axis"| D["4 — plt.axvline"]
    Q -->|"A threshold on the value axis"| E["5 — plt.axhline"]
    Q -->|"A region of interest"| F["6 — Rectangle via ax.add_patch"]
    Q -->|"A single point or cluster"| G["7 — patches.Circle"]
```

> "Combining shapes with text annotations will definitely create a **better solution** to annotating
> graphs." (p.32)

### 14.1 `plt.annotate()`

> "To input text using matplotlib's `plt.annotate()` we need to declare **two things**, which is the
> `xy` coordinates which tells matplotlib **where** we want to input our text and the **`s`**
> attribute [the text itself]. There is also an added attribute as well, this is called the
> **`arrowprops`** attribute, which basically allows us to input an **arrow pointing towards a
> specific point** in our graph. If arrows and texts are used within the `plt.annotate()` function,
> you can also use **two xy coordinates**, one for the arrow and the other for the text. This can be
> declared via **`xy()`** and **`xytext()`** respectively."

#### Parameters (as given in the notes)

| Parameter | Meaning (p.30) |
|---|---|
| `s` | The text of the annotation |
| `xy` | The point `(x, y)` to annotate |
| `xytext` | The position `(x, y)` to place the text at (If `None`, defaults to `xy`) |
| `arrowprops` | The properties used to draw an arrow between the positions `xy` and `xytext` |

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')

years = np.arange(2000, 2011)
sal   = np.array([30000, 38000, 52000, 61000, 45000, 58000, 75000, 42000, 30000, 48000, 62000])

plt.plot(years, sal)

# Label and coordinate
plt.annotate('My Money Goal Has been Reached!', xy=(2003, 14000), xytext=(2002, 20000),
             # Arrow Pointer
             arrowprops=dict(facecolor='red'))

plt.savefig('/tmp/opencode/src_annot.png')
print("annotate ok")
```

**Output (actually produced):** `annotate ok`

> The coordinates in the notes (`xy=(2003, 14000)`, `xytext=(2002, 20000)`) belong to a financial
> plot that is not shown in the PDF. The plotting lines above are minimal scaffolding added so the
> snippet could actually be executed and checked.

### 14.2 `ax.text()` / `plt.text()`

> "Another way to annotate text is to use the function **`ax.text()`** which is also known as
> **`Axes.text()`**. This function is a much simpler way to input text, as `ax.text()` **only adds
> the text to the Axes at locations x, y in data coordinates**. This exact function can also be
> called using **`plt.text()`** as well."

#### Parameters (p.31)

| Parameter | Meaning |
|---|---|
| `x` | The x axis position to place text |
| `y` | The y axis position to place text |
| `s` | String to input text |
| `fontsize` | change the size of the font |
| `ha` | horizontal alignment |
| `va` | vertical alignment |

```python
fig, ax = plt.subplots()
ax.plot([1, 2, 3, 4])
ax.text(0.5, 0.5, 'Hello World!', size=24, ha='center', va='center')
plt.savefig('/tmp/opencode/src_pltext.png')
print("ax.text ok")
```

**Output (actually produced):** `ax.text ok`  *(and `plt.text(...)` with the same arguments also verified.)*

**Difference from `annotate`:** `text` has **no arrow** and only one coordinate pair.

### 14.3 Placing a text box — `bbox`

> "Similarly, you can also place **text boxes** with our `ax.text()` function, the text box is
> created through the use of the **`bbox`** function. The only difference between our previous step
> and this current one is we require to create a new variable called **`textbox`**."

```python
# Create our text box
textbox = dict(boxstyle='round', facecolor='wheat', alpha=0.5)

# place a text box in upper left in axes coords, input our text box
ax.text(0.05, 0.95, 'This is a histogram', transform=ax.transAxes, fontsize=14,
        verticalalignment='top', bbox=textbox)
plt.savefig('/tmp/opencode/b34.png')
print("textbox ok")
```

**Output (actually produced):** `textbox ok`

**Key idea:** `transform=ax.transAxes` switches from **data coordinates** to **axes coordinates**, so
`(0.05, 0.95)` means "5% across, 95% up" of the *plot area* — the label then stays put when the data
changes. The notes comment it as "place a text box in **upper left in axes coords**".

### 14.4 `plt.axvline()` — vertical line

> "Matplotlib allows the ability to input a **vertical line** to highlight a specific spot of a graph,
> by doing so we can identify **key statistics** such as ... the significance of the **2008 Great
> financial crash**. To create a vertical line annotation we can use the function `plt.axvline()`
> which basically creates a vertical line from a specified **x-axis spot**."

#### Parameters (p.33)

| Parameter | Meaning |
|---|---|
| `x` | The x axis position to place vertical line |
| `color` | Color of the line graph |
| `linestyle` | Line graph style |

```python
plt.plot(years, sal)
plt.axvline(2007, color='r', linestyle='dashed')
plt.savefig('/tmp/opencode/src_vline.png')
print("axvline ok")
```

**Output (actually produced):** `axvline ok`

### 14.5 `plt.axhline()` — horizontal line

> "Similarly, you can also annotate using a horizontal line, this can simply be created using the
> function **`plt.axhline()`**. The only difference in the parameters between this function and the
> previous `plt.axvline()` is the requirement of the **y axis position**."

#### Parameters (p.33)

| Parameter | Meaning |
|---|---|
| `y` | The y axis position to place **vertical** line ¹ |
| `color` | Color of the line graph |
| `linestyle` | Line graph style |

¹ the notes' table text says "vertical line"; in context it is the **horizontal** line's `y` position.

```python
plt.plot(years, sal)
plt.axhline(60000, color='r', linestyle='dashed')
plt.savefig('/tmp/opencode/src_hline.png')
print("axhline ok")
```

**Output (actually produced):** `axhline ok`

### 14.6 Highlighting a region — `Rectangle`

> "To input a rectangle in matplotlib we need to **import our rectangle package** ... `from
> matplotlib.patches import Rectangle`. Afterwards, we can now use our function
> **`ax.add_patch(Rectangle())`**."

#### Parameters (p.34)

| Parameter | Meaning |
|---|---|
| `xy` | The xy axis starting point for the **lower left** side of the rectangle |
| `width` | the width span of the rectangle |
| `height` | the height span of the rectangle |
| `color` | the color of the rectangle |

```python
from matplotlib.patches import Rectangle

plt.plot(years, sal)
ax = plt.gca()
ax.add_patch(Rectangle((2005, 55000), 6, 5000, color="red"))
plt.savefig('/tmp/opencode/src_rect.png')
print("Rectangle ok")
```

**Output (actually produced):** `Rectangle ok`

Note the positional tuple `((x0, y0), width, height)` — `xy` is a single argument, not two.

### 14.7 Highlighting a point — `patches.Circle()`

> "We can also create a **'looking glass' effect** using matplotlib. To do this we need to import the
> package **`matplotlib.patches as patches`** — this library stores our circle function
> (`patches.Circle()`)."

#### Parameters (p.35)

| Parameter | Meaning |
|---|---|
| `xy` | The xy axis of the **center** of the circle |
| `radius` | the size of the circle |
| `fc` | the color of the rectangle ¹ |
| `alpha` | transparency of the circle |

¹ the notes' table says "rectangle"; in context `fc` is the **fill colour** of the circle.

> [!note] The notes give the parameters but no example call
> p.35 lists the four parameters and then stops — there is no code. The snippet below is the minimal
> call assembled from exactly those four documented parameters, nothing more; it was executed and
> saved successfully.

```python
import matplotlib.patches as patches

plt.plot([1, 2, 3], [1, 4, 9])
ax = plt.gca()
ax.add_patch(patches.Circle((2, 4), radius=0.5, fc='blue', alpha=0.5))
plt.savefig('/tmp/opencode/src_circle.png')
print("Circle ok")
```

**Output (actually produced):** `Circle ok`

### Summary of the seven methods

| # | Function | Needs an import? | Draws | Points in data coords? |
|---|---|---|---|---|
| 1 | `plt.annotate(s, xy=, xytext=, arrowprops=)` | no | text **+ arrow** | yes (both ends) |
| 2 | `ax.text(x, y, s)` / `plt.text(...)` | no | text | yes |
| 3 | `ax.text(..., bbox=textbox, transform=ax.transAxes)` | no | text **in a rounded box** | axes coords if `transAxes` given |
| 4 | `plt.axvline(x, color=, linestyle=)` | no | vertical line | x position |
| 5 | `plt.axhline(y, color=, linestyle=)` | no | horizontal line | y position |
| 6 | `ax.add_patch(Rectangle((x,y), w, h, color=))` | `from matplotlib.patches import Rectangle` | filled region | lower-left corner |
| 7 | `ax.add_patch(patches.Circle(xy, radius=, fc=, alpha=))` | `import matplotlib.patches as patches` | magnifier circle | centre |

---

## 15. Customization

### Aim
Control the last mile: per-plot styling, tick placement and labels, and machine-wide defaults.

### Concept
Three levels of control, in increasing breadth: **one plot** → **one Axes** → **every plot**.

### 15.1 Customizing Individual Plots

```python
from matplotlib import pyplot as plt
import numpy as np
```

Note `from matplotlib import pyplot as plt` — an alternative spelling of the usual
`import matplotlib.pyplot as plt`.

### 15.2 Setting Tick Marks and Tick Labels

> "For the first plot, I'll use several **trigonometric functions** as sample data."

> [!note] Correction — a mangled line in the extraction
> p.35 prints:
> ```
> x = 2 * π * np.linspace(-1, 1, 1000)_, ax = plt.subplots()
> ```
> This is two statements that the extraction glued together. Repaired:
> ```python
> x = 2 * np.pi * np.linspace(-1, 1, 1000)
> _, ax = plt.subplots()
> ```

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np

plt.style.use('default')

pi = np.pi
x = 2 * pi * np.linspace(-1, 1, 1000)
_, ax = plt.subplots()

ax.plot(x, np.cos(x))
ax.plot(x, np.sin(x))
ax.plot(x, np.cos(x - pi))
plt.savefig('/tmp/opencode/p1.png')
print("ticks example: x spans", round(float(x.min()), 4), "to", round(float(x.max()), 4))
```

**Output (actually produced):** `x spans -6.2832 to 6.2832` (i.e. $-2\pi$ to $2\pi$)

"Using the defaults from the current version of Matplotlib (v. 3.0.2 at the time of this writing)
yields the following figure."

**Legend with mini-TeX labels:**

> "Since there is more than one line, let's add a legend. Here, I'm using Matplotlib's **included
> miniature TeX distribution** for the mathematical symbols. (Matplotlib can also render text
> elements with an external LaTeX distribution...)"

```python
ax.plot(x, np.cos(x), label=r"$ \cos \left( x \right) $")
ax.plot(x, np.sin(x), label=r"$ \sin \left( x \right) $")
ax.plot(x, np.cos(x - pi), label=r"$ \cos \left( x - \pi \right) $")

ax.legend(loc="upper right")
plt.savefig('/tmp/opencode/p2.png')
print("math legend ok")
```

*(Verified.)* The `r"..."` raw-string prefix and the `$...$` delimiters are what switch on
Matplotlib's built-in mathtext renderer.

**Ticks in terms of $\pi$:**

> "It's often helpful to **set the ticks and labels in terms of $\pi$** when dealing with
> trigonometric functions. (You can define a **custom tick formatter**, but for this plot it's simpler
> and more readable to **list the ticks and labels explicitly**.)"

```python
xticks = pi * np.arange(-2, 3, 1)
ax.set_xticks(xticks)

xlabels = [r"$-2 \pi$", r"$- \pi$", "0", r"$\pi$", r"$2 \pi$"]
ax.set_xticklabels(xlabels)

ax.set_yticks([-1, 0, 1])
plt.savefig('/tmp/opencode/p3.png')
print("xtick positions:", np.round(xticks, 4).tolist())
```

**Output (actually produced):**

```
xtick positions: [-6.2832, -3.1416, 0.0, 3.1416, 6.2832]
```

i.e. $-2\pi, -\pi, 0, \pi, 2\pi$ — five labels for the three `np.arange(-2, 3, 1)` steps, exactly
matching the five strings in `xlabels`.

#### Tick methods used

| Call | Effect |
|---|---|
| `ax.set_xticks(positions)` | put ticks at **data values** you choose |
| `ax.set_xticklabels(strings)` | replace their text (must be same length as ticks) |
| `ax.set_yticks([...])` | same, on the y axis |

### 15.3 The `matplotlibrc` File

> "Matplotlib takes the **first `matplotlibrc` file it finds**. To display the path to the current
> `matplotlibrc` file, use"

```python
import matplotlib
print(matplotlib.matplotlib_fname())
```

**Output (actually produced on the verification machine):**

```
/tmp/opencode/verify_venv/lib/python3.12/site-packages/matplotlib/mpl-data/matplotlibrc
```

> "Matplotlib also provides a **template `matplotlibrc` file**. This is incredibly useful, not just
> for writing your own **style sheets** or `matplotlibrc` file, but also for **understanding what
> customizations are available** for individual plots."

**The `matplotlibrc` the notes' author used:**

```
savefig.format: svg
savefig.transparent: True
```

> "Then to render each figure as a transparent SVG, I could just use `plt.savefig("assets/figure1")`
> rather than `plt.savefig("assets/figure1.svg", transparent=True)` **for each figure**."

**Interpretation:** two `matplotlibrc` lines replace two keyword arguments on every single
`savefig` call. This is the same trade-off as `plt.style.use` vs. per-call keywords, one level up.

---

## 16. Three-dimensional Plotting using Matplotlib

> [!warning] Not sufficiently covered in the provided notes
> The PDF names this topic and provides **exactly one worked example** — the 3-D **line** graph on
> p.38. For the other two plot types the notes only *assert* that they exist. Here is what the notes
> actually say: *"Like 2-D graphs, we can use different ways to represent 3-D graph. We can make a
> scatter plot, contour plot, surface plot, etc. Let's have a look at different 3-D plots."*
> followed immediately by the single line-graph example. **Absent, with no code at all:**
> - **`ax.scatter` / 3-D scatter** — the sentence names it; no code, no parameters.
> - **3-D contour** — the sentence names it; no code, no parameters.
> - **`plot_surface` / surface plot** — the sentence names it; no code, no parameters.
>
> You will need another source for exam depth here. What follows is the *only* 3-D material the notes
> contain, reproduced in full.

### Aim
Escape the 2-D plane.

### Concept

> "Matplotlib was introduced keeping in mind, **only two-dimensional plotting**. But at the time
> when the **release of 1.0** occurred, the 3d utilities were developed upon the 2d and thus, we have
> **3d implementation of data available today**! The 3d plots are enabled by importing the
> **`mplot3d` toolkit**." (p.37)

### Enabling 3-D — the syntax

```python
import numpy as np
import matplotlib.pyplot as plt

fig = plt.figure()

ax = plt.axes(projection='3d')
```

**Program (verified):**

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt

fig = plt.figure()
ax = plt.axes(projection='3d')
print("axes type:", type(ax).__name__)
plt.close('all')
```

**Output (actually produced):** `axes type: Axes3D`

> "With the above syntax three-dimensional axes are enabled and data can be plotted in 3
> dimensions. 3 dimension graph gives a **dynamic approach** and makes data more interactive."
> (p.37)

Note the essential part: **`projection='3d'`**. Without it you get an ordinary 2-D axes.

### The one example: 3-D lines and points

> "Graph with lines and point are the **simplest 3 dimensional graph**. **`ax.plot3d`** and
> **`ax.scatter`** are the function to plot line and point graph respectively." (p.38)

```python
# importing mplot3d toolkits, numpy and matplotlib
from mpl_toolkits import mplot3d
import numpy as np
import matplotlib.pyplot as plt

fig = plt.figure()

# syntax for 3-D projection
ax = plt.axes(projection='3d')

# defining all 3 axes
z = np.linspace(0, 1, 100)
x = z * np.sin(25 * z)
y = z * np.cos(25 * z)

# plotting
ax.plot3D(x, y, z, 'green')

ax.set_title('3D line plot geeks for geeks')
plt.show()
```

**Verified** (executed headless, saved to `/tmp/opencode/b41.png` — completed without error):

```
ok; x3[:4] [0.0, 0.0025, 0.0098, 0.0208]
```

Reading the example:

| Line | Role |
|---|---|
| `from mpl_toolkits import mplot3d` | loads the 3-D toolkit |
| `ax = plt.axes(projection='3d')` | creates a 3-D axes |
| `z = np.linspace(0, 1, 100)` | one parameter, 100 samples |
| `x = z * np.sin(25 * z)` | x as a function of z |
| `y = z * np.cos(25 * z)` | y as a function of z |
| `ax.plot3D(x, y, z, 'green')` | a **spiral** — the classic parametric curve |

That last point is the interpretation the example is really about: with **one free parameter $z$**,
$x$ and $y$ are derived from it, so the three "axes" are not independent — they trace a helix.

### Import forms the notes use

| Import | Notes location | Note |
|---|---|---|
| `from mpl_toolkits import mplot3d` | p.38 | the notes call it "the **mplot3d toolkits**" |
| `projection='3d'` | p.37, p.38 | the switch |

---

## 17. Geographic Data with Basemap

> [!warning] Not sufficiently covered in the provided notes
> The whole section is **roughly 15 lines of prose plus one two-line example**. There is **no
> argument-by-argument explanation** (the notes explicitly *defer* it), **no drawing of coastlines,
> borders, markers or graticules**, and **no city/location data example**. Here is what the notes
> actually say: *"The meaning of the arguments to Basemap will be discussed momentarily."* — and
> then the page ends and the next section begins. **The promised explanation never appears.** You
> will need another source for exam depth here.

### Concept

> "One common type of visualization in data science is that of **geographic data**. Matplotlib's main
> tool for this type of visualization is the **Basemap toolkit**, which is one of several Matplotlib
> **toolkits which lives under the `mpl_toolkits` namespace**." (p.39)

> "Admittedly, **Basemap feels a bit clunky** to use, and often even simple visualizations take much
> longer to render than you might hope. **More modern solutions such as leaflet or the Google Maps API
> may be a better choice** for more intensive map visualizations. Still, Basemap is a useful tool for
> Python users to have in their virtual toolbelts." (p.39)

### Installation (p.39)

"Installation of Basemap is straightforward; if you're using conda you can type this and the package
will be downloaded:"

```
$ conda install basemap
```

### The import and the one example

"We add just a single new import to our standard boilerplate:"

```python
%matplotlib inline

import numpy as np
import matplotlib.pyplot as plt

from mpl_toolkits.basemap import Basemap
```

> **Unverified.** Basemap is not installed on the verification machine and the notes themselves
> note it "feels a bit clunky". Also be aware: the package is **no longer maintained** and does not
> install on modern Python/NumPy; the notes' `conda install basemap` is what the syllabus is
> expecting you to know.

```python
plt.figure(figsize=(8, 8))

m = Basemap(projection='ortho', resolution=None, lat_0=50, lon_0=-100)

m.bluemarble(scale=0.5);
```

> **Unverified** — requires Basemap.

The four arguments that *do* appear, with only what the notes themselves say about them:

| Argument | Appears as | Notes' own gloss |
|---|---|---|
| `projection` | `'ortho'` | none given — the section's explanation was cut |
| `resolution` | `None` | none given; `None` disables outline downloads (NASA imagery instead) |
| `lat_0` | `50` | none given |
| `lon_0` | `-100` | none given |
| `m.bluemarble(scale=0.5)` | method call | none given |

> The notes also warn that "the graphics in the following also requires the **PIL** package in Python
> 2, or the **pillow** package in Python 3".

**Interpretation of what little there is:** the single example creates a **figure canvas**, then a
`Basemap` object bound to it with an **orthographic** projection centred near 50°N, 100°W (central
North America), then paints it with NASA's Blue Marble satellite imagery at half resolution.

---

## 18. Visualization with Seaborn

> [!warning] **THE BIGGEST GAP IN UNIT II — Not sufficiently covered in the provided notes**
> The **entire** Seaborn section on p.40 is **3 sentences** about why data visualization matters,
> followed by a subsection headed **"Pandas"** containing **one trivial `pd.DataFrame` example**. There
> is:
> - **no** `import seaborn as sns`
> - **no** `sns.set()` / `sns.set_theme()`
> - **no** Seaborn plotting function of any kind — no `sns.distplot`, `sns.jointplot`, `sns.pairplot`, `sns.catplot`, `sns.boxplot`, `sns.heatmap`, `sns.lmplot`
> - **no** customisation, no theme, no palette discussion
>
> Here is what the notes actually say, in full: *"Data Visualization is the presentation of data in
> pictorial format. It is extremely important for Data Analysis, primarily because of the fantastic
> ecosystem of data-centric Python packages. And it helps to understand the data, however, complex it
> is, the significance of data by summarizing and presenting a huge amount of data in a simple and
> easy-to-understand format and helps communicate information clearly and effectively."*
>
> **You will need another source for exam depth here.** Note also the earlier dangling reference on
> p.21 — the notes promise that "`Visualization With Seaborn`, where we discuss the Seaborn package,
> which has a more streamlined API for visualizing this type of continuous errorbar" — a promise
> this section never keeps.

> **Deliberately not expanded.** Seaborn content *does* exist elsewhere in the syllabus materials —
> Unit I uses it — but this note covers Unit II from its own source only. See
> [[Unit-I-Exploratory-Data-Analysis]] for the Seaborn usage that the course covers elsewhere, and
> come back to the matplotlib primitives in Sections 6–11 for what you can actually write from this
> unit.

### The three sentences the notes give (p.40)

> "Data Visualization is the **presentation of data in pictorial format**. It is extremely important
> for Data Analysis, primarily because of the **fantastic ecosystem of data-centric Python
> packages**. And it helps to **understand the data, however complex it is**, [by] **summarizing and
> presenting a huge amount of data in a simple and easy-to-understanding format** and **helps
> communicate information clearly and effectively**."

### The "Pandas" subsection

> "Pandas offer tools for **cleaning and processing** your data. It is the most popular Python
> library that is used for data analysis. In pandas, **a data table is called a dataframe**."

```python
# Python code demonstrate creating
import pandas as pd

# initialise data of lists.
data = {'Name': ['Mohe', 'Karnal', 'Yrik', 'jack'],
        'Age': [30, 21, 29, 28]}

# Create DataFrame
df = pd.DataFrame(data)

# Print the output.
df
```

**Output (actually produced):**

```
     Name  Age
0    Mohe   30
1  Karnal   21
2    Yrik   29
3    jack   28
```

**Verification detail:** `df.dtypes` on this build gives
`{'Name': <StringDtype(storage='python', na_value=nan)>, 'Age': dtype('int64')}` — the `Name`
column is a **string** dtype in pandas 3.x, not `object` as in older versions.

> [!note] Note on this subsection's placement
> A bare DataFrame construction sitting under a heading called *Visualization with seaborn* is almost
> certainly a **structural accident of the source document** — the Pandas material is a different
> topic that ended up inside this section. There is nothing in it that plots anything. Treat it as
> "here is a DataFrame", nothing more.

---

## 19. Important Exam Points

- **Matplotlib supports dozens of backends and output types**, so it works across operating systems
  and output formats (p.1). It is a *well-tested, cross-platform graphics engine* even if newer D3/
  ggplot tools feel "clunky and old-fashioned" by comparison (p.1).
- **Two import shorthands**: `import matplotlib as mpl` and `import matplotlib.pyplot as plt`. The
  latter is the one you plot with (p.1).
- **`plt.style.use('classic')`** sets a global style; available since Matplotlib 1.5 (p.2).
  *(On current Matplotlib the `'seaborn-whitegrid'` / `'seaborn-white'` names are now
  `'seaborn-v0_8-whitegrid'` / `'seaborn-v0_8-white'`.)*
- **Three execution contexts**: script → `plt.show()` **once, at the very end**; IPython shell →
  `%matplotlib`, then `plt.draw()` to force a redraw; IPython notebook → `%matplotlib inline`
  (or `notebook`), once per kernel (p.2–p.4).
- **`fig.savefig('name.ext')`** infers the format from the extension; it does **not** require
  `plt.show()`. Query `fig.canvas.get_supported_filetypes()` to see what your install supports
  (p.5).
- **Dual interfaces** — MATLAB-style state-based `plt` vs object-oriented `ax`. State is retrieved
  with **`plt.gcf()`** (current figure) and **`plt.gca()`** (current axes) (p.6–p.8).
- **`fig` is the container; `ax` is the bounding box with ticks and labels** (p.9).
- **Six ways to specify a colour**: name, short code (rgbcmyk), greyscale `'0'`–`'1'`, hex
  `#RRGGBB`, RGB tuple (0–1), HTML name. **Four line styles**: solid/dashed/dashdot/dotted, long
  or short (`'-'`, `'--'`, `'-.'`, `':'`). Both combine into one string: `'-g'`, `'--c'`,
  `'-.k'`, `':r'` (p.11–p.13).
- **`plt.plot` can make scatter plots** by passing a marker character as the third argument;
  `'-ok'` combines line style, colour and marker (p.13–p.14).
- **`plt.scatter` differs by allowing per-point size and colour**, mapped to data. Size is in
  **pixels**; `c=` is **automatically mapped to a colour scale** shown by `plt.colorbar()` (p.16).
- **Efficiency rule**: `plt.plot` should be preferred over `plt.scatter` for **large datasets**
  because `scatter` constructs each point individually (p.17).
- **Error bars are part of the result, not decoration.** Without uncertainties "there is no way to
  know" whether 71 and 74 (km/s)/Mpc agree (p.18).
- **`plt.errorbar(x, y, yerr=..., fmt=...)`** — `fmt` uses `plot` shorthand syntax; `xerr`,
  `ecolor`, `elinewidth`, `capsize` tune it (p.18–p.19).
- **Continuous errors** need no special function: combine **`plt.plot`** and
  **`plt.fill_between(x, lower, upper)`**. A narrow band = well-constrained region; a wide band =
  extrapolation (p.20).
- **Three functions for 2-D representation of 3-D data**: `plt.contour` (lines),
  `plt.contourf` (filled), `plt.imshow` (image). Plus `plt.clabel` and `plt.colorbar` (p.22–p.23).
- **`np.meshgrid`** turns 1-D x and y arrays into the 2-D grids `contour` needs (p.22).
- **Three `imshow` gotchas**: you must pass `extent`; the default `origin` is **upper-left**, not
  lower-left; it auto-adjusts the aspect ratio (p.23).
- **Single-colour contours encode sign by dashing**: negative = dashed, positive = solid (p.22).
- **Histogram**: X-axis = bin ranges, Y-axis = frequency; bins are *consecutive, non-overlapping
  intervals*. `hist()` returns a patches container (`BarContainer` today) (p.24, p.26).
- **`RdGy`** is a diverging colormap suited to **centered data**; **`viridis`** is the sequential
  one used for scatter. Browse with `plt.cm.<TAB>` (p.23).
- **Legends**: `plt.legend()` for labelled artists; `plt.legend(['name'])` to name lines positionally;
  `mpatches.Patch(...)` + `handles=` to build colour-box entries by hand (p.27–p.28).
- **Seven annotation methods**: `plt.annotate`, `ax.text`/`plt.text`, `bbox` text box,
  `plt.axvline`, `plt.axhline`, `Rectangle`, `patches.Circle` (p.30–p.35).
- **`transform=ax.transAxes`** positions text in axes fractions (0–1) rather than data units
  (p.32).
- **Ticks**: `set_xticks` + `set_xticklabels` with `$...$` mathtext lets you label axes in units of
  $\pi$ (p.35).
- **`matplotlib.matplotlib_fname()`** prints the path to the active `matplotlibrc`; Matplotlib uses
  the **first one it finds** (p.36).
- **3-D plotting** needs `projection='3d'` and/or `from mpl_toolkits import mplot3d`;
  `ax.plot3D(x, y, z)` draws 3-D lines (p.37–p.38).
- **Basemap** lives in `mpl_toolkits`; `$ conda install basemap`; needs `pillow` (p.39).

### Known gaps to be honest about in an exam

| Topic | Status in the notes |
|---|---|
| **Seaborn** (p.40) | **3 sentences + a trivial DataFrame.** No import, no function, no example. |
| **Subplots** (p.29) | 2 lines + an image. Real API only from p.7 `plt.subplot(2,1,1)` and p.8 `plt.subplots(2)`. |
| **3-D scatter / contour / surface** (p.37) | Named in prose, **no code for any of them**. Only `plot3D` is shown. |
| **Basemap arguments** (p.39) | Promised explanation is **cut**; only `projection`, `resolution`, `lat_0`, `lon_0`, `bluemarble` appear. |
| **"Density plots"** | Delivered as contour/filled-contour/image of $z=f(x,y)$. **No `hexbin`, no 2-D KDE.** |

---

## 20. Quick Self-Test

1. What is the difference between `import matplotlib as mpl` and `import matplotlib.pyplot as plt`? Which one do you actually plot with, and why?

   <details>
   <summary>Answer</summary>

   `matplotlib` is the whole package; `matplotlib.pyplot` is one sub-module inside it that holds the plotting functions. You plot with **`plt`**. Importing only `mpl` does not give you `plt.plot()`.
   </details>

2. You run a script twice and you called `plt.show()` after each plot. What is wrong, and what does the notes say to do instead?

   <details>
   <summary>Answer</summary>

   The notes are explicit: `plt.show()` "should be used only once per Python session, and is most often seen at the very end of the script. Multiple `show()` commands can lead to unpredictable backend-dependent behavior."
   </details>

3. In an IPython notebook you change a property of an already-drawn line and nothing happens. Which one function fixes it, and is it needed in a plain script?

   <details>
   <summary>Answer</summary>

   `plt.draw()`. No — in a plain script `plt.show()` handles display, and `draw()` is the IPython-Matplotlib-mode case (p.3).
   </details>

4. Write the one-liner that saves the current figure as a JPEG without ever opening a window.

   <details>
   <summary>Answer</summary>

   `fig.savefig('name.jpg')`. The format comes from the extension, and "it's not necessary to use `plt.show()`".
   </details>

5. What does `fig.canvas.get_supported_filetypes()` return, and why does the answer differ between machines?

   <details>
   <summary>Answer</summary>

   A `dict` mapping format extension → human-readable name. It differs because "depending on what backends you have installed, many different file formats are available" (p.5).
   </details>

6. Convert this MATLAB-style code to object-oriented form: `plt.subplot(2,1,1); plt.plot(x,y1); plt.subplot(2,1,2); plt.plot(x,y2)`.

   <details>
   <summary>Answer</summary>

   ```python
   fig, ax = plt.subplots(2)
   ax[0].plot(x, y1)
   ax[1].plot(x, y2)
   ```
   (`plt.subplots(2)` already means 2 rows × 1 column.)
   </details>

7. You created two subplots with the state-based interface and now want to add a curve to the **first** one. What is the state-based answer, and what does the notes say about it?

   <details>
   <summary>Answer</summary>

   You must fish the current axes back out with `plt.gcf()` / `plt.gca()`. The notes call this "possible ... but a bit clunky" and point to the object-oriented interface as "a better way" (p.7).
   </details>

8. Give all six ways the notes show of specifying a line colour, with one example each.

   <details>
   <summary>Answer</summary>

   name `'blue'`; short code `'g'`; greyscale `'0.75'`; hex `'#FFDD44'`; RGB tuple `(1.0, 0.2, 0.3)`; HTML name `'chartreuse'`.
   </details>

9. What does `plt.plot(x, x+2, '-.k')` draw?

   <details>
   <summary>Answer</summary>

   A **dash-dot black** line — linestyle and colour codes combined into one non-keyword string.
   </details>

10. `plt.scatter(x, y, c=colors, s=sizes)` — what are the units of `s`, and what happens to `c`?

   <details>
   <summary>Answer</summary>

   `s` is in **pixels**. `c` is "automatically mapped to a color scale", which you display with `plt.colorbar()`.
   </details>

11. Why does the notes recommend `plt.plot` over `plt.scatter` for large datasets?

   <details>
   <summary>Answer</summary>

   Because `scatter` can give every point its own size/colour, so "the renderer must do the extra work of constructing each point individually"; in `plot` the points are clones, so appearance is resolved once.
   </details>

12. Two Hubble-constant estimates: 71 and 74 (km/s)/Mpc. Can you say whether they agree? What changes if the errors are 71 ± 2.5 and 74 ± 5?

   <details>
   <summary>Answer</summary>

   Without uncertainties, "there is no way to know". With them it "is a question that can be quantitatively answered" — and the intervals overlap, so they are consistent.
   </details>

13. What three arguments does `plt.fill_between` take, and what does it draw?

   <details>
   <summary>Answer</summary>

   "an x value, then the lower y-bound, then the upper y-bound", and "the area between these regions is filled".
   </details>

14. Give the three `plt.imshow()` gotchas from the notes.

   <details>
   <summary>Answer</summary>

   (i) it takes no x/y grid, so you must give `extent`; (ii) default `origin` is **upper-left**, not lower-left like contour plots; (iii) it auto-adjusts aspect ratio, changeable with `plt.axis('image')`.
   </details>

15. What is the difference between `plt.contour` and `plt.contourf`, and how do you add a legend for the colour scale?

   <details>
   <summary>Answer</summary>

   `contour` draws lines, `contourf` ("the **f** at the end") fills them. `plt.colorbar()` adds "an additional axis with labeled color information".
   </details>

16. What do the X and Y axes of a histogram represent?

   <details>
   <summary>Answer</summary>

   X = the **bin ranges**; Y = the **frequency**. Bins are "consecutive, non-overlapping intervals of variables".
   </details>

17. You want a histogram legend entry that is a colour swatch rather than a line. How?

   <details>
   <summary>Answer</summary>

   Build `mpatches.Patch(color='blue', label='blue legend')` from `matplotlib.patches`, then `plt.legend(handles=[blue_patch])`.
   </details>

18. Name a colormap from the notes suited to data centred on zero, and say why.

   <details>
   <summary>Answer</summary>

   **`RdGy`** (Red-Gray) — "a good choice for centered data". The other one named is `viridis`, used for the scatter plots.
   </details>

19. `plt.annotate` versus `ax.text` — what is the one structural difference?

   <details>
   <summary>Answer</summary>

   `annotate` takes **two** coordinate pairs (`xy` for the arrow tip, `xytext` for the text) plus `arrowprops`; `ax.text` takes **one** (`x`, `y`) and draws no arrow.
   </details>

20. How do you place a caption box at "5% from the left, 95% up" regardless of the data values?

   <details>
   <summary>Answer</summary>

   Pass `transform=ax.transAxes` to `ax.text` — it switches from data coordinates to axes fractions (0–1). Combine with `bbox=dict(boxstyle='round', facecolor='wheat', alpha=0.5)`.
   </details>

21. Which two functions draw a straight reference line, and what is the one argument that differs?

   <details>
   <summary>Answer</summary>

   `plt.axvline(x, ...)` and `plt.axhline(y, ...)`. The first needs the **x** position, the second the **y** position.
   </details>

22. What must you import before `ax.add_patch(Rectangle((x,y), w, h))`, and what does `xy` refer to?

   <details>
   <summary>Answer</summary>

   `from matplotlib.patches import Rectangle`. `xy` is "the xy axis starting point for the **lower left** side of the rectangle".
   </details>

23. How do you label an axis in units of $\pi$?

   <details>
   <summary>Answer</summary>

   `xticks = pi * np.arange(-2, 3, 1)` then `ax.set_xticks(xticks)` and `ax.set_xticklabels([r"$-2 \pi$", r"$- \pi$", "0", r"$\pi$", r"$2 \pi$"])` — raw strings with `$...$` invoke mathtext.
   </details>

24. How do you find the path of the configuration file Matplotlib is currently using?

   <details>
   <summary>Answer</summary>

   `matplotlib.matplotlib_fname()`. Matplotlib "takes the **first** matplotlibrc file it finds".
   </details>

25. What single keyword turns an ordinary axes into a 3-D one, and which method draws the helix in the notes' only 3-D example?

   <details>
   <summary>Answer</summary>

   `projection='3d'` (as in `plt.axes(projection='3d')`), and `ax.plot3D(x, y, z, 'green')`.
   </details>

26. How do you get Basemap, and what does the notes' only example actually draw?

   <details>
   <summary>Answer</summary>

   `conda install basemap`, then `from mpl_toolkits.basemap import Basemap`. The example makes an 8×8-inch figure, a `Basemap(projection='ortho', resolution=None, lat_0=50, lon_0=-100)`, and paints it with `m.bluemarble(scale=0.5)`. It also needs `pillow`.
   </details>

27. **Honest-gap question.** Name three things the Unit II notes promise but do not deliver.

   <details>
   <summary>Answer</summary>

   Any three of: (1) **Seaborn** — 3 sentences, no import, no plotting function; (2) **Subplots** — 2 lines and an image, no `plt.subplots(rows, cols)` walkthrough; (3) **3-D scatter / contour / surface** — named in prose, no code; (4) **Basemap arguments** — the promised explanation is cut; (5) the earlier promise (p.21) that Seaborn would be covered as a "more streamlined API for visualizing this type of continuous errorbar".
   </details>

---

## Related Notes

- [[Unit-I-Exploratory-Data-Analysis]] — where the data for these plots comes from (and where the
  course does actually use Seaborn)
- [[Unit-III-Univariate-Analysis]] — the statistics behind the summaries plotted in Sections 8 and 10

---

## Questions for Unit II — Visualizing Using Matplotlib

Source: `DEV Unit II VISUALIZING USING MATPLOTLIB.pdf` (41 pp)

| Rank | Priority | Potential 15-mark question | Topics | Source | Answer lives in | Status |
|---|---|---|---|---|---|---|
| 1 | 🔴 Very High | **Explain importing Matplotlib, setting styles, and the three contexts (script, IPython shell, IPython notebook) for plotting. Explain saving figures to file.** | Imports; `plt.style.use`; `show()`/`draw()`; `savefig` | p.1–5 | §2–§3 | ⬜ |
| 2 | 🔴 Very High | **Explain the MATLAB-style and object-oriented interfaces of Matplotlib. Compare them with code.** | `plt.*` stateful vs `fig, ax` OO | p.6–8 | §4 | ⬜ |
| 3 | 🔴 Very High | **Explain simple line plots in Matplotlib: the Figure and Axes relationship, adjusting line colours and styles.** | `fig`/`ax`; `color` 6 forms; `linestyle` 8 forms; combined codes | p.9–12 | §5–§6 | ⬜ |
| 4 | 🔴 Very High | **Explain simple scatter plots with both `plt.plot()` and `plt.scatter()`. Compare the two and discuss efficiency.** | Markers; marker codes; kwargs; `scatter` c/s/alpha/cmap; efficiency | p.13–17 | §7 | ⬜ |
| 5 | 🔴 Very High | **Explain visualizing errors: basic errorbars and continuous errors using `fill_between()`.** | `errorbar`; `fmt`; `yerr`/`xerr`; `fill_between`; 2σ | p.18–21 | §8 | ⬜ |
| 6 | 🔴 Very High | **Explain density and contour plots using `contour`, `contourf`, `imshow`, `clabel` and `colorbar`. State the gotchas of `imshow`.** | 5 functions; 3 gotchas; `meshgrid`; RdGy | p.22–23 | §9 | ⬜ |
| 7 | 🟠 High | **Explain plotting and customizing histograms in Matplotlib. Describe the parameters of `plt.hist()`.** | 12-parameter table; density; customization | p.24–26 | §10 | ⬜ |
| 8 | 🟠 High | **Explain legends and colours in Matplotlib, including how to create a legend with a colour box.** | `legend()`; `numpoints`; `patches.Patch`; colormaps | p.27–28 | §11–§12 | ⬜ |
| 9 | 🟠 High | **Explain text and annotation in Matplotlib with all seven methods.** | `annotate`; `ax.text`; textbox `bbox`; `axvline`; `axhline`; `Rectangle`; `Circle` | p.29–35 | §14 | ⬜ |
| 10 | 🟠 High | **Explain customizing individual plots in Matplotlib: tick marks, tick labels and the `matplotlibrc` file.** | `set_xticks`; π-tick example; `matplotlib_fname()`; style sheets | p.35–36 | §15 | ⬜ |
| 11 | 🟡 Medium | **Explain subplots in Matplotlib.** ⚠️ *Notes only say "A common version of the subplot is the 4×4 subplot" and show a figure — see §13 cross-reference to p.7/p.8 code.* | Subplot layout | p.29 | §13 | ⬜ |
| 12 | 🟡 Medium | **Explain three-dimensional plotting using the `mplot3d` toolkit.** ⚠️ *Only `plot3D` exists in the notes; scatter3D/contour3D/surface3D are named but have no code.* | `axes(projection='3d')`; `plot3D` | p.37–38 | §16 | ⬜ |
| 13 | 🟡 Medium | **Explain geographic data visualization with the Basemap toolkit.** ⚠️ *Only one `Basemap(...)` + `bluemarble()` call; the promised argument explanation is cut off.* | Basemap; projections | p.39 | §17 | ⬜ |
| 14 | 🟡 Medium | **Explain visualization with Seaborn.** ⚠️ **GAP — the entire Seaborn section is 3 sentences plus one trivial `pd.DataFrame` example. No `import seaborn`, no `sns` call.** | Seaborn | p.40 | §18 | ⬜ |

---

---

## Diagrams for Unit II

### D10 · Figure and Axes containment — `graph TD`
*Unit II §5 · source p.9*

```
Figure (plt.Figure) - single container for everything
   |
   +-- Axes (plt.Axes) - bounding box with ticks and labels
   |       |
   |       +-- plot elements
   |
   +-- titles, labels, legends, text
```
> **Exam line:** the Figure is the *container*; the Axes is the *thing you plot into*.

---

### D11 · Three execution contexts — `graph TD`
*Unit II §2–3 · source p.2–4*

```
          Using Matplotlib
          /     |       \
     Script  IPython  IPython
             shell   notebook
        |        |         |
    plt.show()  %matplotlib  %matplotlib inline
    (event loop) (TkAgg)    (static PNG embedded)
```
> `savefig()` works in all three and does **not** need `show()`.

---

### D12 · MATLAB-style vs object-oriented — `graph TD`
*Unit II §4 · source p.6–8*

```
MATLAB-STYLE (stateful)          OBJECT-ORIENTED (explicit)
  plt.plot(x,y)                    fig, ax = plt.subplots(2)
  uses "current" figure/axes        ax[0].plot(x,y)
  plt.gcf() / plt.gca()             ax[1].plot(x,y)
  fast & convenient                 full control
  clunky to revisit                 scales to complex plots
```

---

### D13 · Line plot vs scatter plot decision — `graph TD`
*Unit II §7 · source p.13–17*

```
Data --> continuous over x? --YES--> LINE PLOT (plt.plot)
      --NO--> individual observations?
               --YES--> SCATTER (plt.scatter)
                            |
             need per-point size/colour? --YES--> plt.scatter
                                             --NO--> plt.plot(marker)
```

---

### D14 · Text and annotation — 7 methods — `graph TD`
*Unit II §14 · source p.29–35*

```
TEXT:      plt.annotate() | ax.text() / plt.text() | textbox via bbox
SHAPES:    plt.axvline()  | plt.axhline()         | Rectangle | Circle
```

---

---

## Related files

> [!note] Where to go next
> [[00-Master-Index]] · [[01-Syllabus-Coverage-Matrix]] · [[Final-Revision-Checklist]] ·
> [[README]]
