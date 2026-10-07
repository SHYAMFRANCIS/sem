# CCS349 Image and Video Analytics — Unit 3 Study Material

> Exam-oriented notes for Unit 3: Object Detection Using Machine Learning (traditional ML vs DL approaches, sliding window, bounding boxes, IoU, NMS, anchor boxes, R-CNN family, YOLO, SSD, loss functions, and comparisons).

## Contents

1. [What is Object Detection?](#1-what-is-object-detection)
2. [Object Detection Methods](#2-object-detection-methods)
3. [Deep Learning Framework for Object Detection](#3-deep-learning-framework-for-object-detection)
4. [Sliding Window Approach](#4-sliding-window-approach)
5. [Bounding Box Approach](#5-bounding-box-approach)
6. [Intersection over Union (IoU)](#6-intersection-over-union-iou)
7. [Non-Maximum Suppression (NMS)](#7-non-maximum-suppression-nms)
8. [Anchor Boxes](#8-anchor-boxes)
9. [R-CNN (Region-based CNN)](#9-r-cnn-region-based-cnn)
10. [Fast R-CNN](#10-fast-r-cnn)
11. [Faster R-CNN](#11-faster-r-cnn)
12. [Mask R-CNN](#12-mask-r-cnn)
13. [YOLO — You Only Look Once](#13-yolo--you-only-look-once)
14. [SSD — Single Shot MultiBox Detector](#14-ssd--single-shot-multibox-detector)
15. [Comparison: R-CNN vs Fast R-CNN vs Faster R-CNN vs YOLO vs SSD](#15-comparison-r-cnn-vs-fast-r-cnn-vs-faster-r-cnn-vs-yolo-vs-ssd)
16. [Important 15-Mark Question Priorities](#16-important-15-mark-question-priorities)

---

## 1. What is Object Detection?

### Introduction

Humans can quickly identify objects and their positions in an image — whether it is an apple, a car, or a human — from any angle and even when the object gets smaller or bigger. The goal of object detection is to **replicate this decision-making intelligence using Machine Learning and Deep Learning**. Object detection is a highly researched area where organizations and researchers spend huge time and resources.

### Definition

- **Object detection** finds objects within an image or video.
- **Object classification** determines which specific objects are within an image or video; it labels these objects.
- **Object localization** specifically tracks where objects are located in an image or video; it determines the position of any object within a piece of visual content.

### Core Concept

- **Image Classification:** Labels the image as a whole — e.g. "a Vacuum Cleaner" or "not" (first image of Figure 5-1).
- **Image Localization:** Dual responsibility — classify the image **and** draw a bounding box around the object (second image of Figure 5-1).
- **Object Detection:** Scales this to **multiple objects in the same image**, even multiple objects of different categories. Example: a solution trained to detect cars must detect each car on a busy road and draw bounding boxes around each one.

```
Classification    -> "This is a vacuum cleaner"
Localization      -> "Vacuum cleaner, located here"   (class label + bounding box)
Detection         -> "Vacuum cleaner here, car there, person there" (all objects + boxes)
```

### Architecture/Fields

| Task | Classify | Locate (bounding box) | Multiple objects |
|------|:---:|:---:|:---:|
| Image Classification | ✔ | ✘ | ✘ |
| Image Localization | ✔ | ✔ (single) | ✘ |
| Object Detection | ✔ | ✔ | ✔ |

### Example

Figure 5-1: In the first image we simply classify "vacuum cleaner"; in the second image we draw a box around it — that is localization. On a busy road with many cars, detection must find and box **each** car.

### Applications

Applications of object classification and detection:

1. Facial Recognition
2. Cancer Detection
3. Other vehicles
4. Pedestrians
5. Cyclists
6. Traffic signals
7. Lane markings
8. Construction

### Use Cases of Object Detection

1. **Autonomous driving:** key intelligence — detects cars, pedestrians, the background, motorbikes, etc., to improve road safety.
2. **Security and monitoring:** detecting objects in the hands of people; surveillance systems become more intelligent and accurate; crowd control systems more sophisticated with reduced reaction time.
3. **Retail:** detecting objects in a shopping basket for automated transactions — faster process with less manual intervention.
4. **Manufacturing/mechanical testing:** detecting contaminating objects on products on production lines to protect product quality.
5. **Medical:** identification of diseases by analyzing images of a body part for faster treatment.

### Conclusion

Object detection = classification + localization scaled to many objects. It is one of the most powerful and widely envisioned capabilities of Machine Learning and Deep Learning, with new progress made every day.

---

## 2. Object Detection Methods

### Introduction

Object detection can be performed using both **Machine Learning** and **Deep Learning**. Traditional ML solutions dominated earlier; Deep Learning architectures are now commonly used.

### Definition

Object detection methods are the techniques used to locate and classify objects in an image or video, ranging from classical feature-engineered ML pipelines to end-to-end Deep Learning networks.

### Core Concept — Traditional Machine Learning Solutions

1. **Image segmentation using simple attributes** like shape, size, and color of an object.
2. **Aggregated Channel Feature (ACF):** a variation of channel features. Unlike channel features, ACF **does not calculate the rectangular sums** at various locations or scales; instead it **extracts features directly as pixel values**.
3. **Viola-Jones algorithm:** used for face detection.

Other ML solutions: **RANSAC** (random sample consensus), **Haar feature–based cascade classifier**, **SVM classification using HOG features**, and so on.

### Core Concept — Deep Learning Methods

The following Deep Learning architectures are commonly used for object detection:

| Architecture | One-line summary |
|---|---|
| **R-CNN** (Regions with CNN features) | Combines Regional Proposals (Selective Search, ~2000 regions) with CNN features + SVM; slow (40–50 s/image) |
| **Fast R-CNN** | Passes the whole image through one CNN, applies region proposals on the feature map, uses RoI pooling; ~2 s |
| **Faster R-CNN** | Replaces Selective Search with a Region Proposal Network (RPN); single unified network, ~0.2 s |
| **Mask R-CNN** | Extends Faster R-CNN with a segmentation-mask branch per RoI; uses RoIAlign |
| **YOLO** (You Only Look Once) | Single CNN predicts bounding boxes and class probabilities in one evaluation; extremely fast |
| **SSD** (Single Shot MultiBox Detector) | Single deep network predicting boxes/classes using multiple feature maps at different scales |

Summary: R-CNN, Fast R-CNN, Faster R-CNN are region-based methods that improved in speed and accuracy over time; Mask R-CNN adds segmentation; YOLO and SSD are single-shot detectors ideal for real-time applications. Each is chosen based on speed, accuracy, or segmentation needs.

### Comparison

| Aspect | Traditional ML | Deep Learning |
|---|---|---|
| Features | Hand-crafted (shape, size, color, HOG, Haar, ACF) | Learned automatically by the network |
| Examples | Segmentation by attributes, ACF, Viola-Jones, RANSAC, SVM+HOG | R-CNN, Fast R-CNN, Faster R-CNN, Mask R-CNN, YOLO, SSD |
| Typical use | Face detection (Viola-Jones), classical pipelines | Robust, real-time, general object detection |

### Important Exam Points

- Traditional: segmentation with attributes, ACF (pixel values, no rectangular sums), Viola-Jones (face detection), plus RANSAC, Haar cascade, SVM+HOG.
- DL: R-CNN → Fast R-CNN → Faster R-CNN → Mask R-CNN (region-based); YOLO and SSD (single-shot).

### Conclusion

Traditional ML methods rely on engineered features and struggle with varied objects; Deep Learning methods (R-CNN family, YOLO, SSD) learn features end-to-end and now dominate object detection.

---

## 3. Deep Learning Framework for Object Detection

### Introduction

A Deep Learning framework for object detection is built from a few important components, each addressing a specific problem in locating objects.

### Core Concept — The Five Components

- **Sliding window approach** for object detection
- **Bounding box approach**
- **Intersection over Union (IoU)**
- **Non-max suppression (NMS)**
- **Anchor boxes concept**

### Definition of Each Component

| Component | Role |
|---|---|
| Sliding window approach | Slides a fixed-size rectangular box over the image and classifies each region |
| Bounding box approach | Divides the image into grids and predicts box coordinates (x, y, h, w) + class probabilities per cell |
| Intersection over Union (IoU) | Measures how close the prediction is to the ground truth: IoU = Overlapping region / Combined entire region |
| Non-max suppression (NMS) | Selects the best bounding box out of many overlapping boxes (removes duplicates) |
| Anchor boxes | Predefined boxes of different shapes and sizes used as references for predictions (e.g. in RPN) |

### Working (Why these components are needed)

1. Sliding window is simple but classifies every region → computationally expensive.
2. Bounding box approach replaces window classification with per-grid regression of box parameters.
3. IoU quantifies prediction quality (higher IoU → more accurate detection).
4. NMS removes duplicate lower-confidence detections of the same object.
5. Anchor boxes give the network reference shapes/sizes to predict objects of varying scales and aspect ratios.

### Important Exam Points

- The five components: sliding window, bounding box, IoU, NMS, anchor boxes — a frequently asked 15-mark question.
- IoU = Overlapping region / Combined entire region; higher is better (e.g. 0.85 good, 0.15 poor).

### Conclusion

Together these five components form the Deep Learning framework for object detection: generate candidates (sliding window/anchors), predict boxes (bounding box approach), score them (IoU), and filter duplicates (NMS).

---

## 4. Sliding Window Approach

### Introduction

When we want to detect objects, a very simple approach is: **why not divide the image into regions or specific areas and then classify each one of them?** This approach is the sliding window approach.

### Definition

The sliding window approach uses a **rectangular box of fixed length and width** with a **stride** to move over the entire image. As the name suggests, the box slides through the whole image, and each covered region is classified as containing the object of interest or not.

### Core Concept

- The window is a rectangle of **fixed length and width**.
- It moves with a **stride** across the image — left to right, then vertically.
- For each region cropped by the window, a classifier decides whether the region contains the object of interest.
- **To localize objects we need a small window size and small stride** — which makes the process even slower.
- After one pass, the **size of the sliding window is increased** and the process is repeated, because objects appear at different scales.

### Working

1. Take the input image.
2. Place a rectangular window of fixed size at the top-left.
3. Crop that region and classify it (object / not object).
4. Move the window by the stride — left to right, then down (vertically).
5. Repeat for every position until the whole image is covered.
6. Increase the window size and repeat the entire process.

### Workflow Diagram

```
        Input image
             |
             v
 +-----------------------+
 | Place fixed-size box  |
 +-----------------------+
             |
             v
 +-----------------------+        +--------------------------+
 | Crop region           |------> | Classify: object/no      |
 +-----------------------+        +--------------------------+
             |
             v
   Move by stride (L->R, then vertically)
             |
             v
   Covered whole image? --no--> back to crop step
             | yes
             v
   Increase window size / stride?
             | yes
             +----> repeat for all scales
             v no
        Final detections
```

(Figure 5-2: red box sliding over the vacuum-cleaner image, left to right and then vertically; different parts of the image become the point of observation.)

### Example

Figure 5-2 shows the sliding window on the vacuum cleaner image: the red box moves across the entire image and each position is examined. The approach **does detect** the object but is **really time-consuming and computationally expensive**.

### Advantages

- Simple approach to understand.
- Proven to work for object detection.
- Small window size and small stride give good localization of objects.

### Disadvantages

- **Computationally very expensive** — every region in the image is classified.
- **Slow to implement** — huge number of regions × multiple window scales.
- Produces **less accurate bounding boxes** because the box position/size is tied to the window size (this motivates the bounding box approach).
- Objects with varying sizes, aspect ratios, angles, and objects lying across multiple grids make the region count explode; real-time use is impractical.

### Applications

- A baseline/educational approach to understand object detection.
- Classical detection pipelines where simplicity matters more than speed.

### Important Exam Points

- Sliding window = fixed-size rectangular box + stride sliding over the image + classify each cropped region.
- Why slow: classifying all regions; small window + small stride needed for localization; window size must be increased and process repeated.
- It provably works but is computationally expensive — hence replaced by bounding box, region-proposal, and single-shot (YOLO/SSD) approaches.

### Conclusion

The sliding window approach is the simplest way to detect objects — slide a fixed box, classify each region, repeat at multiple scales. Its simplicity comes at the cost of speed: it is computationally expensive and slow, which is why later approaches (bounding box regression, R-CNN family, YOLO, SSD) were developed.
## 5. Bounding Box Approach

### Introduction

The **sliding window approach** outputs less accurate bounding boxes because its output is dependent on the size of the window. Hence we need another approach — the **bounding box approach** — in which the entire image is divided into grids (x by x), and then for each grid we define our target label.

### Definition

A **bounding box** is a rectangle drawn around an object in an image that localizes it. It can generate the **x coordinate, y coordinate, height, and width** of the bounding box together with the **class probability score** (see Figure 5-3).

### Core Concept

A bounding box gives us the following details:

| Symbol | Meaning |
|--------|---------|
| **Pc** | Probability of having an object in the grid cell (0: no object, 1: an object) |
| **Bx** | If Pc is 1, it is the x coordinate of the bounding box |
| **By** | If Pc is 1, it is the y coordinate of the bounding box |
| **Bh** | If Pc is 1, it is the height of the bounding box |
| **Bw** | If Pc is 1, it is the width of the bounding box |
| **C1** | Class probability that the object belongs to Class 1 |
| **C2** | Class probability that the object belongs to Class 2 |

- If an object lies over **multiple grids**, then the grid that contains the **midpoint** of that object is responsible for detecting that object.
- Each grid cell therefore encodes one prediction: `(Pc, Bx, By, Bh, Bw, C1, C2)`.

### Working

1. Divide the input image into an **x × x grid** of cells.
2. For each grid cell, define a **target label**.
3. Each cell predicts a bounding box described by `(Bx, By, Bh, Bw)` plus object probability `Pc`.
4. Predict **class probabilities** (C1, C2, …) for the cell.
5. The grid containing the **midpoint** of an object is responsible for that object.

### Workflow Diagram

```
 Input image
     |
     v
 +------------------+
 | Divide into      |   x by x grid (e.g. S x S)
 | grid of cells    |
 +------------------+
     |
     v
 +------------------+      For each grid cell:
 | Define target    |  --> Pc, Bx, By, Bh, Bw
 | label per cell   |  --> C1, C2 (class probabilities)
 +------------------+
     |
     v
 Midpoint rule: the grid containing the
 object's midpoint detects that object
     |
     v
 Bounding box + class scores (Figure 5-3)
```

### Example

- A 13×13 grid is used in YOLO. Each grid predicts 5 bounding boxes, giving 13 × 13 × 5 = **845 bounding boxes**.
- Applying a confidence threshold of **30%** keeps only about **3 bounding boxes** (Figure 5-14).

### Advantages

- More accurate bounding boxes than sliding window (not tied to a fixed window size).
- Each grid cell handles localization directly.
- The midpoint rule cleanly assigns responsibility when an object spans multiple grids.

### Disadvantages

- One object per grid cell limits detection of multiple nearby objects.
- An object can be missed if its midpoint falls on a cell boundary.
- Accuracy still depends on the grid resolution.

### Important Exam Points

- Parameters of a predicted box: **Pc, Bx, By, Bh, Bw, C1, C2**.
- **Midpoint rule**: the grid containing the center of the object is responsible for it.
- Predicted box has five attributes — **(x, y, w, h)** and a confidence score; **w and h are normalized** to the image's width and height, while **x and y are the center relative to the bounds of the grid cell**.

### Conclusion

The bounding box approach divides the image into grids and lets each grid predict the x, y, height, width, object probability and class probabilities of objects, with the midpoint rule resolving overlap between grids.

---

## 6. Intersection over Union (IoU)

### Introduction

When a detector predicts a bounding box, we need a test to ascertain **how close our prediction is to the actual truth**. That test is **Intersection over Union (IoU)**.

### Definition

**IoU** measures the overlap between two bounding boxes — the predicted bounding box and the ground-truth bounding box. It is the ratio of the common (intersecting) area to the combined (union) area. It is represented by **Equation 5-1** and shown in **Figure 5-4**.

### Core Concept

$$
\text{IoU} = \frac{\text{Overlapping region}}{\text{Combined entire region}} \quad \text{(Equation 5-1)}
$$

- Numerator: the **common area** of the two boxes.
- Denominator: the **complete union** of the two areas.
- The value lies in the range **[0, 1]**; **higher IoU ⇒ better overlap ⇒ more accurate prediction**.

| IoU value | Interpretation |
|-----------|----------------|
| 0.15 | Very little overlap — poor detection |
| 0.50 | Common threshold for accepting a detection / NMS |
| 0.85 – 0.90 | Strong overlap — accurate detection |
| 1.0 | Perfect overlap with ground truth |

### Working

1. Take the predicted box and the ground-truth box.
2. Compute the **area of intersection** of the two boxes.
3. Compute the **area of their union**.
4. Divide: `IoU = intersection area / union area`.

### Example

As shown in **Figure 5-5**, for IoU of **0.15** there is very less overlap between the two boxes compared to **0.85 or 0.90**. It means that the detection with 0.85 IoU is a better solution than the one with 0.15 IoU — the detection solutions can hence be compared **directly**.

```
 Figure 5-5: IoU values for different positions of overlapping blocks
 +--------+        +--------+        +-----------+
 | GT ##  |        |   GT   |        |  GT ####  |
 |  ####  |        |  ####  |        | ######    |
 |   Pred |        | Pred## |        | Pred###   |
 +--------+        +--------+        +-----------+
   IoU=0.15          IoU=0.50         IoU=0.90
 (poor)            (acceptable)      (accurate)
```

### Importance

- **Measures and compares** the performance of various detection solutions.
- Makes it easier to **distinguish useful bounding boxes** from not-so-important ones.
- Allows us to compare and contrast the acceptability of all possible solutions and **choose the best one**.
- Used inside the **confidence score** of YOLO: `confidence = Probability(Object) × IoU`.
- Used as the overlap criterion in **Non-Maximum Suppression** (IoU > Threshold, generally 0.5).

### Applications

- Evaluating object detection performance (e.g. mAP computation).
- Filtering duplicate detections in NMS.
- Comparing the acceptability of different detection solutions.

### Important Exam Points

- Formula: **IoU = Overlapping region / Combined entire region** (Equation 5-1, Figure 5-4).
- **Higher IoU ⇒ more accurate** prediction; IoU close to 1.0 means accurate detection.
- IoU of 0.85 ≫ IoU of 0.15 in terms of overlap quality (Figure 5-5).

### Conclusion

IoU is a fundamental metric that quantifies the overlap between predicted and ground-truth boxes, enabling direct comparison of detection quality and serving as the overlap criterion in NMS.

---

## 7. Non-Maximum Suppression (NMS)

### Introduction

A detector like YOLO can produce **duplicate detections of the same object**. For example, in a 13×13 grid, each of the 169 cells predicts 5 boxes, giving 845 bounding boxes — many of which overlap the same object. **Non-Maximum Suppression (NMS)** removes these duplicates.

### Definition

**Non-Max Suppression (NMS)** is a technique used in many computer vision object detection algorithms. It is a class of algorithms to **select one bounding box out of many overlapping bounding boxes for a single class**, keeping the one with the highest confidence score.

### Core Concept

- After a confidence-score threshold is applied (e.g. 30% in YOLO, Figure 5-14), remaining overlapping boxes are filtered.
- Tiled **anchor boxes that belong to the background class are removed**, and the remaining ones are filtered by their **confidence score**.
- Anchor boxes with the **greatest confidence score** are selected using NMS.
- NMS removes the duplicate **lower confidence score** boxes.

### Algorithm

NMS implementation:

```
1. Sort the prediction confidence scores in decreasing order.
2. Start from the top scores; ignore any current prediction if we find any
   previous prediction that has the SAME class and IoU > Threshold
   (generally we use 0.5) with the current prediction.
3. Repeat the above step until all predictions are checked.
```

### Workflow Diagram

```
 All predicted boxes (Pc, class, x, y, w, h)
              |
              v
  Remove boxes below confidence threshold
              |
              v
  Remove background-class anchor boxes
              |
              v
  Sort boxes by confidence (descending)
              |
              v
  For each box (highest first):
     keep it
     suppress all later boxes of the same class
     with IoU > threshold (0.5)
              |
              v
  Final set of detections (e.g. 3 boxes, Figure 5-14)
```

### Example

In YOLO, with a 13×13 grid and 5 boxes per cell there are 169 × 5 = 845 candidate boxes. When we apply a **threshold of 30% or more**, we get **3 bounding boxes**; NMS then suppresses the duplicates among them (Figure 5-14).

| Step | Boxes remaining |
|------|-----------------|
| All predictions (13×13, 5 per cell) | 845 |
| After confidence threshold (30%) | a few (e.g. 3 after NMS) |
| After NMS | final detections |

### Advantages

- Eliminates duplicate detections of the same object.
- Simple, deterministic post-processing step.
- Keeps only the most confident box per object per class.

### Disadvantages / Limitations

- Boxes of the same object but *different* classes may both survive.
- The IoU threshold choice affects results; very close objects may be wrongly suppressed (a known YOLO limitation for objects near each other).

### Applications

- YOLO — to remove duplicate lower confidence score boxes.
- Faster R-CNN / anchor-box pipelines — to select the best anchor-box detections.
- General object detection post-processing for Faster R-CNN, Mask R-CNN, SSD.

### Important Exam Points

- NMS selects **one bounding box out of many overlapping boxes for a single class**.
- Steps: **(a)** sort confidence scores in decreasing order; **(b)** ignore a prediction if a previous same-class prediction has **IoU > Threshold (generally 0.5)**; **(c)** repeat until all predictions are checked.
- YOLO uses NMS to remove duplicate boxes with lower confidence scores.

### Conclusion

NMS is a crucial post-processing step that filters confidence, removes background anchors, sorts by confidence and suppresses same-class boxes above an IoU threshold, yielding one accurate box per object.

---

## 8. Anchor Boxes

### Introduction

In region-based detectors such as Faster R-CNN, objects in an image occur at **different locations, aspect ratios and sizes**. A single box shape cannot fit all of them well. **Anchor boxes** solve this by tiling the image with a set of predefined box shapes.

### Definition

An **anchor box** is a predefined bounding box of a fixed **scale** and **aspect ratio**, centered at a location on the feature map. In Faster R-CNN, the RPN applies a sliding window and generates **k anchor boxes** at each position; these anchor boxes are of **different shapes and sizes**.

### Core Concept

- **Different scales**: the same aspect ratio is offered at multiple sizes (small, medium, large) to match objects of different areas.
- **Different aspect ratios**: the same scale is offered in multiple shapes (tall, wide, square-ish) to match objects with different width/height ratios.
- At each sliding-window location on the CNN feature map, **k anchor boxes** are placed (tiled).
- Anchor boxes are best suited for **different scales and aspect ratios** of objects, improving detection of objects of varying sizes and shapes.

| Anchor property | Variants | Purpose |
|-----------------|----------|---------|
| Scale | small / medium / large | Match object size |
| Aspect ratio | wide / tall / square | Match object shape |
| Position | k anchors per sliding-window location | Cover all locations |

### Architecture/Fields

In Faster R-CNN (Figure 5-10, Figure 5-11), the **Region Proposal Network (RPN)**:

1. Takes the feature maps generated from the last CNN step.
2. Applies a **sliding window** and generates **k anchor boxes**.
3. The anchor boxes generated are of **different shapes and sizes**.
4. Predicts whether an anchor is an **object or not**.
5. Gives a **bounding box regressor** to adjust the anchors.
6. Does **not** suggest the class of the object.
7. Outputs **object proposals and the respective objectness scores**.

### Working

1. Pass the image through a CNN to get feature maps.
2. Apply a sliding window over the feature maps.
3. At each location, generate k anchor boxes of different scales/aspect ratios.
4. For each anchor, predict objectness (object / not object) and bounding-box adjustments.
5. Use RoI pooling to make all proposal sizes the same.
6. Feed to fully connected layers with softmax and linear regression to get **object classification and respective bounding boxes**.

### Workflow Diagram

```
 Input image
     |
     v
 +------------------+
 | CNN feature maps |
 +------------------+
     |
     v
 Sliding window over feature map
     |
     v
 At each position, tile k anchor boxes
 (different scales x aspect ratios)
     |
     v
 For each anchor predict:
   - objectness score (object / not object)
   - bounding box regressor (adjust anchor)
     |
     v
 Object proposals + objectness scores
 (Figure 5-11)
     |
     v
 RoI pooling -> FC -> softmax + linear regression
     |
     v
 Class + bounding box
```

### How Anchor Boxes Are Used (final detections)

To generate the final object detections:

1. Tiled anchor boxes that belong to the **background class are removed**.
2. The remaining ones are filtered by their **confidence score**.
3. Anchor boxes with the **greatest confidence score** are selected using **Non-Maximum Suppression (NMS)**.

### Example

- With k anchors per location over an H×W feature map, the RPN evaluates H × W × k proposals.
- Anchors with different aspect ratios let a tall person and a wide car each be matched by a fitting box shape via the regressor offsets.

### Advantages

- Handles objects of **different scales and aspect ratios** effectively.
- Replaces slow external region-proposal algorithms (e.g. Selective Search) with an integrated RPN.
- Speeds up and unifies the detection pipeline.

### Disadvantages

- RPN does not predict the class of the object.
- Generates a very large number of candidate anchors; most must be discarded.
- Performance still depends on downstream steps (RoI pooling, NMS).

### Applications

- **Faster R-CNN / RPN** — generating region proposals directly from CNN feature maps.
- Two-stage detectors that need multi-scale, multi-shape proposals.

### Important Exam Points

- Anchor boxes are of **different shapes and sizes**, generated by the RPN via a sliding window (k anchors per location).
- RPN predicts **whether an anchor is an object or not** and a **bounding box regressor** to adjust the anchors, but **not the class**.
- Final detections: remove **background-class** anchors → filter by **confidence score** → select with **NMS**.

### Conclusion

Anchor boxes provide multi-scale, multi-aspect-ratio candidate boxes; the RPN scores them and regresses their coordinates, after which background removal, confidence filtering and NMS produce the final object detections.
## 9. R-CNN (Region-based CNN)

### Introduction

Classifying a huge number of regions in an image is a challenge. Ross Girshick et al. proposed **R-CNN** (Region-based CNN) to address this problem of selecting a large number of regions.

### Definition

**R-CNN (Region-based Convolutional Neural Network)** is a two-step detection architecture: it uses **Selective Search** to generate around **2000 region proposals** (candidate object locations), passes each region through a **CNN** to extract features, classifies them with an **SVM**, and predicts final bounding boxes using a **bounding box regressor**.

### Core Concept

- Instead of classifying a huge number of regions, Selective Search extracts only about **2000 regions**, called **Region Proposals**.
- Each proposal goes through three stages: **CNN** (features) → **SVM** (classification) → **bounding box regression** (localization).
- The process is shown in **Figure 5-8**.

### Architecture/Fields

| Stage | Component | Role |
|-------|-----------|------|
| 1 | Input image | Step 1 of Figure 5-8 |
| 2 | Selective Search | Generate ~2000 region proposals |
| 3 | CNN | Feature extraction for each region |
| 4 | SVM | Classify presence of object |
| 5 | Bounding box regression | Predict final bounding boxes |

### Working

1. **Input the image** (step 1 in Figure 5-8).
2. **Get the regions of interest** (step 2) — the ~2000 proposed regions, detected using:
   a) Create the initial segmentation for the image.
   b) Generate the various candidate regions.
   c) Combine similar regions into larger ones iteratively using a greedy search approach.
   d) Use the generated regions to output the final region proposals.
3. **Reshape** all the 2000 regions as per the CNN implementation.
4. **Pass each region through the CNN** to get features for each region.
5. **Pass the extracted features through an SVM** to classify the presence of objects in the proposed region.
6. **Predict bounding boxes** for the objects using bounding box regression — the final prediction (e.g., airplane, person, or TV monitor).

### Algorithm

```
RCNN(image):
    regions <- SelectiveSearch(image)        # ~2000 region proposals
    for each region r in regions:
        r'     <- reshape(r)                # fix size for CNN
        feats  <- CNN(r')                   # feature extraction
        label  <- SVM(feats)                # object classification
        bbox   <- BBoxRegressor(feats)      # bounding box regression
    return labels, bboxes
```

### Workflow Diagram

```
Input image (1)
     |
     v
Selective Search (2) --> ~2000 region proposals
     |
     v
Reshape regions (3)
     |
     v
CNN feature extraction per region (4)
     |
     v
SVM classification (5)
     |
     v
Bounding box regression (6) --> final prediction

(Figure 5-8: extract region proposals -> compute CNN features -> classify the regions)
```

### Example

The last step makes a prediction such as whether the region contains an **airplane**, a **person**, or a **TV monitor**, with bounding boxes refined by the bounding box regressor.

### Advantages

- Introduces the **region proposal** concept — only ~2000 regions instead of a huge number of regions.
- Innovative architecture combining **CNN features** with an SVM classifier; an impactful concept for object detection.

### Disadvantages

- Implements **three separate algorithms** (CNN for features, SVM for classification, bounding box regression) → slow to train.
- Extracts CNN features **for each image region**: 2000 regions × 1000 images = **2,000,000 feature extractions** → very slow.
- Takes **40–50 seconds** to make a prediction for an image → a problem for huge datasets.
- The **Selective Search** algorithm is fixed; not much improvement can be made.

### Comparison

| | R-CNN | Fast R-CNN | Faster R-CNN |
|---|---|---|---|
| Region proposals method | Selective search | Selective search | Region proposal network (RPN) |
| Prediction timing | 40–50 sec | 2 seconds | 0.2 seconds |
| Computation | High | High | Low |

### Important Exam Points

- R-CNN = Selective Search (~2000 proposals) + CNN features + **SVM** classifier + **bounding box regression** (Figure 5-8).
- Prediction time ≈ **40–50 s/image**; mAP ≈ 58.5% (VOC 2007), 53.3% (VOC 2012).
- Bottleneck: per-region CNN feature extraction (1000 images × 2000 regions) and a fixed Selective Search stage.

### Conclusion

R-CNN introduced the region-proposal idea with CNN feature extraction and improved detection accuracy, but its three-stage pipeline and per-region computation make it slow (40–50 s/image); Fast R-CNN was proposed by the same authors to overcome these issues.

---

## 10. Fast R-CNN

### Introduction

Since R-CNN is not very fast and is difficult to implement for huge datasets, the same authors proposed **Fast R-CNN** to overcome the issues of R-CNN.

### Definition

**Fast R-CNN (Fast Region-based Convolutional Neural Network)** improves R-CNN by passing the **entire image** through a CNN once, applying region proposals to the shared **feature map** (instead of the original image), and using **RoI Pooling** to resize each proposal to a fixed size for a **softmax classifier** and **bounding box regression**.

### Core Concept

- **Feature Extraction:** the entire image is passed through a CNN to extract features; region proposals are applied to the **feature map** instead of the original image.
- **RoI Pooling:** Region of Interest (RoI) pooling is used to resize region proposals to a **fixed size** for classification and bounding box regression.
- One shared feature extraction is used by all proposals.

### Working

1. Pass the **entire image** through a CNN to obtain a shared feature map.
2. Apply region proposals (Selective Search) to the **feature map**.
3. Apply **RoI Pooling** to each proposal region → fixed-size feature vector.
4. Feed the pooled features to a single **softmax classifier** (class label) and a **bounding box regressor**.

### Algorithm

```
FastRCNN(image):
    fmap <- CNN(image)                     # one forward pass
    proposals <- SelectiveSearch(image)
    for each proposal r in proposals:
        roi <- RoIPool(fmap, r)            # fixed-size features
        label <- Softmax(FC(roi))
        bbox  <- BBoxRegressor(FC(roi))
    return labels, bboxes
```

### Workflow Diagram

```
Input image
     |
     v
CNN (shared) -----> feature map
     |                    |
Selective Search --> proposals --> RoI Pooling (fixed size)
                                         |
                          +--------------+--------------+
                          v                             v
                  Softmax classifier           Bounding box regressor
```

### Advantages

- **Faster than R-CNN** because it **shares computation** for feature extraction (one CNN pass per image instead of one per region).
- Uses a single **softmax classifier** instead of a separate SVM per class.
- Prediction time reduced to about **2 seconds** per image.

### Disadvantages

- Still uses the **external region proposal algorithm** (Selective Search), which is slow.
- Computation time is still **high** compared with Faster R-CNN.

### Comparison

| | R-CNN | Fast R-CNN |
|---|---|---|
| Feature extraction | Per region (2000×/image) | Shared CNN feature map (1×/image) |
| Classifier | SVM | Softmax |
| Prediction timing | 40–50 sec | 2 seconds |
| Region proposals | Selective search | Selective search |

### Important Exam Points

- Fast R-CNN = shared CNN feature map + **RoI Pooling** + softmax classifier + bounding box regression.
- ~2 s/image (vs 40–50 s for R-CNN); mAP ≈ 66.9% (VOC 2007), 65.7% (VOC 2012).
- Still dependent on the slow, external Selective Search for proposals.

### Conclusion

Fast R-CNN shares one CNN feature map across all proposals and uses RoI pooling with a softmax classifier, making it much faster than R-CNN, though it still relies on the slow Selective Search stage — which Faster R-CNN later removes.

---

## 11. Faster R-CNN

### Introduction

To overcome the slowness in R-CNN and Fast R-CNN, Shaoqing Ran et al. proposed **Faster R-CNN**. The intuition is to replace the slow, time-consuming **Selective Search** with a **Region Proposal Network (RPN)**.

### Definition

**Faster R-CNN** is a single, unified network for object detection composed of **two modules**: (1) a deep fully convolutional network that proposes regions (the **RPN**), and (2) the **Fast R-CNN detector** that uses the proposed regions.

### Core Concept

- Replaces the external region proposal algorithm (Selective Search) with an **RPN** that generates proposals directly from the CNN feature map.
- The **RPN** applies a sliding window over the feature map and generates **k anchor boxes** of different shapes and sizes, predicts an **objectness score** (object or not), and gives a **bounding box regressor** to adjust the anchors. The RPN does **not** predict the class of the object.
- **RoI Pooling** makes the size of all proposals the same.
- Fully connected layers with **softmax** and **linear regression** produce the classification and bounding boxes.

### Architecture/Fields

| Module | Component | Role |
|--------|-----------|------|
| 1 | Deep convolutional network + RPN | Feature maps and region proposals |
| 2 | Fast R-CNN detector | RoI pooling, classification (softmax), bounding boxes (linear regression) |

(See **Figure 5-10**: two modules — a deep convolutional network and the Fast R-CNN detector.)

### Working

1. Take an **input image** and pass it through a **CNN**.
2. From the received **feature maps**, apply a **Region Proposal Network (RPN)** (Figure 5-11):
   a) RPN takes the feature maps generated from the last step.
   b) RPN applies a **sliding window** and generates **k anchor boxes**.
   c) The anchor boxes are of **different shapes and sizes**.
   d) RPN predicts whether each anchor is an **object or not** (objectness score).
   e) RPN gives a **bounding box regressor** to adjust the anchors.
   f) Note: RPN does **not** suggest the **class** of the object.
   g) Output: **object proposals** and their **objectness scores**.
3. Apply **ROI pooling** to make the size of all the proposals the same.
4. Feed them to the **fully connected layers** with **softmax** and **linear regression**.
5. Receive the **predicted object classification** and the respective **bounding boxes**.

### Algorithm

```
FasterRCNN(image):
    fmaps <- CNN(image)                        # shared features
    proposals, objectness <- RPN(fmaps)        # anchors + objectness + bbox regressor
    x <- RoIPool(fmaps, proposals)             # fixed-size RoI features
    class_probs <- Softmax(FC(x))
    boxes <- LinearRegression(FC(x))
    return class_probs, boxes
```

### Workflow Diagram

```
Input image
     |
     v
CNN -----> feature maps
     |          |
     |          v
     |   RPN: sliding window -> k anchor boxes
     |          -> objectness score + bbox regressor
     |          |
     |          v
     |   Object proposals + objectness scores
     |          |
     |          v
     |   RoI Pooling (equal sizes)
     |          |
     |          v
     |   FC layers (softmax + linear regression)
     |          |
     |          v
     |   Object class + bounding boxes

(Figure 5-10: deep conv network + Fast R-CNN detector; Figure 5-11: RPN)
```

### Advantages

- **Faster and more accurate** than Fast R-CNN: the entire process (feature extraction, region proposal, and classification) is **integrated into a single network**.
- Combines deep convolutional fully connected layers with the Fast R-CNN detector into a **single, unified** object detection solution.
- Prediction time reduced to about **0.2 seconds** per image.

### Disadvantages

- Does **not analyze all parts of the image simultaneously**; each part is analyzed **in a sequence**, requiring a large number of passes over a single image to recognize all objects.
- Since many systems work in a sequence, the **performance of one depends on the performance of the preceding steps**.

### Comparison

| | R-CNN | Fast R-CNN | Faster R-CNN |
|---|---|---|---|
| Region proposals method | Selective search | Selective search | Region proposal network |
| Prediction timing | 40–50 sec | 2 seconds | 0.2 seconds |
| Computation | High computation time | High computation time | Low computation time |
| mAP on Pascal VOC 2007 test dataset (%) | 58.5 | 66.9 (VOC 2007 only); 70.0 (VOC 2007+2012) | 69.9 (VOC 2007 only) |
| mAP on Pascal VOC 2012 test dataset (%) | 53.3 | 65.7 (VOC 2012 only); 68.4 (VOC 2007+2012) | 67.0 (VOC 2012 only); 70.4 (VOC 2007+2012); 75.9 (VOC 2007+2012+COCO) |

### Important Exam Points

- Faster R-CNN = **deep convolutional network + Fast R-CNN detector**, a single unified network (Figure 5-10).
- RPN: feature maps → sliding window → **k anchor boxes** (different shapes/sizes) → objectness score + bounding box regressor; RPN does **not** predict the class (Figure 5-11).
- **RoI Pooling** equalizes proposal sizes; **softmax** (classification) + **linear regression** (bounding boxes).
- ~0.2 s/image vs 2 s (Fast R-CNN) vs 40–50 s (R-CNN).

### Conclusion

Faster R-CNN replaces the slow Selective Search with a Region Proposal Network and unifies feature extraction, proposal, and classification into one network — faster and more accurate than Fast R-CNN, though it still analyzes image parts in sequence.

---

## 12. Mask R-CNN

### Introduction

Mask R-CNN is the natural extension of Faster R-CNN for tasks that need more than boxes and labels — it adds **pixel-level segmentation** on each detected region.

### Definition

**Mask R-CNN** extends **Faster R-CNN** by adding the prediction of **segmentation masks** on each region of interest: in addition to **bounding boxes** and **class labels**, it predicts a **segmentation mask** for each object.

### Working

1. Use the Faster R-CNN pipeline: CNN features → RPN proposals → RoI.
2. Replace **RoI Pooling** with **RoIAlign** to preserve spatial accuracy.
3. Each RoI is processed by three heads: bounding box, class label, and a pixel-level **segmentation mask**.

### Key Features

- Adds a **branch for pixel-level segmentation** on each RoI.
- Uses **RoIAlign instead of RoI Pooling** to preserve spatial accuracy for segmentation.

### Applications

- Tasks requiring **precise object localization**, such as **medical imaging** or **instance segmentation**.

### Important Exam Points

- Mask R-CNN = Faster R-CNN + a **segmentation mask branch** per RoI.
- Uses **RoIAlign** (not RoI Pooling) for better spatial accuracy of masks.

### Conclusion

Mask R-CNN extends Faster R-CNN with a per-region segmentation mask branch and RoIAlign, enabling instance segmentation where precise localization is needed (e.g., medical imaging).
## 13. YOLO — You Only Look Once

### Introduction

YOLO is targeted for **real-time object detection**. Earlier algorithms (R-CNN family) localize objects by looking at parts of the image via region proposals; YOLO instead uses a **single CNN** that predicts both bounding boxes and class probabilities from the whole image in one pass.

### Definition

From the original paper (Joseph Redmon, Santosh Divvala, Ross Girshick, Ali Farhadi, 2016, https://arxiv.org/pdf/1506.02640v5.pdf):

> “We reframe object detection as a single regression problem, straight from image pixels to bounding box coordinates and class probabilities.”

### Core Concept

- One neural network evaluates the image **once** — hence “You Only Look Once”.
- Object detection is formulated as a **regression problem** from raw image pixels to bounding-box coordinates and class probabilities.
- Unlike sliding window and region-proposal techniques, YOLO sees the **entire image** during training and testing.

### Working

1. Divide the input image into an **S × S grid** of cells.
2. Each grid cell predicts **B bounding boxes**.
3. For each box, compute a **confidence score** reflecting the goodness of the box.
4. Each grid cell also predicts **class probability** for the object.
5. Select bounding boxes with class probability scores above a threshold and use them to locate objects.

### Grid Representation (S × S)

- The image is split into an **S × S grid** (each grid responsible for predicting only one object).
- If the **center of an object falls inside a grid cell**, that cell is responsible for detecting that object.
- Example: with a 13 × 13 grid there are 169 cells; if each predicts 5 boxes, that gives 169 × 5 = 845 candidate boxes before thresholding (see Example).

### Bounding Boxes per Cell (B boxes)

- Each grid cell predicts **B bounding boxes**.
- Each box has **five attributes** — `(x, y, w, h)` and a **confidence score**:
  - **x, y** — center of the box, relative to the bounds of the grid cell.
  - **w, h** — width and height, normalized to the image's width and height.
  - **confidence** — confidence of having an object inside the box; also reflects accuracy of the box.

### Confidence Score

`confidence = P(Object) × IoU`

- If there is **no object**, the confidence is **zero**.
- Otherwise, the confidence equals the **IoU between the predicted box and the ground truth**.

### Class Probabilities

- Each grid cell predicts **C conditional class probabilities**: `Pr(Class_i | Object)`.
- These are conditioned on the grid cell containing an object.
- Only **one set of class probabilities per grid cell** is predicted, regardless of the number of boxes B.
- At test time, the conditional class probabilities are multiplied by the individual class predictions, giving **class-specific confidence scores** for each box (Equation 5-2).

### Non-Maximum Suppression (NMS)

- YOLO may predict **duplicate boxes** for the same object.
- NMS removes duplicates by keeping the highest-confidence box and suppressing overlapping lower-confidence ones.

### Loss Function

YOLO optimizes for **sum-squared error** between predictions and ground truth (easy to optimize). The total loss (Equation 5-3) has three components:

`L = localization loss + confidence loss + classification loss`

where `1^obj_i` = 1 if an object appears in cell i, and `1^obj_ij` = 1 if the j-th bounding-box predictor in cell i is “responsible” for that prediction.

**A. Localization loss** — measures errors in the predicted boundary boxes (location and size errors); the first two terms of Equation 5-3. `λ_coord` increases the weight of the coordinate loss; its default value is **5**.

**B. Confidence loss (object present)** — loss on confidence when an object is detected in the box.

**C. Confidence loss (no object)** — confidence loss term when the object is not detected.

**D. Classification loss** — if an object is detected, for each cell it is the **squared error of the class probabilities** for each class.

- The objective of the Deep Learning solution is to **minimize** this total loss.

### YOLO Architectures

- Network design shown in Figure 5-13, taken from the original paper.
- Inspired by **GoogLeNet**, but instead of Inception modules it uses **1×1 reduction layers followed by 3×3 convolutional layers**.
- **24 convolutional layers followed by 2 fully connected layers**.
- The highest-confidence boxes are filtered with a threshold (e.g. 30%) and NMS to remove duplicate lower-confidence detections.

### Global Reasoning vs Sliding Window

| Aspect | Sliding window / region proposals | YOLO |
|--------|----------------------------------|------|
| Image coverage | Looks at parts of the image | Sees the **entire image** at train and test time |
| Context | Little context; many separate crops | Implicitly encodes **contextual information** about classes and their appearance |
| Passes | Many windows/proposals | Single forward pass |
| Speed | Slow, computationally expensive | Runs at 45 fps base network, >150 fps fast version (Titan X GPU, no batch processing), <25 ms latency for streaming video |
| Generalization | Breaks down on new domains more easily | Highly generalizable — outperforms DPM and R-CNN on artwork when trained on natural images |

### Workflow Diagram

```
 Input image
     |
     v
 +-------------------+
 | Divide into S x S |   each cell: B boxes, (x,y,w,h,conf)
 | grid of cells     |   + C conditional class probabilities
 +-------------------+
     |
     v
 +----------------------------+
 | Single CNN forward pass    |  24 conv layers (1x1 reduction + 3x3 conv)
 | predicts boxes + classes   |  + 2 fully connected layers
 +----------------------------+
     |
     v
 +----------------------------+
 | Threshold confidence scores|
 +----------------------------+
     |
     v
 +----------------------------+
 | Non-Maximum Suppression    |  drop duplicate low-score boxes
 +----------------------------+
     |
     v
 Final bounding boxes + class labels
```
(Figure 5-12/5-13 in the source depict this process.)

### Example

For a **13 × 13** grid (169 cells) with **5 bounding boxes** predicted per cell:

- Total candidate boxes = 169 × 5 = **845**
- After applying a **30% confidence threshold**, only 3 bounding boxes remain (Figure 5-14).

### Advantages

1. **Refreshingly simple** — one network, one regression problem.
2. **Extremely fast** — 45 fps base network, >150 fps fast version on Titan X GPU, real-time streaming video with <25 ms latency.
3. **Global reasoning** — sees the whole image, so it encodes contextual information about classes and their appearance.
4. **Generalizable representations** — outperforms DPM and R-CNN on artwork when trained on natural images; less likely to break down on new domains or unexpected inputs.
5. More than **twice the mean average precision** of other real-time systems.

### Disadvantages

1. **High localization error**.
2. Each grid cell predicts only a limited number of boxes and a single class output — so it predicts only a **limited number of nearby objects**.
3. **Low recall** problem.
4. Less accurate for **small objects** or objects close together.
5. Issues later addressed in **YOLOv2 and YOLOv3**.

### Applications

- **Real-time object detection** (the primary target of YOLO).
- Streaming video processing (less than 25 ms latency).
- Autonomous driving, surveillance, and any real-time detection task.

### Important Exam Points

- YOLO = **single CNN, single regression problem** from pixels to box coordinates and class probabilities.
- Grid = **S × S**; each cell predicts **B boxes**; center of object determines responsible cell.
- Confidence = **P(Object) × IoU**; zero if no object.
- **C conditional class probabilities** `Pr(Class_i | Object)` per cell, one set regardless of B.
- Test time: conditional class probabilities × individual predictions → class-specific confidence scores (Eq. 5-2).
- Loss = **localization + confidence + classification** (Eq. 5-3); sum-squared error; `λ_coord = 5`.
- Architecture: 24 conv + 2 FC, GoogLeNet-inspired, 1×1 reduction + 3×3 conv.
- 13×13 grid, 5 boxes/cell → 845 boxes → 30% threshold → few final boxes; **NMS** removes duplicates.
- Base network 45 fps; fast version >150 fps; <25 ms latency.
- Limitations: high localization error, limited nearby objects per cell, low recall.

### Conclusion

YOLO treats object detection as a single regression problem solved by one CNN in one pass — trading some accuracy (localization error, low recall) for unmatched simplicity and real-time speed, and it remains one of the most widely used object detection solutions.

---

## 14. SSD — Single Shot MultiBox Detector

### Introduction

SSD is a single-shot Deep Learning detector like YOLO, designed to balance speed and accuracy.

### Core Concept

- Like YOLO, SSD predicts **bounding boxes and class probabilities in a single forward pass**.
- Unlike YOLO, it uses **multiple feature maps at different scales** to detect objects of varying sizes.

### Working

1. Pass the image through one deep CNN once (single shot — no region proposal stage).
2. Predict bounding boxes and class probabilities directly.
3. Use multiple feature maps at different scales to handle objects of different sizes.

### Advantages

- **Faster than Faster R-CNN** — it removes the need for the Region Proposal Network (RPN).
- **More accurate than YOLO for small objects**, because of multi-scale feature maps.
- Effectively **balances speed and accuracy**.

### Applications

- Widely used in **real-time object detection** tasks.

### Important Exam Points

- SSD = **single shot**, predicts bbox + class probabilities in one pass.
- Uses **multiple feature maps at different scales** → better for small objects than YOLO.
- Faster than Faster R-CNN because **no RPN**.

---

## 15. Comparison: R-CNN vs Fast R-CNN vs Faster R-CNN vs YOLO vs SSD

| Criterion | R-CNN | Fast R-CNN | Faster R-CNN | YOLO | SSD |
|-----------|-------|------------|--------------|------|-----|
| **Working principle** | Two-step: region proposals via Selective Search, then CNN features per region, SVM classification, bounding-box regression | Entire image through CNN once; region proposals applied to the **feature map**; RoI pooling to fixed size; classification + bbox regression | Replaces Selective Search with **Region Proposal Network (RPN)**; RPN generates proposals from the CNN feature map; RoI pooling; fully connected layers with softmax + linear regression | Single CNN predicts bounding boxes and class probabilities for each grid cell in **one forward pass** | Single deep CNN predicts bounding boxes and class probabilities in **one forward pass**; multiple feature maps at different scales |
| **Architecture** | CNN for features + SVM + bbox regression (three separate algorithms) | CNN + RoI pooling + FC layers (shared features) | Two modules: deep fully convolutional network (RPN) + Fast R-CNN detector; single unified network | 24 conv layers (1×1 reduction + 3×3 conv) + 2 FC layers, GoogLeNet-inspired | Single deep CNN with multi-scale feature maps |
| **Speed** | 40–50 sec per image | ~2 sec per image | ~0.2 sec per image | 45 fps base, >150 fps fast version | Faster than Faster R-CNN |
| **Accuracy (mAP Pascal VOC 2007)** | 58.5% | 66.9% (VOC 2007 only) / 70.0% (VOC 2007+2012) | 69.9% (VOC 2007 only) | Twice the mAP of other real-time systems | More accurate than YOLO for small objects |
| **Advantages** | Region-of-interest concept; innovative | Faster than R-CNN — shares feature extraction | Faster and more accurate; entire process integrated into a single network | Extremely fast, real-time, global reasoning, generalizable | Balances speed and accuracy; good for small objects |
| **Limitations** | Slow (1000 images × 2000 regions), three separate algorithms, fixed Selective Search | Region proposals still external (Selective Search) | Does not analyze all parts simultaneously; sequence of passes; later stages depend on earlier ones | High localization error, limited nearby objects per cell, low recall, poor on small/close objects | Less accurate than two-stage detectors like Faster R-CNN |
| **Applications** | Foundational detection research | Faster detection pipelines | Real-time-capable accurate detection, integrated detection systems | Real-time video, autonomous driving, surveillance | Real-time object detection |

---

## 16. Important 15-Mark Question Priorities

| Rank | Potential 15-Mark Question | Priority |
|---:|---|:---:|
| **1** | **Explain YOLO in detail. Discuss its salient features, working principle, loss function and advantages and limitations.** | ⭐⭐⭐⭐⭐ |
| **2** | **Explain R-CNN, Fast R-CNN and Faster R-CNN architectures in detail. Compare their working, speed, accuracy and region proposal methods.** | ⭐⭐⭐⭐⭐ |
| **3** | **Explain the complete YOLO architecture with a suitable diagram. Discuss grid representation, bounding boxes, confidence score, class probabilities and Non-Maximum Suppression.** | ⭐⭐⭐⭐⭐ |
| **4** | **Explain Object Detection and various Object Detection methods in detail. Compare traditional Machine Learning and Deep Learning approaches.** | ⭐⭐⭐⭐⭐ |
| **5** | **Explain the Deep Learning framework for Object Detection, including sliding window, bounding box, IoU, NMS and anchor boxes.** | ⭐⭐⭐⭐⭐ |
| **6** | **Explain the Bounding Box approach in Object Detection. Discuss its parameters, grid-based prediction and object localization.** | ⭐⭐⭐⭐ |
| **7** | **Explain Intersection over Union (IoU) in detail. Discuss its formula, interpretation, importance and use in evaluating object detection performance.** | ⭐⭐⭐⭐ |
| **8** | **Explain Faster R-CNN in detail. Discuss Region Proposal Network (RPN), anchor boxes, RoI pooling and the complete detection process.** | ⭐⭐⭐⭐ |
| **9** | **Explain YOLO Loss Function in detail. Discuss localization loss, confidence loss and classification loss.** | ⭐⭐⭐⭐ |
| **10** | **Compare R-CNN, Fast R-CNN, Faster R-CNN, YOLO and SSD based on architecture, speed, accuracy, working principle, advantages, limitations and applications.** | ⭐⭐⭐⭐ |
