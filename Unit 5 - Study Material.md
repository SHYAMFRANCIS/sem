# CCS349 Image and Video Analytics — Unit 5 Study Material

> Exam-oriented notes for Unit 5: Video Analytics (video processing, video analytics use cases, vanishing/exploding gradients, ResNet and skip connections, Inception Network, GoogLeNet, Inception v2, Inception v3, with Python implementations).

## Contents

1. [Video Analytics Using Deep Learning](#1-video-analytics-using-deep-learning)
2. [Video Processing](#2-video-processing)
3. [Vanishing Gradient and Exploding Gradient Problem](#3-vanishing-gradient-and-exploding-gradient-problem)
4. [ResNet Architecture](#4-resnet-architecture)
5. [ResNet and Skip Connections](#5-resnet-and-skip-connections)
6. [Inception Network](#6-inception-network)
7. [GoogLeNet Architecture (Inception v1)](#7-googlenet-architecture-inception-v1)
8. [Inception v2 Improvements](#8-inception-v2-improvements)
9. [Inception v3 and Improvements over Earlier Versions + Python Implementation](#9-inception-v3-and-improvements-over-earlier-versions--python-implementation)
10. [Comparison: ResNet vs Inception (GoogLeNet family)](#10-comparison-resnet-vs-inception-googlenet-family)
11. [Important 15-Mark Question Priorities](#11-important-15-mark-question-priorities)

---

## 1. Video Analytics Using Deep Learning

### Introduction

Videos are a really powerful medium. Roughly **500 hours of videos are uploaded to YouTube every minute**, and the number of videos created is increasing daily. With the advent of smartphones and improved hardware, video quality is enhanced, and more videos are being created and stored across domains and geographies. We have movies, advertisements, short clips, and personal videos. Most videos contain human faces, objects, and movements of objects, and may be shot during the daytime or at night under different lighting conditions.

### Definition

- A **video** is a sequence of images.
- **Video analytics** is the use of Deep Learning–based capabilities across domains and business functions to extract insights from video data.

### Core Concept

We have cameras capturing many kinds of activity — pedestrians on the road, manufacturing cameras monitoring goods and products on manufacturing lines, security cameras for surveillance at airports, and number plate detection and reading systems in parking lots — to name a few video analytics solutions.

ResNet and Inception network architectures are advanced networks and are most sought after for a lot of cutting-edge Deep Learning solutions.

### Use Cases

1. **Real-time face detection** — detecting and recognizing faces; huge benefits and applications across multiple domains.
2. **Disaster management** — in a flood-like situation, analyzing videos of the actual area helps the rescue team identify zones to concentrate on, reducing time to action and directly saving more lives.
3. **Crowd management** — identify the concentration of the population and eminent dangers; the respective team can analyze videos or real-time streaming video and take suitable action to prevent any mishappening.
4. **Social media video analysis for marketing** — marketing teams can improve content, analyze competitors' content, and tweak their business plan accordingly as per business needs.
5. **Object detection and object tracking** — quickly decide if an object is present in a video, saving manual effort. Example: classifying videos of different cars into brands — manually opening each video is time-consuming and error-prone; Deep Learning–based video classification automates the entire process.
6. **Inspection and quality assurance** — instead of manual inspection of each part, a video of the entire process can be taken and quality inspection conducted using Deep Learning.

These are not the only use cases — with Deep Learning–based solutions, video analytics is making a real impact in the business world.

### Applications

- Surveillance on airports and parking lots (number plate detection/reading)
- Monitoring goods and products on manufacturing lines
- Traffic and pedestrian monitoring on roads
- Marketing content analysis from social media videos
- Automated quality inspection in manufacturing

### Important Exam Points

- ~500 hours of video uploaded to YouTube every minute.
- Video = sequence of images; ResNet and Inception are the advanced, most sought-after architectures.
- Six use cases: face detection, disaster management, crowd management, social media marketing analysis, object detection/tracking, inspection and quality assurance.

### Conclusion

Video analytics using Deep Learning turns the huge and growing volume of video into actionable insight across disaster management, crowd control, marketing, security, and manufacturing, and relies on advanced architectures such as ResNet and Inception for cutting-edge solutions.

---

## 2. Video Processing

### Introduction

Videos are not new to us — we record videos using our phone, laptops, hand cameras, and so on. YouTube is one of the biggest sources of videos. Advertisements, movies, sports, social media uploads, TikTok videos, and so on are created every second. By analyzing them, we can uncover a lot of insights about the **behavior, interactions, timings, and sequence of things** — a very powerful medium indeed!

### Definition

Video processing is the analysis of video data to extract insights. There are multiple approaches to design a video analytics solution:

- Consider video as a **collection of frames** and perform analytics by treating the frames as individual images.
- Or **add an additional dimension of sound** to it.

### Core Concept

Videos are a rich source of knowledge and information. Deep Learning–based capabilities can be utilized across domains and business functions:

| Use Case | Benefit |
|---|---|
| Real-time face detection | Detect and recognize faces across multiple domains |
| Disaster management | Rescue teams identify zones to concentrate on; reduces time to action, saves lives |
| Crowd management | Identify population concentration and eminent dangers; take action to prevent mishappening |
| Social media video analysis | Marketing teams improve content, analyze competitors, tweak business plans |
| Object detection & tracking | Automate decisions on object presence; classify videos (e.g., car brands) instead of manual, error-prone work |
| Inspection & quality assurance | Automated quality inspection of entire processes/parts using Deep Learning |

### Working

1. Capture/obtain video (phone, laptop, hand camera, YouTube, surveillance, etc.).
2. Choose the analysis approach: frames-as-images, or frames plus the sound dimension.
3. Apply Deep Learning–based analytics (detection, tracking, classification, recognition).
4. Extract insights about behavior, interactions, timings, and sequence of things.
5. Act on insights — e.g., rescue concentration zones, crowd control actions, marketing tweaks, quality decisions.

### Workflow Diagram

```
 Video source (phone / laptop / hand camera / YouTube / cameras)
                |
                v
  Choose approach:
   [A] Video as collection of frames -> treat frames as individual images
   [B] Add additional dimension of sound
                |
                v
  Deep Learning-based analytics
  (face detection / object detection & tracking / classification)
                |
                v
  Insights: behavior, interactions, timings, sequence of things
                |
                v
  Action (rescue zones, crowd control, marketing, QA decision)
```

### Example

- **Flood situation:** analyzing videos of the affected area lets the rescue team identify concentration zones, reducing time to action.
- **Car brand classification:** a collection of videos of different cars can be classified into brands automatically using Deep Learning–based video classification, instead of opening each video manually (time-consuming and error-prone).
- **Manufacturing line:** video of the whole inspection process replaces manual inspection of each part.

### Advantages

- Videos are a rich source of knowledge and information.
- Insights into behavior, interactions, timings, and sequence of things.
- Automates manual, time-consuming, error-prone work.
- Deep Learning–based solutions create real business impact across domains and sectors.

### Disadvantages

- Requires choosing and combining approaches correctly (frames vs. frames + sound).
- Large-scale video (500 hours/minute uploaded) demands significant computation.

### Important Exam Points

- Two approaches: **collection of frames treated as individual images**, or **add the sound dimension**.
- Six use cases: real-time face detection, disaster management, crowd management, social media marketing analysis, object detection/tracking, inspection & quality assurance.
- Deep Learning–based video classification automates brand classification of car videos.

### Conclusion

Video processing treats video either as frames (optionally with sound) and applies Deep Learning analytics to reveal behavior, interactions, timings, and sequences — powering use cases from disaster response and crowd safety to marketing and automated quality assurance.

---

## 3. Vanishing Gradient and Exploding Gradient Problem

### Introduction

Neural Networks are trained using **backpropagation** and **gradient-based learning methods**. During training we want to reach the most optimum value of weights resulting in minimum loss. Each weight gets updated in every training iteration, and the update is **proportional to the partial derivative of the error function with respect to the current weight**.

In very deep networks, two related problems appear during this update process: the **vanishing gradient problem** and the **exploding gradient problem**.

### Definition

- **Vanishing gradient problem:** the weight update becomes too small, so the weight does not get updated — resulting in very less or practically no training of the network.
- **Exploding gradient problem:** in deep networks, error gradients sometimes become very large as they accumulate, so network updates are very large, making the network **unstable**.

### Core Concept

- In the **sigmoid** activation function we face the vanishing gradient problem; in the case of **ReLU** or **Leaky ReLU**, vanishing gradient is not an issue (Figure 7-1).
- Each neuron has an activation function and a bias term: it accepts a finite number of input-weight products, adds bias, applies the activation function, and passes the output to the next neuron (Figure 7-2).
- The **error term** is the difference between the expected output and the predicted value; it is minimized when we achieve the best combination of weights and biases across layers and neurons.
- **Error gradient** = the direction and magnitude calculated during training, used to update weights in the right direction and right magnitude.
- Because backpropagation computes gradients using the **chain rule from the final layers to the initial layers**, in an **n-layered network the gradient decreases exponentially with n**, so initial layers train very slowly — or, worst case, stop training.

### Working (Backpropagation and Gradient Descent)

1. Compute the error term (expected output − predicted value).
2. Apply gradient descent on the graph of the error function — differentiation of the error function with respect to each independent variable (weights and biases).
3. Backpropagation manipulates weights and biases by a constant term called the **learning rate**, going from the last layer to the first (right to left).
4. In each successive iteration, gradient descent is calculated and the direction of change determined.
5. Weights and biases are updated till the network minimizes the error — i.e., till the error reaches a **global minima** rather than a local minima.

### Signs of Vanishing Gradients

1. Kernel weight distribution: weights are dying to zero or very close to zero.
2. Weights close to the final layers change more compared to the initial layers.
3. The model does not improve, or improves very slowly during training.
4. Training sometimes stops early — further training does not improve the model.

### Signs of Exploding Gradients

1. The model suffers from poor loss during training.
2. We might encounter **NaN** for the loss or for the weights.
3. The model is generally unstable — updates to loss in subsequent iterations are huge.
4. Error gradients are constantly **above 1** for each of the layers and neurons.

### Solutions for Vanishing Gradient

1. **Reduce the number of layers** — helps, but network complexity (and possibly performance) goes down.
2. **Use the ReLU activation function** — ReLU suffers less from vanishing gradients compared to tanh or sigmoid.
3. **Residual networks (ResNets)** — do not save the gradient flow directly; they use a combination/ensemble of multiple smaller networks, so despite being deep they achieve lesser loss than shallow networks.

### Solutions for Exploding Gradient

1. **Reduce the number of layers** in the network, or try reducing the **batch size** during training.
2. Add **L1 and L2 weight regularization**, which act as a penalty to the network loss functions.
3. **Gradient clipping** — limit the size of gradients during training; set a threshold for the error gradients, and clip/set them to that limit if they exceed the threshold.
4. Use **LSTM (long short-term memory)** if working with Recurrent Neural Networks (beyond the scope of this book).

### Workflow Diagram

```
 Forward pass -> compute error term
      |
      v
 Backpropagation with chain rule (last layer -> first layer)
      |
      v
 Gradient per weight (direction + magnitude)
      |
      +--> Too small? -> VANISHING gradient
      |       weights ~ 0, initial layers stop training
      |       Fix: fewer layers / ReLU / ResNets
      |
      +--> Too large? -> EXPLODING gradient
              huge updates, NaN loss, unstable network
              Fix: fewer layers / smaller batch / L1-L2 reg /
                   gradient clipping / LSTM
      |
      v
 Update weights with learning rate till error -> global minima
```

### Example

- Deep network with sigmoid activations: initial-layer weights stay near zero while final-layer weights keep changing — classic vanishing gradient (Figure 7-1).
- Swap in ReLU/Leaky ReLU and the vanishing gradient issue is resolved.
- NaN appearing in the loss during training, with gradients above 1 in every layer — a sign of exploding gradients; apply gradient clipping with a threshold.

### Advantages (of Recognizing and Fixing Them)

- Prevents practically no training (vanishing) and unstable, divergent training (exploding).
- Techniques like ReLU, ResNets, regularization, and gradient clipping allow training much deeper networks successfully.

### Disadvantages

- Both problems are a nuisance that impact network performance — they can make the network unstable and require correction using the options mentioned above.

### Comparison

| Aspect | Vanishing Gradient | Exploding Gradient |
|---|---|---|
| Gradient size | Update becomes too small | Error gradients become very large (accumulate) |
| Effect | Weight does not get updated; practically no training; initial layers train very slowly or stop | Network becomes unstable; huge updates; NaN loss/weights |
| Detection signs | Weights → 0; later layers change more than initial; slow/no improvement; early stopping | Poor loss; NaN loss or weights; unstable loss updates; gradients constantly > 1 |
| Solutions | Fewer layers, ReLU activation, ResNets | Fewer layers / smaller batch size, L1/L2 regularization, gradient clipping, LSTM |

### Important Exam Points

- Backpropagation uses the **chain rule from final to initial layers**; in an n-layered network the gradient **decreases exponentially with n**.
- **Sigmoid → vanishing gradient problem; ReLU/Leaky ReLU → not an issue** (Figure 7-1).
- Vanishing signs: weights dying to zero, initial layers barely train, model improves very slowly or training stops early.
- Exploding signs: NaN loss/weights, unstable huge loss updates, gradients constantly above 1.
- Vanishing fixes: fewer layers, **ReLU**, **ResNets** (ensemble of smaller networks).
- Exploding fixes: fewer layers / smaller batch size, **L1/L2 regularization**, **gradient clipping** (threshold), **LSTM** for RNNs.

### Conclusion

Vanishing and exploding gradients are two sides of the same training problem in deep networks: gradients that shrink exponentially (sigmoid, very deep nets) stall learning in early layers, while gradients that grow destabilize the whole network. They are detected through weight distributions, loss behavior, and gradient magnitudes, and corrected with ReLU activations, ResNets, fewer layers, regularization, batch-size tuning, gradient clipping, or LSTM for recurrent models.
## 4. ResNet Architecture

### Introduction

Lots of architectures are used for image classification, object detection, face recognition, and so on. They are deep Neural Networks and generate good results for us. But in very deep networks, we encounter the problem of **vanishing gradients**. **Residual Networks or ResNets** solve this problem by using **skip connections**.

### Definition

**ResNet (Residual Network)** is a deep CNN architecture in which each layer's output is added to the output of a much deeper layer through a **skip connection**, allowing networks beyond 100 layers to be trained without the vanishing gradient problem.

- Skip connections take the activation from one layer to a much deeper layer in the network.
- Because of this, we can train even very deep networks — beyond 100 layers.

### Core Concept

- Deep networks were expected to perform better, since initial layers learn basic features and deeper layers learn more advanced features.
- In fact, for a deeper network (like 56 layers deep), the **loss was greater than a network with less (20) layers**.
- This loss is attributed to the problem of vanishing gradients.
- To resolve vanishing gradients, **residual blocks** are introduced, which implement the skip connection (identity mapping).
- Note: generally, models using convolutional and fully connected layers between 16 and 30 give the best results for CNN.

### Architecture/Fields

We examine the **ResNet-34** architecture. The four residual blocks are shown in Figure 7-6 — for each of the plain networks on the left, we have a corresponding block using the skip connection.

```
                 ResNet-34 (complete architecture)
  +--------------------------------------------------+
  | Input image                                      |
  +--------------------------------------------------+
                        |
                        v
  +--------------------------------------------------+
  | Stage 1 residual blocks (plain conv + skip)      |
  |   e.g. 7x7 conv  ->  3x3 conv  + skip add       |
  +--------------------------------------------------+
                        |
                        v
  +--------------------------------------------------+
  | Stage 2 residual blocks                          |
  +--------------------------------------------------+
                        |
                        v
  +--------------------------------------------------+
  | Stage 3 residual blocks                          |
  +--------------------------------------------------+
                        |
                        v
  +--------------------------------------------------+
  | Stage 4 residual blocks                          |
  +--------------------------------------------------+
                        |
                        v
                 Classification output
```

| Component | Role |
|-----------|------|
| Plain network (left in Fig 7-6) | Convolution layers without shortcut (e.g. 7x7 conv → 3x3 conv) |
| Residual block (right in Fig 7-6) | Same convolutions + skip connection adding previous output |
| Skip connection | Shares the previous layer's output two blocks away, bypassing one or more layers |

### Working

1. The input passes through a few initial convolution/pooling layers.
2. It then enters a sequence of residual blocks (stages 1–4 in ResNet-34).
3. Inside each residual block, the input goes through the conv layers **and** is also carried forward directly by the skip connection.
4. The two paths are added, and the result continues to the next block.
5. After the last stage, the network produces the classification output.

### Example

- For the very first block, the plain network has a **7x7 conv layer followed by a 3x3 conv layer**; the corresponding block uses a skip connection.
- The inventors tested the network with **100 and 1000 layers** on the CIFAR dataset.
- An ensemble of residual networks achieved a **3.57% error rate on ImageNet**, securing first place in the **ILSVRC2015** competition.

### Advantages

- Solves the vanishing gradient problem in very deep networks.
- Allows training networks beyond 100 layers without diluting performance.
- Better performance than plain (non-residual) deep networks of comparable design.

### Disadvantages

- Increased complexity of the network compared to shallow networks.
- Needs careful design of residual blocks; poorly designed deep plain networks still degrade.

### Applications

ResNet architectures are used for **image classification, object detection, face recognition**, and other cutting-edge Deep Learning solutions. Variants like **ResNetXt** (which introduced *cardinality* as a hyperparameter) and **DenseNet** explore changes to the original ResNet architecture.

### Important Exam Points

- ResNet = deep CNN that uses **skip connections** to beat vanishing gradients.
- Deeper (56 layers) plain network had greater loss than 20 layers — motivation.
- **ResNet-34** is the reference architecture; its four residual blocks pair with plain blocks.
- Ensemble of ResNets: 3.57% ImageNet error, ILSVRC2015 first place.
- Variants: ResNetXt (cardinality), DenseNet.

### Conclusion

ResNet's residual blocks with skip connections let us train very deep networks (beyond 100 layers) while keeping loss low, which is why ResNet remains one of the most sought-after architectures for cutting-edge Deep Learning solutions.

---

## 5. ResNet and Skip Connections

### Introduction

When we talk about Neural Networks and their fantastic performance, it is immediately attributed to the **depth** of the network — the deeper, the better the accuracy, since initial layers learn basic features and deeper layers learn advanced features. But adding more layers increases complexity, and deeper networks suffered higher loss due to vanishing gradients. **ResNet and skip connections** are the solution.

### Definition

- **Skip connection (shortcut connection):** the connection (gray arrow) that bypasses one or more layers, taking the output of the previous layer directly to a deeper layer.
- It is also called an **identity connection**, as we can learn an identity function from it.
- **Residual block:** a block of layers that implements the skip connection / identity mapping.

### Core Concept

- The intuition: each layer is fed to the next layer **and also directly to the next layers**, skipping between a few layers in between.
- Residual blocks allow training **much deeper** neural networks.
- The identity mapping has **no input parameters of its own**; rather, it takes the output from the previous layer and adds it to the next layer.
- In other words, it acts as a shortcut connection **before the second activation**.
- Because of this shortcut, even deeper networks can be trained **without diluting the performance**. This is the heart of the solution and the reason for its resounding success.

### Residual Block Math

Let `x` be the input to a residual block. The block learns a residual mapping `F(x)` (the output of the stacked conv layers), and the skip connection adds the identity `x`:

```
y = F(x) + x
```

where:

- `F(x)` — the residual mapping learned by the two conv layers inside the block (e.g. `F(x) = W2 · σ(W1 · x)`).
- `x` — the identity (skip) path, added directly.
- `y` — the block output, passed through the second activation and on to the next block.

If the block were a plain network, the output would be just `y = F(x)`; the skip connection contributes the additive identity term `+ x`, which preserves the gradient flow to earlier layers.

### Architecture/Fields

| Path | Composition |
|------|-------------|
| Main path | Conv layer → activation → Conv layer (`F(x)`) |
| Skip path | Identity mapping of `x` (no parameters) |
| Merge | Element-wise addition `F(x) + x`, then second activation |

### Working

1. Take the output of the previous layer as `x`.
2. Pass `x` through the block's conv layers to get `F(x)`.
3. Simultaneously carry `x` forward unchanged through the skip connection.
4. Add them: `y = F(x) + x`.
5. Apply the second activation and propagate to the next block.

In each residual architecture, the skip connection takes the output from the previous layer and shares it **two blocks away** — the core difference from the plain architecture on the left, which boosts the performance for ResNet.

### Workflow Diagram

```
              x (from previous layer)
              |
       +------+---------+
       |               |
       v               |
  +---------+          |
  |  Conv   |          |
  +---------+          |
       |               |
       v               |
  +---------+          |
  |   ReLU  |          |
  +---------+          |
       |               |
       v               |
  +---------+          |
  |  Conv   |          |
  +---------+          |
       |               |
       +<--------------+   <-- skip (shortcut / identity) connection
       |
       v
    ( + )  y = F(x) + x
       |
       v
     ReLU
       |
       v
   output to next block
```

### Example

- In Figure 7-4, the output from the previous layer is passed to the next layer, thereby **skipping a layer in between** — this allows training deeper networks without the problem of vanishing gradients.
- In Figure 7-6, for the very first block the plain network is a **7x7 conv layer followed by a 3x3 conv layer**; the corresponding residual block adds the skip connection over these two layers.

### Python Implementation (Q9)

```python
# Develop a Python code for Implementation of ResNet
import tensorflow as tf
from tensorflow.keras import layers, Model

def residual_block(x, filters, strides=1):
    shortcut = x
    # Main path: two conv layers
    x = layers.Conv2D(filters, (3, 3), strides=strides, padding='same')(x)
    x = layers.BatchNormalization()(x)
    x = layers.ReLU()(x)
    x = layers.Conv2D(filters, (3, 3), padding='same')(x)
    x = layers.BatchNormalization()(x)
    # Skip connection: match dimensions if needed
    if strides != 1 or shortcut.shape[-1] != filters:
        shortcut = layers.Conv2D(filters, (1, 1), strides=strides, padding='same')(shortcut)
        shortcut = layers.BatchNormalization()(shortcut)
    # Identity mapping added before the second activation: y = F(x) + x
    x = layers.Add()([x, shortcut])
    x = layers.ReLU()(x)
    return x

def build_resnet(input_shape=(224, 224, 3), num_classes=1000):
    inputs = layers.Input(shape=input_shape)
    x = layers.Conv2D(64, (7, 7), strides=2, padding='same')(inputs)
    x = layers.BatchNormalization()(x)
    x = layers.ReLU()(x)
    x = layers.MaxPooling2D((3, 3), strides=2, padding='same')(x)
    # Four stages of residual blocks
    for _ in range(3):
        x = residual_block(x, 64)
    x = residual_block(x, 128, strides=2)
    for _ in range(2):
        x = residual_block(x, 128)
    x = residual_block(x, 256, strides=2)
    x = residual_block(x, 512, strides=2)
    x = layers.GlobalAveragePooling2D()(x)
    outputs = layers.Dense(num_classes, activation='softmax')(x)
    return Model(inputs, outputs)

model = build_resnet()
model.compile(optimizer='adam',
              loss='categorical_crossentropy',
              metrics=['accuracy'])
model.summary()
```

The key line is `x = layers.Add()([x, shortcut])` — this is the **skip connection**, i.e. the identity mapping added to the residual output before the second activation.

### Advantages of Skip Connections

- Enable training of much deeper networks (beyond 100 layers).
- No extra parameters for the identity path.
- Prevent dilution of performance as depth increases.

### Important Exam Points

- Skip connection = gateway taking an earlier layer's output to a deeper layer (Fig 7-4).
- Also called **shortcut connection** or **identity connection**.
- Identity mapping has **no input parameters** — it adds the previous layer's output to the next layer, before the second activation.
- Residual block math: **y = F(x) + x**.
- Skip connections share the previous layer's output **two blocks away**.
- ResNet tested at 100 and 1000 layers on CIFAR; 3.57% ImageNet error; ILSVRC2015 winner.

### Conclusion

Skip connections are the heart of ResNets: by adding an identity shortcut `x` to the residual mapping `F(x)`, they keep gradients flowing and make it possible to train very deep networks without vanishing gradients or loss in accuracy.
## 6. Inception Network

### Introduction

Deep Learning is fantastic when it comes to complex tasks, and using stacked convolutional layers we are able to train deep networks. But there are a few challenges with this approach.

### Definition

The **Inception Network** is an architecture family (GoogLeNet/Inception v1, v2, v3) that replaces a fixed kernel size per layer with a module that runs multiple kernel sizes **in parallel** and stacks their outputs.

### Core Concept — Challenges of Stacked Conv Layers

1. Networks become overcomplicated and demand huge computation power.
2. Vanishing and exploding gradient problems are encountered while training the network.
3. Many times, while observing the training and test accuracy, networks overfit and hence are not useful for unseen datasets.
4. Moreover, choosing the best kernel size is a tough decision. A poorly chosen kernel size will lead to ill-fitting results.

### Core Concept — Naïve Inception Module

In the first (naïve) version of the Inception module, three different sizes of convolution are performed in parallel — **1×1, 3×3, and 5×5** — and additionally a **3×3 max pooling** is applied. All the respective outputs are then stacked and fed to the next Inception module.

```
Figure 7-7 (naïve version, left):

                 Input feature map
        +----------+--------+----------+
        |          |        |          |
     1x1 conv    3x3 conv 5x5 conv  3x3 max
                                    pooling
        |          |        |          |
        +----------+---+----+----------+
                       v
              Concatenate outputs
                       v
            Feed to next Inception module
```

### Core Concept — 1×1 Convolution for Dimensionality Reduction

As the computation cost of the naïve version increases, the researchers added an additional **1×1 convolutional layer for dimensionality reduction**. This limits the number of input channels, and 1×1 is less computationally expensive than 3×3 or 5×5. A salient feature is that **the 1×1 convolution is placed after the max pooling layer** as well.

### Core Concept — Why 1×1 Convolutions Help

In deep networks, the number of feature maps increases with the depth of the network:

- If an input image has **three channels** and a 5×5 filter has to be applied, then a 5×5 filter is applied in blocks of **5×5×3**.
- If the input is a block of feature maps from another convolution layer having a **depth of 64**, then a 5×5 filter is applied in **5×5×64** blocks — a computationally challenging task.
- **1×1 filters help in resolving this challenge.**

**Properties of 1×1 convolutions (network-in-network):**

- Very simple to understand and implement.
- Has a single feature/weight of each channel in the input; similar to any other filter, the output is also a single number.
- Can be used anywhere in the network, does **not require any padding**, and generates feature maps with **exactly the same width and height** as the input.
- If the number of channels in the 1×1 convolution is the same as the number of channels in the input image, then the output invariably contains the same number of 1×1 filters, and there 1×1 acts as a **nonlinearity function** (Figure 7-8).
- Useful when we want to **shrink the number of channels** or perform any **feature transformation**, which reduces the computational cost.
- Used in a number of Deep Learning architectures like **ResNet and Inception**.

Example computation (5×5 conv, 48 filters, 14×14×480 input):

| Variant | Computation | Operations |
|---|---|---|
| Without 1×1 as intermediate | (14×14×48) × (5×5×480) | = **112.9 M** |
| With 1×1 as intermediate | (14×14×16) × (1×1×480) + (14×14×48) × (5×5×16) | = 1.5 M + 3.8 M = **5.3 M** — much smaller |

### Important Exam Points

- Inception motivation: overcomplicated networks, huge computation, vanishing/exploding gradients, overfitting, difficulty choosing kernel size.
- Naïve Inception: parallel 1×1, 3×3, 5×5 convs + 3×3 max pooling; outputs stacked.
- Second version: adds 1×1 conv before 3×3/5×5 and **after max pooling** for dimensionality reduction.
- 1×1 conv = network-in-network; shrinks channels, no padding, preserves width/height; acts as nonlinearity when channel count is unchanged.
- Full network using 1×1 dimensionality reduction is called **GoogLeNet**, named as homage to **Yann LeCun**'s pioneering LeNet-5 architecture.

### Conclusion

The Inception Network addresses the overcomplexity, gradient, overfitting, and kernel-size-selection problems of stacked convolutions by running multiple kernel sizes in parallel, with 1×1 convolutions used for cheap dimensionality reduction — the idea on which GoogLeNet and later Inception versions are built.

---

## 7. GoogLeNet Architecture (Inception v1)

### Introduction

Using the second version of the Inception module (with dimensionality reduction), a full network was created which is known as **GoogLeNet** (also called **Inception v1**).

### Definition

**GoogLeNet (Inception v1)** was proposed by researchers at Google (with the collaboration of various universities) in **2014**, in the research paper titled **“Going Deeper with Convolutions”**. This architecture was the winner at the **ILSVRC 2014** image classification challenge, providing a significant decrease in error rate compared to previous winners **AlexNet** (ILSVRC 2012) and **ZF-Net** (ILSVRC 2013), and a significantly less error rate than **VGG** (2014 runner up). It uses techniques such as **1×1 convolutions in the middle of the architecture** and **global average pooling**.

### Core Concept — Architecture Properties

The complete GoogLeNet architecture (Figure 7-9; blocks in **blue** = convolution, **red** = pooling, **yellow** = softmax, **green** = others) has the following properties:

1. The Inception network consists of **concatenated blocks of the Inception module**.
2. There are **nine Inception modules** which have been **stacked linearly**.
3. There are **three softmax branches** (yellow) at different positions. Out of these three, **two are in the middle part of the network acting as auxiliary classifiers**. They ensure that the intermediate features are good for the network to learn and give **regularization effects**.
4. The two softmax compute the **auxiliary loss**. The **net loss is the weighted loss of the auxiliary loss and the real loss**. The auxiliary loss is useful during training and **not considered for the final classification**.
5. It has **27 layers (22 layers + 5 pooling layers)**.
6. There are **close to 5 million parameters** in the network.

```
Figure 7-9 (complete GoogLeNet, block types):

 Input -> 1x1 conv blocks (blue) -> pool (red)
      -> [Inception module] x 9 (green blocks, 1x1/3x3/5x5 + pool, concatenated)
      -> middle softmax branch #1 (yellow)  -> auxiliary loss branch
      -> ... more Inception modules ...
      -> middle softmax branch #2 (yellow)  -> auxiliary loss branch
      -> global average pooling (red) -> final softmax (yellow)

 Net loss = weighted loss of auxiliary losses and real loss.
 Auxiliary losses weighted at 0.3 and dropped at inference.
```

### Core Concept — Auxiliary Classifier for Training

The Inception architecture used some **intermediate classifier branches in the middle of the architecture**; these branches are used **during training only**. These branches consist of:

- a **5×5 average pooling layer with a stride of 3**,
- a **1×1 convolution with 128 filters**,
- **two fully connected layers of 1024 outputs and 1000 outputs**,
- a **softmax classification layer**.

The generated loss of these layers is **added to the total loss with a weight of 0.3**. These layers help in **combating the gradient vanishing problem** and also provide **regularization**.

### Core Concept — Global Average Pooling

In previous architectures such as AlexNet, **fully connected layers** are used at the end of the network. These fully connected layers contain the **majority of parameters**, which increases the computation cost.

In GoogLeNet, a method called **global average pooling** is used at the end of the network. This layer takes a feature map of **7×7 and averages it to 1×1**. This **decreases the number of trainable parameters to 0** and improves the **top-1 accuracy by 0.6%**.

### Architecture/Fields

| Feature | GoogLeNet design |
|---|---|
| Inception modules | 9, stacked linearly |
| Softmax branches | 3 total; 2 auxiliary in the middle |
| Loss | Net loss = weighted auxiliary loss + real loss (auxiliary weight 0.3) |
| Depth | 27 layers (22 conv + 5 pooling) |
| Parameters | ~5 million |
| End of network | Global average pooling (7×7 → 1×1, 0 trainable params) |
| Result | 1st place in ILSVRC 2014, **6.67% top-5 error rate** |

### Workflow Diagram

```
 Input image
     |
     v
 Convolution + pooling blocks
     |
     v
 Inception modules (x 1..4)
     |
     v
 Softmax auxiliary branch 1 --(aux loss, weight 0.3)--+
     |                                                |
 Inception modules (x 5..8)                           |
     |                                                |
     v                                                |
 Softmax auxiliary branch 2 --(aux loss, weight 0.3)--+
     |                                                v
 Inception module (last)                     Net (weighted) loss
     |                                                ^
     v                                                |
 Global average pooling                               |
     |                                                |
     v                                                |
 Final softmax ----------------------------(real loss)-+
```

### Important Exam Points

- GoogLeNet = Inception v1; 2014 paper “Going Deeper with Convolutions”; ILSVRC 2014 winner (6.67% top-5 error).
- 9 Inception modules stacked linearly; 3 softmax branches; 2 auxiliary classifiers in the middle.
- Auxiliary classifiers: 5×5 average pool (stride 3) → 1×1 conv (128 filters) → FC(1024) → FC(1000) → softmax; weighted 0.3 in training; combat vanishing gradient + regularization.
- 27 layers (22 conv + 5 pooling); ~5 million parameters; 1×1 convs + global average pooling.
- Global average pooling maps 7×7 → 1×1, reduces trainable parameters to 0, +0.6% top-1.
- Inception module: 1×1, 3×3, 5×5 convs and 3×3 max pooling performed in parallel; outputs stacked. Filters of different sizes handle objects at **multiple scales** better.

### Conclusion

GoogLeNet (Inception v1) stacks nine Inception modules, uses 1×1 convolutions for dimensionality reduction, two auxiliary softmax classifiers during training, and global average pooling instead of fully connected layers — winning ILSVRC 2014 with 6.67% top-5 error.

---

## 8. Inception v2 Improvements

### Introduction

Inception v1 proved to be a great solution by getting the **first place in ILSVRC2014** with a **6.67% top-5 error rate**. But the researchers did not stop here — they further improved the solution by proposing **Inception v2 and Inception v3**. The motivation was to **improve the accuracy** and **reduce the complexity of the model** and hence the **computation cost**.

### Definition

**Inception v2** is the improved version of the Inception network that reduces computation and increases speed by **factorizing convolutions** and by making the network **wider instead of deeper**.

### Core Concept — Improvement 1: Factorizing 5×5 into Two 3×3

**5×5 convolutions were factored into two 3×3 convolutions.** It was done to improve the **computation speed** and led to **enhanced performance** too. In Figure 7-11, the figure on the left is the original Inception module and the one on the right is the revised Inception module.

```
Figure 7-11:

 Left (original):  one 5x5 conv
 Right (revised):  3x3 conv -> 3x3 conv   (same receptive field, cheaper)
```

### Core Concept — Improvement 2: Factorizing n×n into 1×n and n×1

The second improvement was that the convolutions were factorized such that a filter of **n×n size is changed to a combination of 1×n and n×1** as shown in Figure 7-12. For example, **5×5 is changed to performing 1×5 first and then 5×1**. This further improved the **computation efficiency**.

```
Figure 7-12:  n x n conv  ==  1 x n conv  ->  n x 1 conv
               (e.g., 5x5  =  1x5 then 5x1)
```

### Core Concept — Improvement 3: Wider Instead of Deeper

With an increase in depth, the dimensions reduce and hence there can be a **loss of information**. Hence, an improvement was suggested that the **filter banks were made wider instead of going deeper** as shown in Figure 7-13.

```
Figure 7-13:  deeper model  -> dimensions reduce drastically (loss of info)
              wider  model  -> keep filter banks wider, retain dims
```

### Architecture/Fields

| Property | Inception v2 note |
|---|---|
| 5×5 conv | Factored into two 3×3 convs (faster, better accuracy) |
| n×n conv | Factored into 1×n then n×1 (e.g., 5×5 → 1×5, 5×1) |
| Depth vs width | Filter banks made wider instead of deeper (avoids dimension loss) |
| Depth achieved | Network is **42 layers deep** |
| Computation cost | Only about **2.5× higher** than GoogLeNet; still much more efficient than **VGGNet** |

### Important Exam Points

- Three improvements in Inception v2: (1) 5×5 → two 3×3; (2) n×n → 1×n + n×1; (3) wider instead of deeper.
- Motivation: improve accuracy, reduce model complexity and computation cost.
- 42 layers deep; computation ~2.5× GoogLeNet; more efficient than VGGNet.

### Conclusion

Inception v2 improves on v1 by factorizing convolutions (5×5 into two 3×3; n×n into 1×n and n×1) and by widening filter banks instead of deepening — giving a 42-layer network that is more accurate, faster, and cheaper than GoogLeNet/VGGNet.

---

## 9. Inception v3 and Improvements over Earlier Versions + Python Implementation

### Introduction

Moving ahead, in **Inception v3**, in addition to the preceding (v2) improvements, a significant addition was made.

### Definition

**Inception v3** is the third version of the Inception network that extends v2 with a **regularizing technique called label smoothing**, the **RMSProp optimizer**, and a **batch-normalized auxiliary classifier fully connected layer**.

### Core Concept — Improvements over Earlier Versions

1. **In addition to the preceding (Inception v2) improvements** — factorized convolutions (5×5 → two 3×3; n×n → 1×n and n×1) and wider filter banks — Inception v3 adds:
2. **Label smoothing** — a regularizing technique to tackle **overfitting**. (The mathematical proof is beyond the scope of the book.)
3. **RMSProp was used as an optimizer**.
4. The **auxiliary classifier’s fully connected layer is batch normalized**.

It achieved **3.58% top-5 error on an ensemble of four models**, which is nearly **half of the original GoogLeNet architecture** (6.67%).

### Comparison — GoogLeNet vs Inception v3

| Aspect | GoogLeNet (Inception v1) | Inception v3 |
|---|---|---|
| 5×5 conv | Direct 5×5 | Factorized into two 3×3 |
| n×n conv | Direct | Factorized into 1×n, n×1 |
| Filter banks | Deeper tendency | Wider instead of deeper |
| Regularization of labels | None | Label smoothing |
| Optimizer | (default in v1 setup) | RMSProp |
| Auxiliary classifier FC | Plain FC | Batch normalized |
| Top-5 error | 6.67% | 3.58% (ensemble of 4 models) |

### Where Python Code Comes From (Part-B Q10)

The Unit 5 exam paper asks (Part-B, Question 10): **“Develop a python code for Inception v3.”** The code below is a faithful implementation of the source's description: an Inception module with 1×1, 3×3, 5×5 (factorized), and max pooling branches; auxiliary classifier with a batch-normalized fully connected layer; RMSProp optimizer; and label smoothing in the loss.

### Python Implementation (Inception v3, Q10)

```python
# Python implementation of Inception v3 concepts (Part-B Q10)
# Faithful to Unit 5 source: factorized convs, wider filter banks,
# label smoothing, RMSProp optimizer, batch-normalized auxiliary FC.

import tensorflow as tf
from tensorflow.keras import layers, models

def inception_module(x, f1, f3_red, f3, f5_red, f5, pool_proj):
    # Branch 1: 1x1 conv
    b1 = layers.Conv2D(f1, (1, 1), padding='same', activation='relu')(x)

    # Branch 2: 1x1 -> 3x3
    b2 = layers.Conv2D(f3_red, (1, 1), padding='same', activation='relu')(x)
    b2 = layers.Conv2D(f3, (3, 3), padding='same', activation='relu')(b2)

    # Branch 3: 1x1 -> 5x5, factorized as two 3x3 convs (Inception v2 idea)
    b3 = layers.Conv2D(f5_red, (1, 1), padding='same', activation='relu')(x)
    b3 = layers.Conv2D(f5, (3, 3), padding='same', activation='relu')(b3)
    b3 = layers.Conv2D(f5, (3, 3), padding='same', activation='relu')(b3)

    # Branch 4: max pooling -> 1x1 conv (dimensionality reduction)
    b4 = layers.MaxPooling2D((3, 3), strides=(1, 1), padding='same')(x)
    b4 = layers.Conv2D(pool_proj, (1, 1), padding='same', activation='relu')(b4)

    return layers.Concatenate()([b1, b2, b3, b4])

def auxiliary_classifier(x, num_classes, aux_weight=0.3):
    # Branch used only during training
    x = layers.AveragePooling2D((5, 5), strides=3)(x)
    x = layers.Conv2D(128, (1, 1), padding='same', activation='relu')(x)
    x = layers.Flatten()(x)
    x = layers.Dense(1024, activation='relu')(x)
    # Batch-normalized fully connected layer (Inception v3 improvement)
    x = layers.Dense(num_classes)(x)
    x = layers.BatchNormalization()(x)
    x = layers.Activation('softmax')(x)
    return x

def build_inception_v3(input_shape=(224, 224, 3), num_classes=1000):
    inp = layers.Input(shape=input_shape)
    x = layers.Conv2D(64, (7, 7), strides=2, padding='same', activation='relu')(inp)
    x = layers.MaxPooling2D((3, 3), strides=2, padding='same')(x)

    x = inception_module(x, 64, 96, 128, 16, 32, 32)
    x = inception_module(x, 128, 128, 192, 32, 96, 64)

    # Auxiliary classifier branch (training only)
    aux_out = auxiliary_classifier(x, num_classes)

    x = layers.MaxPooling2D((3, 3), strides=2, padding='same')(x)
    x = inception_module(x, 192, 96, 208, 16, 48, 64)

    # Global average pooling instead of large FC layers (GoogLeNet feature)
    x = layers.GlobalAveragePooling2D()(x)
    out = layers.Dense(num_classes, activation='softmax')(x)

    model = models.Model(inp, [out, aux_out])
    return model

num_classes = 1000
model = build_inception_v3(num_classes=num_classes)

# RMSProp optimizer (Inception v3 improvement)
model.compile(
    optimizer=tf.keras.optimizers.RMSprop(learning_rate=0.001),
    loss=tf.keras.losses.CategoricalCrossentropy(label_smoothing=0.1),  # label smoothing
    metrics=['accuracy'],
    loss_weights=[1.0, 0.3]   # weighted real loss + auxiliary loss
)

model.summary()
# during training both losses apply; auxiliary branch is dropped at inference
```

### Important Exam Points

- Inception v3 = v2 improvements (5×5 → two 3×3; n×n → 1×n, n×1; wider not deeper) **plus**:
  - **label smoothing** (regularization against overfitting),
  - **RMSProp optimizer**,
  - **auxiliary classifier FC layer batch normalized**.
- Achieved **3.58% top-5 error on an ensemble of four models** — nearly half of GoogLeNet's 6.67%.
- Python code (Part-B Q10) must reflect: Inception module with parallel 1×1/3×3/5×5/maxpool branches, factorized 5×5 → two 3×3, global average pooling, auxiliary classifier (used in training, weighted 0.3), RMSProp, label smoothing.

### Conclusion

Inception v3 layers label smoothing, RMSProp, and a batch-normalized auxiliary classifier FC layer on top of v2's factorized convolutions and wider filter banks, reaching 3.58% top-5 error (ensemble of four) — nearly half the original GoogLeNet. A faithful Python implementation uses a parallel-branch Inception module with two 3×3 factorization, global average pooling, an auxiliary classifier, RMSProp, and label smoothing in the loss.
## 10. Comparison: ResNet vs Inception (GoogLeNet family)

### Introduction

Both ResNet and the Inception/GoogLeNet family are advanced, most sought-after deep network architectures for cutting-edge Deep Learning solutions, and both address the same core enemy — vanishing/exploding gradients, overfitting, and growing computation cost as networks get deeper. However, they solve these problems with fundamentally different ideas: **ResNet with skip connections** and **Inception with parallel multi-scale modules**.

### Definition

- **ResNet (Residual Network):** a deep CNN that adds a **skip connection (shortcut/identity connection)** around layers so that each block learns a residual mapping instead of the full function — enabling networks of 100+ or even 1000 layers.
- **Inception / GoogLeNet family (v1, v2, v3):** a network built from stacked **Inception modules** that run **multiple convolution sizes (1×1, 3×3, 5×5) and max pooling in parallel** at the same input, then concatenate the outputs.

### Core Concept — Key Idea

| Aspect | ResNet | Inception / GoogLeNet |
|---|---|---|
| Core idea | Let the network learn residual functions `F(x) + x` via a skip connection | Run filters of different sizes in parallel and concatenate outputs — handle objects at multiple scales |
| What it adds per block | Identity mapping bypassing one or two layers | 1×1, 3×3, 5×5 convs + 3×3 max pool, outputs stacked |
| Why 1×1 convolution matters | Used to shrink channels and reduce cost | Central building block: reduces input channels before 3×3/5×5, cutting computation (network-in-network) |
| Depth philosophy | Make the network deeper without diluting performance (56-layer net was underperforming 20-layer net before ResNet) | Make the network wider instead of deeper; ~42 layers in v2/v3 |
| Overfitting control | Ensemble of residual networks | Auxiliary softmax classifiers (two branches, weighted loss) + in v3, label smoothing and batch-normalized auxiliary FC layer |
| Optimization | ResNets achieve lesser loss than shallow networks despite being deeper | v3 uses RMSProp optimizer; auxiliary loss combats vanishing gradient during training |

### Skip Connections vs Inception Modules

| | Skip Connection (ResNet) | Inception Module (GoogLeNet) |
|---|---|---|
| What it is | Output of a previous layer is added directly to a layer two blocks away (identity/shortcut connection before the second activation) | A block in which 1×1, 3×3, 5×5 convolutions and 3×3 max pooling are performed **in parallel** on the same input |
| Purpose | Protect gradient flow — deeper networks train without vanishing gradients | Multi-scale feature extraction; then 1×1 dimensionality reduction (after max pooling too) limits input channels |
| Effect on depth | Allows very deep networks (100, 1000 layers tested on CIFAR) | Nine Inception modules stacked linearly; GoogLeNet has 27 layers (22 conv + 5 pooling) |
| Cost control | Shortcut has no input parameters of its own — learns an identity function | 1×1 convolutions shrink channels (e.g. 5×5 filter applied on 5×5×3 or 5×5×64 blocks becomes cheap) |

### Training Benefits

| Benefit | ResNet | Inception / GoogLeNet |
|---|---|---|
| Vanishing gradient | Solved by skip connections — the shortcut passes gradients directly, so initial layers keep training | Auxiliary softmax branches (two in the middle, weighted loss) ensure intermediate features are good and give regularization |
| Deeper networks | 100/1000-layer networks trainable; loss does not increase with depth | Deeper nets practical via 1×1 channel reduction; v2 made wider instead of deeper (dimensions reduce drastically with depth) |
| Computation efficiency | Enables depth without accuracy dilution | GoogLeNet: ~5 million parameters, less than VGGNet; v2 cost only ~2.5× GoogLeNet despite 42 layers |
| Overfitting | Ensemble of residual networks | Label smoothing (v3 regularizing technique), auxiliary loss |

### Performance From the Source

| Model | Result |
|---|---|
| ResNet (ensemble of residual networks) | **3.57% error rate on ImageNet** — first place in the ILSVRC2015 competition; network tested with 100 and 1000 layers on CIFAR |
| GoogLeNet / Inception v1 | **6.67% top-5 error rate** — first place in ILSVRC2014; significantly less error than previous winners AlexNet (ILSVRC 2012) and ZF-Net (ILSVRC 2013) |
| Inception v3 | **3.58% top-5 error on an ensemble of four models** — nearly half of the original GoogLeNet |
| Inception v2 | 5×5 convs factored into two 3×3 convs; n×n factored into 1×n + n×1; wider filter banks — better speed and accuracy; ~2.5× GoogLeNet compute, much more efficient than VGGNet |

### Important Exam Points

- ResNet's heart is the **skip/shortcut/identity connection**; Inception's heart is the **parallel multi-size convolution module with 1×1 reduction**.
- Both use **1×1 convolutions** for channel reduction and lower computation.
- ResNet: 3.57% ImageNet error, ILSVRC2015 winner. GoogLeNet v1: 6.67% top-5 error, ILSVRC2014 winner. Inception v3: 3.58% top-5 error (ensemble of four), RMSProp + label smoothing + batch-normalized auxiliary FC.
- Both fight vanishing gradients: ResNet via skip connections, GoogLeNet via auxiliary classifiers.

### Conclusion

ResNet and Inception/GoogLeNet both enable very deep networks, but by different means — ResNet keeps gradient flow alive through identity skip connections, while Inception captures multi-scale features through parallel kernels made affordable by 1×1 reductions and auxiliary-classifier training. ResNet won ILSVRC2015 (3.57% error), GoogLeNet won ILSVRC2014 (6.67% top-5 error), and Inception v3 improved further to 3.58% top-5 error with label smoothing and RMSProp.

---

## 11. Important 15-Mark Question Priorities

| Rank | Potential 15-Mark Question | Priority |
|---:|---|:---:|
| **1** | **Explain ResNet architecture and skip connections in detail.** | ⭐⭐⭐⭐⭐ |
| **2** | **Explain Vanishing Gradient and Exploding Gradient problems, their causes, effects and solutions.** | ⭐⭐⭐⭐⭐ |
| **3** | **Explain Inception Network and GoogLeNet architecture in detail.** | ⭐⭐⭐⭐⭐ |
| **4** | **Explain the improvements introduced in Inception v2.** | ⭐⭐⭐⭐⭐ |
| **5** | **Explain Inception v3 and its improvements over earlier Inception versions.** | ⭐⭐⭐⭐⭐ |
| **6** | **Discuss Video Analytics and its various use cases.** | ⭐⭐⭐⭐ |
| **7** | **Explain Video Processing in detail.** | ⭐⭐⭐⭐ |
| **8** | **Illustrate ResNet and skip connections with a suitable architecture diagram.** | ⭐⭐⭐⭐ |
| **9** | **Develop Python code for implementation of ResNet.** | ⭐⭐⭐ |
| **10** | **Develop Python code for Inception v3.** | ⭐⭐⭐ |
