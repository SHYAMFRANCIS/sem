# CCS349 Image and Video Analytics — Unit 1 Study Material

> Exam-oriented notes for Unit 1: Image Representation, Digitization, Properties, Computer Vision, Data Structures, Resolutions, and Projection models.

## Contents

1. [Image Representation and Image Analysis Tasks](#1-image-representation-and-image-analysis-tasks)
2. [Image Digitization](#2-image-digitization)
3. [Levels of Image Data Representation](#3-levels-of-image-data-representation)
4. [Digital Image Properties](#4-digital-image-properties)
5. [Computer Vision](#5-computer-vision)
6. [Traditional Image Data Structures](#6-traditional-image-data-structures)
7. [Hierarchical Image Data Structures](#7-hierarchical-image-data-structures)
8. [Mathematical Representation of Images](#8-mathematical-representation-of-images)
9. [Perspective Projection (Pin-hole Camera Model)](#9-perspective-projection-of-a-3d-scene-onto-a-2d-image-plane-pin-hole-camera-model)
10. [Resolutions of a Digital Image](#10-resolutions-of-a-digital-image)

---

## 1. Image Representation and Image Analysis Tasks

### Introduction

An image is the starting point of any image analysis task. Computer vision must transform raw image data into information useful for a specific application. The transition from the input image(s) to the model reduces the information contained in the image to only what is relevant for the application domain. This process is divided into several steps and several intermediate levels of image representation.

### Definition

**Image representation** is the set of intermediate data structures (raw matrices, segments, geometric models, relational models) and the algorithms that map between them, used to describe an image at different abstraction levels. **Image analysis tasks** are the operations performed at each level, from raw brightness matrices up to scene understanding. Image representation is divided into **low-level image processing** and **high-level image understanding**.

### Core Concept

- The bottom layer contains raw image data (matrices of brightness values); higher levels interpret the data symbolically.
- Flow of information is not necessarily one-way: **feedback loops** allow high-level results to generate new tasks for low-level processing.
- Low-level methods use very little knowledge about content; high-level methods use knowledge, goals, plans, and AI techniques.

### Architecture/Fields

| Level | Representation | Data form | Typical processing |
|-------|----------------|-----------|--------------------|
| Low | Raw image matrix (grayscale/RGB) | Numeric matrices | Compression, denoising, edge extraction, sharpening |
| Middle | Segmented image, edges, regions | Labels, boundaries | Segmentation, object description, classification |
| High | Symbolic model of world | Objects, relations, geometry | Recognition, understanding, reasoning, tracking |

### Working

1. Sensor captures the scene; the image is digitized into a matrix with M rows, N columns.
2. Pre-processing: noise suppression (filtering), brightness enhancement, sharpening.
3. Feature extraction: edges, corners, textures.
4. Segmentation: separate objects from background and from each other (total vs. partial segmentation).
5. Object description and classification.
6. High-level matching of the scene to a world model; differences trigger feedback loops.

### Algorithm

```
INPUT: captured image scene
1: digitize -> f(x,y) matrix
2: suppress noise, enhance features        (low-level)
3: extract edges / regions
4: segment image into objects + background
5: describe objects (size, shape, relations)
6: compare with high-level world model
7: if mismatch -> feedback to step 2 with new goals
8: iterate until global understanding goal reached
```

### Workflow Diagram

```
            ┌──────────────────────────────────────────────┐
            │              HIGH-LEVEL VISION               │
            │  world model, knowledge, goals, AI reasoning │
            └───────▲──────────────────────────┬───────────┘
        feedback    │                          │ goals/tasks
            ┌───────┴──────────────────────────▼───────────┐
            │              MIDDLE LEVEL                   │
            │   segmentation, edge maps, region labels     │
            └───────▲──────────────────────────┬───────────┘
        features    │                          │ primitives
            ┌───────┴──────────────────────────▼───────────┐
            │              LOW-LEVEL VISION               │
            │ denoise, enhance, edges | compression       │
            └───────▲─────────────────────────────────────┘
                    │ digital image matrix
            ┌───────┴──────────────────────────┐
            │   SENSOR / CAMERA (capture)      │
            └──────────────────────────────────┘
```

### Example

Seeing a dark, non-touching object against a light background: low-level thresholding separates the object (total segmentation), its boundary is described as a chain code, and high-level vision decides the object is, say, a car.

### Advantages

- Organized hierarchy makes complex tasks tractable.
- Feedback loops let high-level knowledge guide low-level processing.
- Low-level data reduction (matrices → symbolic facts) makes reasoning efficient.

### Disadvantages

- Intermediate representations can be computationally heavy.
- Boundary between levels is inexact; errors propagate upward.
- Full understanding (imitating human cognition) is very difficult and computationally intensive.

### Applications

- 3D vision tasks, autonomous driving, medical image analysis, industrial inspection, robotics.

### Comparison

| Aspect | Low-level processing | High-level understanding |
|--------|----------------------|--------------------------|
| Knowledge used | Very little | Extensive world knowledge, AI |
| Input data | Original image matrices, brightness | Extracted relevant data, symbolic |
| Output data | Similar to input image (matrix) | Knowledge: size, shape, relations |
| Typical ops | Denoise, compress, edge extraction, segmentation | Recognition, reasoning, planning |
| Form | Quantitative | Symbolic |
| Overlap | ≈ Digital image processing | Computer vision proper |

### Important Exam Points

- Two categories: low-level image processing vs. high-level image understanding.
- Feedback loop = top-down (goal-driven) + bottom-up (data-driven) cooperation.
- Low-level data resembles input; high-level data is reduced, symbolic knowledge.
- Image representation levels: iconic images → segmented images → geometric representations → relational models.
- Edge extraction and segmentation are low/mid-level; understanding is high-level.
- Total segmentation possible only for simple tasks (e.g., dark objects on light background).
- Humans use lots of *a priori* knowledge; machines start from an array of numbers.

### Conclusion

Image analysis is a layered process: raw pixel matrices are progressively abstracted into objects and symbols. The cooperating bottom-up / top-down scheme with feedback loops is the key idea that connects low-level image processing with high-level computer vision.

---

## 2. Image Digitization

### Introduction

A continuous image captured by a sensor cannot be stored directly in a computer. It must be converted into a discrete form — a matrix of integer values — before any processing. This conversion is called **image digitization**, and it has two sub-stages: sampling and quantization.

### Definition

**Image digitization** = sampling the continuous image function f(x, y) into a matrix with M rows and N columns, plus **quantization**, which assigns each continuous sample an integer brightness value from K levels.

### Core Concept

- Continuous f(x, y) → sampled at grid points → quantized to integer gray-levels.
- Finer sampling (larger M, N) and finer quantization (larger K) ⇒ better approximation of f(x, y).
- Sampling = spatial discretization; Quantization = intensity (brightness) discretization.

### Architecture/Fields

| Component | Description |
|-----------|-------------|
| Sampling points | Ordered points in the plane; geometric relation = grid |
| Grid | Square or hexagonal arrangement of sampling points |
| Raster | Grid on which neighborhood relations are defined |
| Pixel / Picture element | One sample point; 3D version = voxel |
| Quantizer | Maps continuous brightness to K discrete levels |
| Matrix | Data structure holding the digitized image (M × N) |

### Working

- A sampling point (jΔx, kΔy) in the grid corresponds to one pixel.
- Sampled value fs(jΔx, kΔy) is continuous in brightness.
- Quantization rounds it to one of K = 2^b integer levels, where b = bits per pixel.
- The set of all pixels covers the entire image; result is an M × N matrix.

### Algorithm

```
INPUT: continuous image f(x, y)
1: define sampling grid (square or hexagonal), spacing Δx, Δy
2: for each grid point (j, k):
3:     sample brightness fs(jΔx, kΔy)
4:     quantize to nearest of K = 2^b levels
5:     store in matrix M × N
OUTPUT: digital image matrix
```

### Workflow Diagram

```
Continuous scene f(x,y)
      │
      ▼
 [SENSOR capture] ──► continuous image on sensor
      │
      ▼
 [SAMPLING]  f(x,y) ──► fs(jΔx, kΔy) at grid points   (M × N samples)
      │
      ▼
 [QUANTIZATION] brightness ──► one of K = 2^b integer levels
      │
      ▼
 Digital image matrix (M × N integers)
```

### Example

8-bit quantization: b = 8 ⇒ K = 2^8 = 256 gray levels (0 = black … 255 = white). A 512 × 512 image stores 512×512×8 bits = 262,144 bytes. If K is too small (e.g., 4 levels), smooth regions show **false contours** — artificial edges between brightness bands.

### Advantages

- Enables computer storage, processing, transmission.
- More M, N, K ⇒ better fidelity to the original image.
- Standard matrix form integrates with array-based algorithms.

### Disadvantages

- Loss of information (irreversible discretization).
- Insufficient quantization → false contours.
- Insufficient sampling → aliasing / loss of fine detail.
- High M, N, K ⇒ more memory and computation.

### Applications

- All digital imaging: cameras, scanners, medical imaging (CT/MRI), satellite sensors.

### Comparison

| Aspect | Sampling | Quantization |
|--------|----------|--------------|
| What is discretized | Spatial coordinates (x, y) | Brightness value f |
| Result | M × N grid of samples | K integer gray levels |
| Control parameter | Grid spacing Δx, Δy | Bits b (K = 2^b) |
| Defect if too coarse | Aliasing, blurring | False contours |

### Important Exam Points

- Two steps: sampling and quantization.
- Sampling points ordered in plane; their geometric relation is the **grid** (square/hexagonal). Distinguish grid from **raster**.
- One sampling point = one **pixel**; 3D analog = **voxel**.
- K = 2^b brightness levels for b bits.
- Main problem of insufficient quantization: **false contours**.
- Better approximation needs large M, N and large K.

### Conclusion

Digitization converts a continuous image into a discrete matrix through sampling (space) and quantization (intensity). Both must be fine enough — especially quantization levels — to avoid visible artifacts like false contours.

---

## 3. Levels of Image Data Representation

### Introduction

Computer visual perception aims to find the relation between an input image and models of the real world. Between the raw input image and the semantic model, information passes through several abstraction levels, each with its own data structure.

### Definition

The four levels of image data representation are: (1) **iconic images**, (2) **segmented images**, (3) **geometric representations**, and (4) **relational models**.

### Core Concept

- Iconic level: original numeric data, integer matrices of pixel brightness.
- Segmented level: pixels grouped into parts that likely belong to the same objects.
- Geometric level: explicit 2D/3D shape knowledge.
- Relational level: high-level abstraction for efficient reasoning (database-like).

### Architecture/Fields

| Level | Name | Content | Example structure |
|-------|------|---------|-------------------|
| 1 | Iconic images | Raw brightness data | Integer matrix |
| 2 | Segmented images | Groups/parts of objects | Region labels, chains |
| 3 | Geometric representations | 2D/3D shapes | Polygon lists, surfaces |
| 4 | Relational models | Objects + relations | Relational tables |

### Working

1. Capture raw image → iconic representation (matrix).
2. Segment: cluster similar pixels into object candidates.
3. Fit geometric primitives (lines, curves, surfaces).
4. Build relational descriptions ("car left of tree", sizes, adjacency).
5. Feedback may return to lower levels when hypotheses need data support.

### Algorithm

```
1: acquire iconic image matrix
2: segment into regions (thresholding, clustering...)
3: extract geometry of regions (boundaries, area, shape)
4: derive object-property lists and relations
5: match relations against world-model database
```

### Workflow Diagram

```
Scene ──► [1] ICONIC (raw matrix f(x,y))
             │
             ▼
          [2] SEGMENTED (regions/objects groups)
             │
             ▼
          [3] GEOMETRIC (2D/3D shape models)
             │
             ▼
          [4] RELATIONAL MODEL (objects + relations)
             │
             ▼ feedback to any layer if needed
        World model / understanding
```

### Example

A traffic image: iconic level stores gray values; segmentation finds vehicles and road; geometric level approximates a car as a rectangle + wheels; relational model stores "car₁ ahead of car₂, distance ≈ 5 m".

### Advantages

- Progressive abstraction reduces data and increases semantic meaning.
- Each level supports different algorithms; levels can be omitted if not needed.
- Bi-directional information flow enables refinement.

### Disadvantages

- More levels = more processing and storage.
- Segmentation/geometry errors propagate to relational reasoning.
- Not every application needs all four levels.

### Applications

- Robotics scene interpretation, medical diagnosis (lesion geometry), GIS, traffic monitoring.

### Comparison

| Level | Data form | Knowledge content | Abstraction |
|-------|-----------|-------------------|-------------|
| Iconic | Numeric matrix | None (raw) | Lowest |
| Segmented | Region partition | "These pixels belong together" | Low |
| Geometric | Shape primitives | Size, position, shape | Medium |
| Relational | Tables of relations | Meaning, object relations | Highest |

### Important Exam Points

- Four levels: iconic → segmented → geometric → relational.
- Iconic image = original integer matrix of brightness.
- Segmented image = parts grouped by probable object membership.
- Geometric = knowledge of 2D/3D shapes.
- Relational models = efficient high-level data handling.
- Information flow may be bi-directional; some levels may be skipped.

### Conclusion

Images are best processed through four representation levels, ascending from raw pixel data to symbolic relations. This hierarchy organizes the complete path from a digital image to a machine-usable model of the world.

---

## 4. Digital Image Properties

### Introduction

A digital image is more than a matrix of numbers — it has metric and topological properties used heavily in image analysis. Properties like distance, adjacency, connectivity, regions, boundaries, edges, convexity, and topology underpin segmentation, shape analysis, and object description.

### Definition

- **Distance metric D**: any function satisfying D(p,q) ≥ 0; D(p,q)=0 iff p=q; D(p,q)=D(q,p); D(p,r) ≤ D(p,q)+D(q,r).
- **P-neighbors / connectivity**: 4-neighbors (D4 = 1), 8-neighbors (D8 = 1).
- **Region**: a connected set of pixels (a path exists between any two pixels through neighbors of the set).
- **Edge**: local vector (magnitude + direction) of intensity change.
- **Convex region**, **convex hull**, **topological properties** (components, holes, lakes, bays).

### Core Concept

| Property | Definition |
|----------|------------|
| D4 (city block / L1 / Manhattan) | \|i−h\| + \|j−k\| |
| D8 (chessboard) | max(\|i−h\|, \|j−k\|) |
| De (Euclidean) | √((i−h)² + (j−k)²) |
| D4-neighbor | D4(p,q) = 1 |
| D8-neighbor | D8(p,q) = 1 |
| Region | contiguous set of pixels |
| Background | complement part touching image border |
| Holes | complement parts fully enclosed by a region |
| Simple contiguous region | no holes |
| Edge | gradient-based local intensity change |
| Convex region | any segment joining two interior points lies inside |
| Convex hull | smallest convex region containing the object |
| Deficit of convexity | hull minus object = lakes + bays |

### Architecture/Fields

- Metric properties: distance functions, adjacency, connectivity.
- Set-theoretic properties: regions, holes, background, contiguity.
- Local differential property: edges (gradient of f).
- Geometric/topological: convexity, convex hull, topology (no distance needed).

### Working

- Connectivity defined via paths of neighbors in a set of pixels.
- Complement of all regions splits into background (touching border) and holes (enclosed).
- Edge at pixel: gradient ∇f; edge direction ⊥ gradient direction (gradient points to fastest intensity growth).
- Convexity check: test if all pairwise segments stay inside the region.
- Topological description: object + holes (lakes) + bays + background, no metric needed.

### Algorithm

```
Distance between p=(i,j), q=(h,k):
  D4 = |i-h| + |j-k|
  D8 = max(|i-h|, |j-k|)
  De = sqrt((i-h)^2 + (j-k)^2)

Region test:
  for pixel pairs: if connected via 4/8-neighbor path -> same region
Background = complement pixels contiguous with image border
Holes      = remaining complement pixels
Edge       = gradient magnitude/direction at pixel neighborhood
Convex hull= smallest convex set covering the object region
```

### Workflow Diagram

```
Digital image matrix
   │
   ├─► distance metrics (D4, D8, De) ──► adjacency (4/8 neighbors)
   │
   ├─► connectivity ──► regions (contiguous sets)
   │                       │
   │                       ├─► simple (no holes) / multiple (holes)
   │                       ├─► boundary (inner/outer border)
   │                       └─► convex / non-convex, convex hull
   │
   ├─► local intensity change ──► edges (gradient, crack edges)
   │
   └─► topology: object, lakes, bays, background
```

### Example

For two pixels p=(1,1), q=(3,4): D4 = |1−3|+|1−4| = 5; D8 = max(2,3) = 3; De = √(4+9) ≈ 3.61. A letter 'R' object is non-convex; its rubber-band convex hull contains deficit areas split into lakes (enclosed) and bays (open to border).

### Advantages

- D4/D8 are cheap (no square root) — good for digital grids.
- Connectivity defines objects rigorously.
- Topological descriptors are rotation/scale tolerant.

### Disadvantages

- Euclidean distance is costly (square root) and non-integer.
- Convexity/topology require careful boundary handling.
- Region properties depend on the chosen neighbor relation (4 vs. 8).

### Applications

- Segmentation, object counting, shape matching, crack detection, hole filling, contour following.

### Comparison

| Metric | Formula | Name | Moving rule | Property |
|--------|---------|------|-------------|----------|
| D4 | \|i−h\| + \|j−k\| | City block / L1 / Manhattan | horizontal+vertical | integer, cheap |
| D8 | max(\|i−h\|, \|j−k\|) | Chessboard | +diagonal | integer, cheap |
| De | √((i−h)² + (j−k)²) | Euclidean / L2 | straight line | real-valued, intuitive |

| Property | Convex | Non-convex |
|----------|--------|------------|
| Line segment between any two points | inside region | may leave region |
| Example | disk, rectangle | letter 'R', crescent |
| Deficit of convexity | zero | lakes + bays |

### Important Exam Points

- Three metric conditions: non-negativity+identity, symmetry, triangle inequality.
- D4 = "city block/Manhattan/L1"; D8 = "chessboard"; De = Euclidean (L2).
- 4-neighbors ⇔ D4=1; 8-neighbors ⇔ D8=1.
- Region = contiguous set of pixels; path via neighbors.
- Complement: background (touches border) + holes (enclosed).
- Simple contiguous region = no holes; its complement is contiguous.
- Edge: vector with magnitude+direction; edge direction ⊥ gradient direction.
- Inner border vs outer border definitions.
- Convex region: all internal segments lie inside; convex hull = rubber-band shape.
- Deficit of convexity = lakes (enclosed) + bays (open to hull border).
- Topological properties do not use distance.

### Conclusion

Distance metrics, connectivity, and topology are the mathematical foundation of digital image property analysis. Euclidean, D4, and D8 metrics quantify pixel relations; regions, holes, edges, convexity, and convex-hull deficits describe object structure for further recognition tasks.

---

## 5. Computer Vision

### Introduction

Computer vision is the discipline that enables machines to interpret the world as humans do through sight. Modern CV systems increasingly use deep learning instead of purely statistical methods, retaining information across analyses to improve over time.

### Definition

**Computer vision** is a field of AI in which a sensing and interpreting device provides requested information based on its analysis of an image. It designs intermediate representations and algorithms that establish and maintain relations between entities within and between abstraction layers.

### Core Concept

- Goal: give computers human-like understanding of visual input.
- Deep learning CV = neural networks; accuracy grows with use (retained information).
- Classic difficulties: 3D→2D information loss, limited interpretation, noise, huge data, complex image-formation physics, missing global context ("keyhole vision").

### Architecture/Fields

| Component | Role |
|-----------|------|
| Sensing device (camera, sensor) | Captures scene as image |
| Digitization & pre-processing | Matrix form, noise removal |
| Feature/edge/segmentation stage | Extract meaningful parts |
| Model matching | Compare to world model |
| Interpreting/output | Answers the requested query |
| Deep learning layer (modern) | CNN-based feature learning and classification |

### Working

1. Sensor captures a 2D projection of the 3D scene.
2. Image digitized → matrix.
3. Low-level processing: denoise, enhance, extract edges.
4. Segmentation into objects.
5. Description, classification, model matching (high-level).
6. Interpretation; feedback may refine lower levels.

### Algorithm

```
1: acquire image via sensor
2: digitize, normalize brightness
3: filter noise, enhance edges
4: segment into regions/objects
5: compute features (shape, texture, size)
6: match features with stored models (or CNN inference)
7: produce decision/interpretation
8: iterate with feedback for refinement
```

### Workflow Diagram

```
Real 3D scene
    │
    ▼
 [SENSOR] camera/light sensor
    │
    ▼
 Digitized image matrix
    │
    ▼
 Pre-processing ──► Feature extraction ──► Segmentation
    │
    ▼
 Classification / model matching (statistical or deep learning)
    │
    ▼
 Interpretation & decision (output to user/system)
```

### Example

Self-driving car: camera images → deep network detects pedestrians, lane lines, traffic signs → planner navigates and avoids obstacles.

### Advantages

- Automates visual inspection and decision-making.
- Deep learning improves with more data/use.
- Works in hazardous or repetitive environments.

### Disadvantages

- 3D→2D information loss.
- Sensitive to noise, illumination, occlusion.
- Very high computational/data demands; local view vs global context problem.

### Applications

1. Facial recognition — identifying individuals.
2. Self-driving cars — navigation and obstacle avoidance.
3. Robotic automation — decisions from visual input.
4. Medical anomaly detection — improved diagnosis.
5. Sports performance analysis — tracking athlete movement.
6. Manufacturing fault detection — product defect identification.
7. Agricultural monitoring — crops, livestock, weather.

### Comparison

| Aspect | Traditional (statistical) CV | Deep-learning CV |
|--------|------------------------------|------------------|
| Method | Hand-crafted features + statistics | Neural networks (CNN) |
| Accuracy with more data | Plateaus | Improves (retains information) |
| Feature design | Manual | Learned automatically |
| Interpretability | Higher | Lower (black box) |
| Typical use | Classical segmentation, model matching | Recognition, detection, segmentation at scale |

### Important Exam Points

- CV = sensing + interpreting device that answers queries from image analysis.
- Modern CV shifting from statistical methods to **deep learning** (neural networks).
- Deep learning retains information between images → improves with use.
- Why difficult: (1) 3D→2D information loss, (2) limited interpretation ability, (3) noise in every measurement, (4) too much data (real-time hard), (5) brightness from complex physics, (6) local keyhole view vs global context.
- Brightness depends on reflectance, illumination, surface orientation — separating them is ill-posed.
- CV reduces image content to information relevant for the application domain.

### Conclusion

Computer vision turns images into actionable interpretation through layered sensing, processing, and model matching. Its main hurdles — information loss in projection, noise, data volume, and missing global context — drive current research into deep-learning-based, data-rich systems.

---

## 6. Traditional Image Data Structures

### Introduction

Data organization strongly affects algorithm simplicity and efficiency. Traditional image data structures — matrices, chains, graphs, object-property lists, and relational databases — are the basis both for direct image representation and for more complex hierarchical methods.

### Definition

- **Matrix**: 2D array of brightness values, the standard low-level representation.
- **Chain**: sequence of primitive symbols describing borders (e.g., chain codes, run-length coding).
- **Graph**: G = (V, E), nodes and arcs; region adjacency graphs etc.
- **Object-property list**: per-object attributes.
- **Relational database**: tables of relations between semantically important objects.

### Core Concept

| Structure | Describes | Typical use |
|-----------|-----------|-------------|
| Matrix | Full image brightness | Low-level processing, device output |
| Chain code | Object boundary as unit-length steps | Shape description |
| Run-length coding | Object row runs as (row, start, end) lists | Compact binary storage |
| Graph (region adjacency) | Regions + neighborhood arcs | Segmented-image topology |
| Object-property list | Object attributes (area, perimeter) | Object description |
| Relational DB | Relations between objects | High-level reasoning |

### Architecture/Fields

- Matrix is the fundamental numeric container (also base for hierarchical pyramids).
- Chains suit sequential border/line data.
- Topological graphs capture element relations.
- Relational structures concentrate semantic relations in tables.

### Working

- Matrix: access via row/column indices; special forms: binary matrices, multispectral band matrices, multi-resolution matrix sets.
- Chain codes: reference pixel + sequence of pre-defined unit directions.
- Run-length coding: for each row, list of (run start, run end).
- Graph: nodes = regions; arcs = adjacency; weights may encode costs.
- Relational tables: rows = records, columns = attributes of relations between segmented objects.

### Algorithm

```
Matrix access:  value = f(row, col)
Chain code:     start at reference pixel, follow border,
                emit direction symbol (0..7) per step
Run-length:     for each row:
                   emit (rowNo, runStart, runEnd) pairs
Region adjacency graph:
  label regions in segmented matrix -> nodes
  neighboring labels -> arcs
```

### Workflow Diagram

```
Segmented image
   │
   ├─► Matrix (raw labels per pixel)
   │
   ├─► Chain codes        (boundary as symbol sequence)
   ├─► Run-length coding  ((row)(start,end)(...))
   │
   ├─► Region adjacency graph (nodes=regions, arcs=links)
   │
   └─► Object-property list / relational DB (tables)
```

### Example

Run-length code ((1 1 14)(2 14)(5 2 35 5)) means: row 1 has object at columns 1–4; row 2 at columns 1–4; row 5 at columns 2–3 and 5–5. A letter 'R' border can be encoded as a chain of direction symbols starting from a reference pixel.

### Advantages

- Matrices: simple, general, device-native.
- Chains/RLE: compact for boundaries and sparse objects.
- Graphs: explicit topology.
- Relational DBs: efficient high-level abstraction.

### Disadvantages

- Matrices: large memory; no built-in semantics.
- Chains: not easy to compute directly; reference-dependent.
- Graphs: construction cost; weighted versions more complex.
- Relational: requires segmentation first.

### Applications

- Image storage (matrix), contour following (chains), OCR/shape analysis, GIS segmentation analysis (region graphs), object databases.

### Comparison

| Structure | Granularity | Content | Strength | Weakness |
|-----------|-------------|---------|----------|----------|
| Matrix | Pixel | Brightness values | Complete, simple | Bulky, low-level |
| Chain / chain code | Border element | Direction symbols | Compact boundary | Sequential access |
| Run-length code | Row run | (start,end) pairs | Compact on sparse | Row-dependent |
| Graph | Region | Nodes + arcs | Topology explicit | Construction overhead |
| Object-property list | Object | Attributes | Direct description | Needs prior segmentation |
| Relational DB | Scene | Relation tables | High abstraction | Setup complexity |

### Important Exam Points

- Matrix is the most common low-level structure; direct output of capturing devices.
- Binary image = matrix of 0/1; multispectral = multiple band matrices; pyramids = matrices of different resolutions.
- Chain code: reference pixel + sequence of pre-defined unit-length orientations.
- Run-length coding: list of lists; representative element per row with (row no, run start, run end).
- Graph G=(V,E), degree of node = number of incident arcs; weighted graph has values on nodes/arcs.
- Region adjacency graph: nodes = regions, arcs = common border; built from region map (label matrix).
- Relational DB records relations between semantically important objects as tables.
- Integral image: ii(i,j) = sum of all pixels above and left of (i,j); rectangle sum via 4 references: D = ii(δ)+ii(α)−(ii(β)+ii(γ)); computed in one pass; used for fast rectangle features, Viola–Jones detection.

### Conclusion

Traditional structures form a progression from raw matrices to chains, graphs, and relational tables. Choice of structure determines processing efficiency; integral images give O(1) rectangle sums, chains and RLE compress boundaries, and graphs/relational models capture topology and semantics.

---

## 7. Hierarchical Image Data Structures

### Introduction

Computer vision is computationally expensive because of data volume. Hierarchical data structures — pyramids and quadtrees — organize images at multiple resolutions so algorithms can work coarse-to-fine, reducing cost.

### Definition

- **Pyramid**: stack of image versions at decreasing resolutions. Two kinds: **M-pyramid** (matrix pyramid) and **T-pyramid** (tree pyramid).
- **Quadtree**: tree where every internal node has 4 children (NW, NE, SW, SE), but homogeneous subregions are not subdivided.
- **Integral image** (related acceleration structure): cumulative-sum matrix for fast rectangle sums.

### Core Concept

| Structure | Construction | Balanced? | Content adaptive? |
|-----------|--------------|-----------|-------------------|
| M-pyramid | Sequence M_L … M_0, each a 2× reduction | Regular | No |
| T-pyramid | Tree with nodes (k,i,j), parent map F(k,i,j)=(k−1,⌊i/2⌋,⌊j/2⌋) | Balanced | No |
| Quadtree | 4-way split, prune equal-valued children | Unbalanced | Yes |
| Regular pyramid (2×2/4, 2×2/2, 3×3/2 …) | Window/reduction factor | Regular | No |

### Architecture/Fields

- T-pyramid nodes: p=(k,i,j), level k∈[0,L], i,j∈[0,2^k−1]; value function V maps nodes to brightness levels {0..255}; leaves = original pixels at level L; node value = mean or coarse sample of children.
- Quadtree children labeled NW, NE, SW, SE; same-value siblings collapsed into parent.
- Regular pyramids characterized by (reduction window)/(reduction factor λ), λ∈[?], e.g. 2×2/4, overlap pyramid 2×2/2, Laplacian pyramid for compression.

### Working

- M-pyramid: M_{i-1} derived from M_i by half-resolution reduction; work conveniently with sizes of powers of 2; M_0 = 1 pixel.
- T-pyramid: each node has 4 children except leaves; parent address computable from regularity.
- Memory for M-pyramid total pixels ≈ (4/3) N² for N×N original (sum of geometric series).
- Quadtree: split quadrants recursively until each block homogeneous (e.g., equal brightness); then stop — saves space for large uniform regions.

### Algorithm

```
Build M-pyramid:
  M_L = original image
  for k = L .. 1:
      M_{k-1} = reduce(M_k)   // halve each dimension

Build T-pyramid:
  leaves = pixels at level L
  for each parent node p at level k-1:
      V(p) = mean(V of its 4 children)   // or coarse sample

Build quadtree(region R):
  if R homogeneous: make leaf
  else split R into NW, NE, SW, SE and recurse

Rectangle sum via integral image:
  ii(i,j) = sum_{u<=i, v<=j} f(u,v)
  rectSum = ii(δ) + ii(α) - ii(β) - ii(γ)
```

### Workflow Diagram

```
Original image (finest, level L)
        │ reduce by 2x2 window
        ▼
   Coarser level L-1 ──────────────► node (k-1, i/2, j/2)
        │
        ▼
   ... down to level 0: single root pixel

Vision task: coarse search at low level
             └─► refine at higher resolution (focus of attention)

Quadtree:
[whole image]
   ├─ NW ─┬─ split if mixed …
   ├─ NE ─┤ leaf if uniform
   ├─ SW ─┤
   └─ SE ─┘
```

### Example

16×16 binary image in a quadtree: if the top-left 8×8 quadrant is all white, it becomes a single leaf instead of 64 nodes. A T-pyramid of a 256×256 image stores 256² + 128² + … + 1 pixels — geometric series summing to ≈ 349,525 ≈ (4/3)·256².

### Advantages

- Coarse-to-fine search reduces computation.
- M/T-pyramids align with parallel processor arrays.
- Quadtrees compress homogeneous areas; simple algorithms for area, sum, moments, and image addition.
- Laplacian/overlap pyramids support compact coding.

### Disadvantages

- Pyramids/quadtrees depend on object position, orientation, and relative size.
- Balanced T-pyramids waste space on uniform areas; unbalanced quadtrees need extra bookkeeping.
- Irregular pyramids (from region adjacency graph contractions) complicate access.

### Applications

- Object detection (Viola–Jones uses integral images), multi-scale template matching, image coding/compression, GIS (quadtrees/octrees), texture analysis, motion estimation.

### Comparison

| Aspect | M-pyramid | T-pyramid | Quadtree |
|--------|-----------|-----------|----------|
| Structure | Matrix sequence | Balanced tree | Unbalanced tree |
| Subdivision rule | Fixed 2× reduction each level | Fixed: every node 4 children | Split only heterogeneous nodes |
| Adaptivity to content | No | No | Yes |
| Balance | — | Balanced | Unbalanced |
| Best for | Simultaneous multi-resolution use | Tree traversals, parent-child mapping | Homogeneous regions, GIS |
| Node values | Matrix elements | V: mean or sample of children | Leaf blocks (uniform) |

### Important Exam Points

- M-pyramid: M_L = original; M_{i-1} from M_i by half resolution; M_0 = 1 pixel; work with sizes = powers of 2.
- T-pyramid: nodes p=(k,i,j), k∈[0,L]; parent map F(k,i,j)=(k−1,⌊i/2⌋,⌊j/2⌋); value V ∈ Z (e.g., {0..255}); V(leaf)=pixel brightness; others = mean or coarse sample.
- Every T-pyramid node has 4 children except leaves.
- Total memory ≈ (4/3)N² (geometric series).
- Quadtree: NW, NE, SW, SE; homogeneous parent ⇒ don't store children; unbalanced; same leaf-value merging.
- Quadtrees: easy image addition, area, statistical moments; used heavily in GIS (+ octree 3D).
- Regular pyramids: (window)/(reduction factor λ); 2×2/4 = standard "image pyramid"; 2×2/2 = overlap pyramid; 3×3/2 etc.
- Laplacian pyramid: level difference = current level minus expanded lower level; values ≈ 0 in low-contrast regions ⇒ good for compression.
- Irregular pyramids derive from contractions of graph representations (e.g., region adjacency graphs).
- Integral image: ii(i,j)= Σ_{u≤i,v≤j} f(u,v); rectangle sum with 4 refs; enables fast multi-scale rectangle features.

### Conclusion

Hierarchical structures (pyramids, quadtrees) and integral images trade memory for speed: they enable multi-resolution processing, coarse-to-fine search, efficient feature computation, and compact storage. Bình thường: M/T-pyramids are regular and content-independent; quadtrees adapt to content but are position/size sensitive.

---

## 8. Mathematical Representation of Images

### Introduction

Mathematical models describe images precisely. Depending on domain and range, image functions are continuous, discrete, or digital. A monochrome image needs a scalar function; color images use vector functions with component bands.

### Definition

- **Continuous image function**: f(x, y) with continuous domain and range.
- **Discrete function**: domain is discrete (grid points), range may still be continuous.
- **Digital function**: both domain and range are discrete — this is what computers use.
- **Monochromatic image**: values of a single color component; grayscale = shades of gray.
- **Color image**: vector function with three component channels (e.g., R, G, B).

### Core Concept

- Static monochrome image: f(x, y) of two plane coordinates.
- Time-varying: f(x, y, t).
- Function value = brightness (also temperature, pressure, depth, etc.).
- Domain R = {(x,y): 1 ≤ x ≤ x_m, 1 ≤ y ≤ y_n}; value = 0 outside R.
- Brightness range bounded: lowest = black, highest = white; in-between = gray levels.
- Color image: f(x,y) = [f_R, f_G, f_B]^T, a vector function over 3 channels.

### Architecture/Fields

| Type | Domain | Range | Example |
|------|--------|-------|---------|
| Continuous | Continuous | Continuous | f(x,y) on the sensor |
| Discrete | Discrete | Continuous | Sampled f(jΔx, kΔy) before quantization |
| Digital | Discrete | Discrete (integer) | f[i,j] ∈ {0..255} |

| Image type | Function form | Components |
|------------|---------------|------------|
| Monochromatic/grayscale | scalar f(x,y) | one intensity channel |
| Color | vector f(x,y) ∈ R³ | R, G, B (or XYZ, HSV…) |
| Multispectral | multiple scalar matrices | one per spectral band |

### Working

- Capture: sensor integrates scene radiance into brightness f(x,y).
- Sample: restrict (x,y) to grid indices.
- Quantize: round brightness to integer levels → digital image function.
- Color: capture three bands separately; represent as 3 matrices or 3-channel tensor.

### Algorithm

```
1: scene radiance -> sensor response
2: sample at grid: f_s(jΔx, kΔy)
3: quantize: f[i][j] = round(f_s) to K=2^b levels
4: monochrome: store single matrix
5: color: store three matrices (R, G, B) or vector f(x,y)
```

### Workflow Diagram

```
Real scene (3D, light physics)
      │
      ▼
Image on sensor / retina: f_cont(x, y)   (continuous function)
      │
      ▼
After sampling: f_s(jΔx, kΔy)            (discrete function)
      │
      ▼
After quantization: f[i][j]              (digital function, matrix)
      │
      ├── monochrome: one matrix
      └── color: f(x,y) = (fR, fG, fB), three matrices
```

### Example

A grayscale 8-bit image is f[i][j] with f ∈ {0,…,255}, domain R={(i,j): 1≤i≤M, 1≤j≤N}. An RGB color image at the same resolution is 3 such matrices; a video adds a time index f(x, y, t).

### Advantages

- Continuous models support calculus (gradients, filters, transforms).
- Discrete/digital models suit computer storage and matrix algebra.
- Vector (multi-channel) models naturally encode color and multispectral data.

### Disadvantages

- Continuous→digital conversion loses information.
- Range/domain limits (0 outside R) complicate border handling.
- Brightness conflates reflectance, illumination, geometry — needs care in interpretation.

### Applications

- Filtering, restoration, compression, feature extraction, color processing, remote sensing (multispectral).

### Comparison

| Function type | Domain | Codomain/Range | Image value meaning |
|---------------|--------|----------------|---------------------|
| Continuous f(x,y) | ℝ² (region in plane) | ℝ (continuous) | Ideal brightness |
| Discrete f_s(jΔx,kΔy) | Grid points | ℝ | Sampled brightness |
| Digital f[i][j] | ℕ² (indices) | {0,…,2^b−1} | Quantized gray level |

| Image class | Mathematical form | Channels | Use |
|-------------|-------------------|----------|-----|
| Monochromatic | scalar f(x,y) | 1 | intensity/brightness analysis |
| Grayscale | scalar f(x,y) | 1 | standard digital imaging |
| Color | vector f(x,y) = (fR,fG,fB) | 3 | photography, vision |
| Multispectral | set of scalars per band | many | remote sensing, industry |

### Important Exam Points

- Continuous: continuous domain AND range; Discrete: discrete domain; Digital: discrete domain AND range.
- Monochrome image: one color / shades of one color; grayscale (digital) vs black-and-white (analog).
- Monochrome needs scalar f(x,y); color needs vector function with 3 components.
- f(x,y,t) adds time; value corresponds to brightness (also temperature, pressure, distance).
- Domain R = {(x,y): 1≤x≤x_m, 1≤y≤y_n}; f=0 outside.
- Lowest brightness value = black, highest = white; intermediate = gray levels.
- Image quality grows with spatial, spectral, radiometric, and time resolution.
- Digitization: sampling gives matrix with M rows, N columns; quantization splits range into K intervals.

### Conclusion

Images are modeled as functions f(x,y) (or f(x,y,t)) of type continuous, discrete, or digital. Monochrome images use scalar functions; color uses vector functions of three components. Computers work with the digital form — integer matrices over a bounded domain — which is the basis of all digital image processing.

---

## 9. Perspective Projection of a 3D Scene onto a 2D Image Plane (Pin-hole Camera Model)

### Introduction

A 2D image is produced by projecting a 3D scene onto the sensor plane. The simplest mathematical model is the **pin-hole camera**, which explains both the image geometry and the information lost in projection.

### Definition

The pin-hole camera model is a **perspective projection** of 3D points P = (X, Y, Z) onto a 2D image plane through a pinhole (optical center), with focal length f — the distance from pinhole to image plane.

### Core Concept

- 3D point X=(x,y,z) projects to image point u=(u,v).
- Similar triangles give:

```
u = f · x / z        v = f · y / z
```

- Perspective projection is non-linear and **not one-to-one** ⇒ information loss.
- Orthographic (parallel) projection is the limit as f → ∞ (far objects), approximating perspective projection by a linear map.
- Only brightness per pixel remains in the intensity image; separating reflectance, illumination, and orientation from it is ill-posed.

### Architecture/Fields

| Element | Meaning |
|---------|---------|
| Pinhole / optical center | projection center O |
| Image plane | plane containing projected image |
| Focal length f | pinhole-to-image-plane distance (analogous to lens focal length) |
| 3D point (x,y,z) | scene point coordinates |
| 2D point (u,v) | projected coordinates on image plane |
| Orthographic projection | parallel projection, limit f → ∞ |

### Working

1. Light from scene point X travels in a straight line through the pinhole.
2. The ray intersects the image plane at u.
3. By similar triangles: u/f = x/z, v/f = y/z.
4. The image plane is often reflected about the XY plane to avoid a mirrored image with negative coordinates.

### Algorithm

```
Given scene point (x, y, z) and focal length f:
    u = f * x / z
    v = f * y / z
    record brightness at pixel (u, v)
For camera model inversion (partial):
    ray direction = (u/f, v/f, 1)   // depth z remains unknown
```

### Workflow Diagram

```
        3D scene point X=(x,y,z)
                 │
                 │ straight ray
                 ▼
        ┌────────╳────────┐   ◄── pinhole O, focal length f
        │        │        │
        │   image plane   │
        │        u=(u,v)  │   where ray crosses plane:
        └─────────────────┘   u = f·x/z, v = f·y/z

 f → ∞  ⇒  parallel (orthographic) projection (linear approximation)
```

### Example

A point at (x, y, z) = (2, 4, 8) with f = 2 projects to u = 2·2/8 = 0.5, v = 2·4/8 = 1.0 on the image plane.

### Advantages

- Simple, widely used idealized model.
- Explains why farther objects appear smaller (x,y scaled by f/z).
- Basis for more advanced camera calibration models.

### Disadvantages

- Non-linear; many 3D points map to the same image point (loss of depth and full geometry).
- Real lenses distort (radial/tangential distortion), not modeled by pinhole.
- Inverse problem (recovering 3D from 2D) is ill-posed.

### Applications

- Camera calibration, photogrammetry, robot navigation, computer graphics, 3D reconstruction, augmented reality.

### Comparison

| Aspect | Perspective projection | Orthographic (parallel) projection |
|--------|------------------------|-------------------------------------|
| Model | Pin-hole camera, finite f | Limit f → ∞ |
| Equations | u = f·x/z, v = f·y/z | u ≈ x, v ≈ y (linear) |
| Linearity | Non-linear | Linear |
| Size vs distance | Distant objects smaller | Size preserved |
| Use | General imaging | Far-away scenes, maps, CAD |
| Information loss | Yes (depth, scale) | Yes (depth only, no scale loss) |

### Important Exam Points

- Pin-hole camera: simplest model of image formation.
- Projection equations from similar triangles: u = f·x/z, v = f·y/z.
- f = distance from pinhole to image plane (focal length).
- Image plane reflected about XY plane to avoid mirrored negative coordinates.
- Perspective projection is not one-to-one ⇒ much information disappears; recovering it is a core CV problem.
- Orthographic projection approximates perspective for f → ∞ (far objects).
- Intensity image gives only per-pixel brightness, depending on reflectance, illumination, orientation — separating them is ill-posed.
- On the retina/sensor the image is intrinsically 2D; the 3D scene is projected onto it.

### Conclusion

The pin-hole model reduces 3D scene to a 2D intensity image via perspective projection (u = f·x/z, v = f·y/z). Because projection is many-to-one, depth and geometry information is lost — motivating the ill-posed inverse problems at the heart of computer vision.

---

## 10. Resolutions of a Digital Image

### Introduction

The perceived and analytical quality of a digital image is governed by four resolution types. Together they determine how faithfully the digital image represents the original continuous scene, and they bound the useful detail that algorithms can extract.

### Definition

- **Spatial resolution**: density of image samples in the image plane (how close neighboring samples are); often pixels per unit length.
- **Spectral resolution**: bandwidth of the light frequencies (wavelengths) captured by the sensor.
- **Radiometric resolution**: number of distinguishable gray levels (brightness levels).
- **Temporal (time) resolution**: interval between successive image captures.

### Core Concept

| Resolution type | Quantifies | Increase by | Typical unit |
|-----------------|-----------|-------------|--------------|
| Spatial | Sampling density in x,y | Finer Δx, Δy (larger M, N) | pixels/mm, dpi |
| Spectral | Light-frequency bandwidth per band | More/narrower spectral bands | nm bandwidth, bands |
| Radiometric | Brightness quantization levels K | More bits b: K = 2^b | bits per pixel |
| Temporal | Sampling interval in time | Shorter interval between frames | frames/s, s |

### Architecture/Fields

- Spatial resolution ↔ sampling stage of digitization.
- Radiometric resolution ↔ quantization stage.
- Spectral resolution ↔ sensor band design.
- Temporal resolution ↔ frame rate / acquisition frequency.

### Working

- Spatial: sample spacing Δx, Δy sets the finest detectable spatial detail.
- Radiometric: b bits ⇒ K = 2^b gray levels; more levels ⇒ smoother shading, less false contouring.
- Spectral: each band captures a wavelength interval; multispectral images have one matrix per band.
- Temporal: successive frames separated by Δt; smaller Δt resolves faster motion.

### Algorithm

```
Assess image resolution:
  spatial:    samples per unit length = 1/Δx, 1/Δy
  radiometric: bits b -> gray levels K = 2^b
  spectral:   number of bands × bandwidth of each band
  temporal:   frame interval Δt or frame rate 1/Δt
```

### Workflow Diagram

```
Continuous scene over space and time
      │
      ├─► spatial sampling (Δx, Δy) ─► spatial resolution
      ├─► spectral capture (bands)   ─► spectral resolution
      ├─► intensity quantization     ─► radiometric resolution (K = 2^b)
      └─► time sampling (Δt)         ─► temporal resolution
                     │
                     ▼
        Digital image sequence quality
        increases with all four resolutions
```

### Example

A satellite image with 30 m/pixel spatial resolution has low spatial detail; the same sensor at 5 m/pixel is high. Radiometric: 8-bit (256 levels) vs 12-bit (4096 levels) — 12-bit reveals subtle intensity differences. Temporal: a 30 fps video captures motion at 1/30 s intervals; 960 fps for slow-motion. Spectral: Landsat bands vs. hyperspectral hundreds of bands.

### Advantages

- Higher resolution ⇒ more detail, better analysis.
- Each dimension can be tuned independently to application needs.
- Spatial/radiometric/temporal trade-offs guide sensor design.

### Disadvantages

- Higher resolution ⇒ more data, storage, computation.
- Diminishing returns: spatial resolution beyond the human eye's acuity (~0.16 mm at 250 mm viewing) is wasted for visual display.
- Higher frame rates reduce light per frame ⇒ more noise.

### Applications

- Medical imaging (high radiometric/spectral), remote sensing (spatial+temporal monitoring), video analysis (high temporal), surveillance, microscopy.

### Comparison

| Resolution | Aspect discretized | Controlled by | Effect of too low |
|------------|--------------------|---------------|-------------------|
| Spatial | Space (x, y) | Sampling distance Δx, Δy (M, N) | Blurring, aliasing, lost detail |
| Spectral | Light frequency λ | Sensor bandwidth per band | Poor color/material discrimination |
| Radiometric | Brightness | Quantization bits b (K = 2^b) | False contours, banding |
| Temporal | Time t | Frame interval Δt | Motion blur, missed fast events |

### Important Exam Points

- Quality of a digital image grows proportionally with spatial, spectral, radiometric, and time resolution.
- Spatial resolution = proximity of image samples in the image plane.
- Spectral resolution = bandwidth of light frequencies captured.
- Radiometric resolution = number of distinguishable gray levels.
- Time resolution = interval between successive captures.
- Radiometric levels K = 2^b for b-bit quantization.
- Human eye limits useful spatial resolution (no benefit beyond ~0.16 mm at 250 mm, ~500 lux).
- Sampling → spatial; quantization → radiometric.

### Conclusion

Four resolutions — spatial, spectral, radiometric, and temporal — jointly define digital image quality. Improving each increases fidelity to the original scene, but at the cost of more data and processing; the optimal choice depends on the analysis task and the limits of human perception.



 opencode -s ses_eee062607ffeg6DVUXL4wxAHsJ
this is me to me reference for context on the precisely opencode``
