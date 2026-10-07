# CCS349 Image and Video Analytics — Unit 2 Study Material

> Exam-oriented notes for Unit 2: Image Pre-Processing (smoothing, edge detectors, zero-crossings, scale, Canny, parametric edge models, multispectral edges, frequency-domain pre-processing, line detection, image restoration).

## Contents

1. [Image Smoothing Techniques](#1-image-smoothing-techniques)
2. [Edge Detection](#2-edge-detection)
3. [Canny Edge Detection Algorithm](#3-canny-edge-detection-algorithm)
4. [Frequency-Domain Image Pre-Processing](#4-frequency-domain-image-pre-processing)
5. [Image Restoration Techniques](#5-image-restoration-techniques)
6. [Zero-Crossing-Based Edge Detection Using the Second Derivative](#6-zero-crossing-based-edge-detection-using-the-second-derivative)
7. [Gradient-Based Edge Detectors](#7-gradient-based-edge-detectors)
8. [Parametric Edge Models](#8-parametric-edge-models)
9. [Edge Detection in Multispectral Images](#9-edge-detection-in-multispectral-images)
10. [Scale in Image Processing](#10-scale-in-image-processing)

---

## 1. Image Smoothing Techniques

### Introduction

Local pre-processing smooths an image to suppress noise or small intensity fluctuations. Since smoothing is the opposite of edge enhancement, a key problem is suppressing noise without blurring sharp edges.

### Definition

**Image smoothing** uses redundancy in image data to replace each pixel by a local average (or other robust statistic) of its neighborhood, suppressing high-frequency noise. Formally it is a **linear or non-linear convolution** with a mask over a small neighborhood O.

### Core Concept

- Noise is often high-frequency in nature; smoothing ≈ suppression of high frequencies in the Fourier domain.
- Blurring of edges is the main side-effect; edge-preserving methods average **only pixels with similar properties** to the current pixel.
- Local smoothing removes impulse noise and thin stripes, but not large blobs or thick stripes (those need image restoration).
- Statistical basis: averaging n independent measurements with zero-mean noise of std σ gives noise std σ/√n (central limit theorem).

### Architecture/Fields

| Method | Type | Edge preservation | Complexity |
|--------|------|-------------------|------------|
| Averaging | Linear | Poor | Low |
| Gaussian filtering | Linear | Moderate | Low (separable) |
| Limited-data-validity | Non-linear | Good | Medium |
| Inverse-gradient averaging | Non-linear | Good | Medium |
| Rotating-mask averaging | Non-linear | Very good | High |
| Median filtering | Non-linear (rank filter) | Very good | High |

### Working

1. Select a neighborhood (mask) around pixel g(i, j).
2. Compute a local statistic (mean, weighted mean, median, etc.).
3. Replace g(i, j) by that statistic.
4. Slide the mask over the whole image.

### Algorithm

**Averaging with 3×3 mask:**

```
for each pixel (i,j):
    f(i,j) = (1/9) * sum of g over 3x3 neighborhood
```

Averaging mask (3×3):

```
h = (1/9) * | 1 1 1 |
            | 1 1 1 |
            | 1 1 1 |
```

Gaussian averaging via separable 1D kernels (binomial, from Pascal's triangle):

```
5x5 binomial mask rows: [1 4 6 4 1]/16  (1D), applied horizontally then vertically
5x5 = h1 * h2^T, e.g. h1 = [1 4 6 4 1]/16 (vertical), h2 = [1 4 6 4 1]/16 (horizontal)
```

**Averaging with limited data validity:**

```
for each pixel (m,n):
    compute average only over pixels (i,j) whose gray level lies in valid interval [min,max]
    f(m,n) = (1/N) * sum of valid g(i,j),  N = number of valid pixels
```

**Rotating-mask smoothing:**

```
Algorithm 5.2:
1. Consider each image pixel (i,j).
2. Calculate dispersion σ² for all possible mask rotations about (i,j).
3. Choose the mask with minimum dispersion.
4. Assign to f(i,j) the average brightness in the chosen mask.
```

**Median filtering:**

```
1. Collect m×n pixels in the window.
2. Sort them.
3. f(i,j) = middle (median) value.
Use a moving-window running median to avoid re-sorting (Huang et al.).
```

### Workflow Diagram

```
 Input image g(i,j)
        |
        v
 +---------------+     (a) choose neighborhood/mask
 | Select window |
 +---------------+
        |
        v
 +---------------------------+
 | Compute local statistic  |  mean | weighted mean | median |
 +---------------------------+
        |
        v
 Edge-preserving? --yes--> restrict to similar pixels / min-dispersion mask
        |
        v
 Output image f(i,j)
```

### Example

Image with 14% impulse noise (salt-and-pepper): a 3×3 median filter removes the dots while keeping edges sharp; a 3×3 averaging filter blurs the edges in addition to smoothing noise.

### Advantages

- Average filtering: simple, fast, separable.
- Gaussian: smooth kernel, minimal ringing, natural noise model (Gaussian).
- Limited-validity / inverse-gradient / rotating-mask: preserve edges.
- Median: excellent for impulse (salt-and-pepper) noise, preserves edges and corners (with shaped neighborhoods).

### Disadvantages

- Averaging/Gaussian: blur edges, lose fine detail.
- Rotating-mask: slow, iterative, mask size affects convergence.
- Median: expensive sorting per window; damages thin lines/sharp corners in rectangular windows.

### Applications

- Denoising before edge detection/segmentation.
- Impulse-noise removal in medical and consumer imaging.
- Preprocessing for OCR, face detection, machine vision.

### Comparison

| Feature | Averaging | Gaussian | Median | Rotating-mask |
|---------|-----------|----------|--------|---------------|
| Type | Linear | Linear | Non-linear | Non-linear |
| Impulse noise | Poor | Poor | Excellent | Good |
| Edge blur | High | Medium | Low | Low |
| Iteration | No | No | Optional | Yes |
| Cost | Low | Low (separable) | Medium | High |

### Important Exam Points

- Averaging mask coefficients sum to 1; larger masks → more blur (Fig. 5.9).
- Gaussian/Butterworth filters minimize spurious oscillations (gradual decay to zero at window edges).
- Separable filtering: 5×5 direct = 25 mults + 24 adds; separable = 10 mults + 8 adds.
- Limited-validity averaging: replace only pixels with invalid gray levels by neighborhood average.
- Inverse-gradient δ ∈ (0, 2]; smaller at edges; δ = 2 when g(m,n) = g(i,j).
- Rotating-mask: choose 3×3 mask (among 8 rotated + center) with minimum dispersion σ², then average.
- Median filtering is a rank filter; generalizes to min/max (erosion/dilation for grayscale).
- Noise std after averaging n samples: σ/√n.

### Conclusion

Image smoothing suppresses noise via local averaging but must preserve edges; edge-preserving variants (limited-validity, inverse-gradient, rotating-mask, median) trade computation for sharpness, and median filtering is the standard choice for impulse noise.

---

## 2. Edge Detection

### Introduction

Edges are pixels where image brightness changes abruptly; they correspond to object boundaries and are the most informative features for segmentation, recognition, and understanding.

### Definition

An **edge** is a local property of a pixel computed from the image function f(x, y) in its neighborhood. It is a **vector** with two components: **magnitude** (gradient length) and **direction** (perpendicular-ish to gradient direction).

### Core Concept

- Gradient **∇g** points in the direction of maximum brightness growth; edge direction φ is the gradient direction ψ rotated by 90°.
- Edge magnitude = |∇g|; edges are often invariant to illumination and viewpoint changes.
- First-derivative (gradient) operators detect strong responses at edges; second-derivative (Laplacian) highlights rapid changes.
- Linear operators are convolution masks; noise also increases (noise is usually high-frequency), so detectors must trade sensitivity vs. noise immunity.

Gradient magnitude and direction:

```
|∇g| = sqrt( (∂g/∂x)^2 + (∂g/∂y)^2 )
ψ = arctan( (∂g/∂y) / (∂g/∂x) )
edge direction φ = ψ - 90°
```

Laplacian:

```
∇²g = ∂²g/∂x² + ∂²g/∂y²
```

### Architecture/Fields

| Category | Operators | Derivative |
|----------|-----------|------------|
| Gradient (1st derivative) | Roberts, Prewitt, Sobel, Canny | 1st |
| Second-derivative | Laplacian, LoG (Marr-Hildreth) | 2nd |
| Zero-crossing | Laplacian of Gaussian | 2nd |
| Parametric models | Facet models | Modeled derivative |
| Multi-band | Multispectral edge detectors | Vector gradient |

### Working

1. Compute partial derivatives with convolution masks.
2. Compute gradient magnitude and direction.
3. Threshold to mark edge pixels.
4. Optional: thinning, hysteresis, linking.

### Algorithm

```
for each pixel (i,j):
    Gx = convolve(g, horizontal mask)
    Gy = convolve(g, vertical mask)
    mag = sqrt(Gx^2 + Gy^2)   (or |Gx| + |Gy|)
    dir = arctan(Gy/Gx)
    if mag > T: edge pixel
```

Sobel masks:

```
Gx = | -1 0 1 |     Gy = | -1 -2 -1 |
     | -2 0 2 |          |  0  0  0 |
     | -1 0 1 |          |  1  2  1 |
```

Prewitt masks:

```
Gx = | -1 0 1 |     Gy = | -1 -1 -1 |
     | -1 0 1 |          |  0  0  0 |
     | -1 0 1 |          |  1  1  1 |
```

Roberts masks (2×2):

```
Gx = | 1   0 |     Gy = | 0   1 |
     | 0  -1 |          | -1  0 |
```

Laplacian mask:

```
|  0  1  0 |
|  1 -4  1 |
|  0  1  0 |
```

### Workflow Diagram

```
g(x,y) ──> conv with Gx ──┐
        └> conv with Gy ──┴─> magnitude, direction ──> threshold ──> edge map
```

### Example

A step edge g(x) = 0 for x<10, 255 for x≥10: gradient magnitude peaks at x=10 (edge), zero elsewhere; Laplacian gives positive and negative lobes around the edge with a zero-crossing at the edge.

### Advantages

- Simple local operators, fast, easy to implement.
- Reduce image to essential boundary information for recognition.
- Gradient direction gives boundary orientation (useful for linking).

### Disadvantages

- Sensitive to noise (differentiation amplifies high frequencies).
- Edge maps may be thick, broken, or have double edges.
- Threshold selection is difficult.

### Applications

- Segmentation, object recognition, OCR, medical image analysis, stereo vision, lane detection in ADAS.

### Comparison

| Operator | Derivative | Mask size | Noise immunity | Cost |
|----------|------------|-----------|----------------|------|
| Roberts | 1st | 2×2 | Low | Low |
| Prewitt | 1st | 3×3 | Medium | Low |
| Sobel | 1st | 3×3 | Medium-high | Low |
| Laplacian | 2nd | 3×3 | Low | Low |
| Canny | 1st + NMS | 5×5 | High | High |

### Important Exam Points

- Edges = abrupt brightness change; gradient points to maximum intensity change; edge direction is perpendicular to gradient.
- Gradient magnitude = √(Gx²+Gy²); direction ψ = arctan(Gy/Gx).
- Laplacian is rotation invariant, same properties in all directions.
- Image sharpening: f = g − C·S, where S is Laplacian-based "sheerness".
- Derivative of harmonic sin(nx) is n cos(nx): higher frequency → larger derivative (sharpening = high-frequency emphasis).

### Conclusion

Edge detection finds abrupt brightness changes via first/second derivatives of f(x,y); gradient operators give magnitude and direction, Laplacian gives isotropic 2nd-derivative response, and all edge detectors trade off edge strength, noise immunity, and localization.

---

## 3. Canny Edge Detection Algorithm

### Introduction

Canny's edge detector (1986) is optimal in the sense of satisfying three criteria: good detection (low error rate), good localization (edge points well-localized), and single response (one edge point per edge).

### Definition

The **Canny edge detector** is a multi-stage algorithm: Gaussian smoothing → gradient computation → non-maximum suppression → double thresholding → hysteresis edge tracking.

### Core Concept

- Gaussian smoothing reduces noise before differentiation.
- Gradient magnitude and direction identify candidate edges.
- Non-maximum suppression thins ridges to single pixels.
- Double threshold + hysteresis links strong and weak edges, rejecting isolated weak responses.

### Architecture/Fields

| Stage | Operation | Purpose |
|-------|-----------|---------|
| 1 | Gaussian filter G_σ(x,y) | noise suppression |
| 2 | gradient operators Gx, Gy | edge strength + direction |
| 3 | non-maximum suppression | edge thinning |
| 4 | double threshold (T_high, T_low) | strong/weak classification |
| 5 | hysteresis | link weak to strong |

Gaussian:

```
G(x,y) = (1/(2πσ²)) · e^(-(x²+y²)/(2σ²))
```

### Working

1. Smooth image with Gaussian filter.
2. Compute partial derivatives (Sobel masks) → magnitude M and angle θ.
3. Round θ to nearest of {0°, 45°, 90°, 135°}; suppress non-maximal gradient points along θ.
4. Apply high and low thresholds: M > T_high = strong edge; T_low < M < T_high = weak; M < T_low = rejected.
5. Track weak edges: keep weak edge points connected (8-connected) to strong edge points.

### Algorithm

```
Canny(g):
  1: g'  <- GaussianSmooth(g, σ)
  2: Gx  <- g' * Sx ; Gy <- g' * Sy          (Sobel)
  3: M   <- sqrt(Gx² + Gy²) ; θ <- atan2(Gy, Gx)
  4: M'  <- NonMaxSuppression(M, θ)
  5: Estrong <- {p : M'(p) > T_high}
     Eweak   <- {p : T_low < M'(p) < T_high}
  6: E <- Estrong ∪ {p ∈ Eweak : p 8-connected to Estrong}
```

### Workflow Diagram

```
Input image
    |
    v
[1] Gaussian smoothing  (blur noise)
    |
    v
[2] Gradient: Gx, Gy → M, θ
    |
    v
[3] Non-maximum suppression (thin edges)
    |
    v
[4] Double thresholding (T_high / T_low)
    |
    v
[5] Hysteresis linking (weak ← strong)
    |
    v
Edge map
```

### Example

Noisy step edge: after Gaussian smoothing, gradient peaks; NMS keeps only the ridge at the edge; double threshold marks the peak as strong and adjacent pixels as weak; hysteresis keeps them, producing a clean 1-pixel edge.

### Advantages

- Good detection (suppresses noise via Gaussian).
- Good localization (NMS + accurate gradient).
- Single response to one edge (thin, well-connected contours).
- Parameters σ, T_high, T_low are tunable for different scales.

### Disadvantages

- Computationally expensive (Gaussian + NMS + hysteresis).
- Sensitive to parameter choices.
- May miss faint or low-contrast edges (weak edges rejected if not connected to strong).
- Gaussian smoothing can blur closely spaced edges.

### Applications

- Lane/robot vision, object recognition, OCR, segmentation, medical imaging, industrial inspection.

### Comparison

| Feature | Roberts | Sobel | Laplacian | Canny |
|---------|---------|-------|-----------|-------|
| Noise immunity | Low | Medium | Low | High |
| Localization | Good | Medium | Poor | Good |
| Edge thinning | No | No | No | Yes (NMS) |
| Hysteresis | No | No | No | Yes |
| Speed | Fast | Fast | Fast | Slower |

### Important Exam Points

- Canny criteria: detection = maximize SNR; localization = edges detected close to true location; single edge response = one pixel per edge.
- Five stages: smoothing → gradient → NMS → double threshold → hysteresis.
- Direction quantized to 4 orientations (0°, 45°, 90°, 135°).
- T_high/T_low ratio typically 2:1; σ controls scale.
- NMS compares gradient magnitude with 2 neighbors along the gradient direction.

### Conclusion

Canny edge detection is a multi-stage, optimized algorithm combining Gaussian smoothing, gradient-based detection, non-maximum suppression, double thresholding, and hysteresis, giving thin, well-localized, noise-robust edges.

---

## 4. Frequency-Domain Image Pre-Processing

### Introduction

Instead of spatial convolution, filtering can be done in the frequency domain by multiplying the Fourier transform of the image by a filter function H(u, v).

### Definition

**Frequency-domain filtering** computes the 2D DFT of the image, multiplies by a filter transfer function H(u,v), and inverse-transforms:

```
F(u,v) = DFT{f(x,y)}
G(u,v) = H(u,v) · F(u,v)
g(x,y) = IDFT{G(u,v)}
```

### Core Concept

- Low frequencies → smooth/constant regions; high frequencies → edges, details, noise.
- **Low-pass filter**: keep low frequencies, attenuate high → smooths/blurs image (noise reduction).
- **High-pass filter**: keep high frequencies, attenuate low → sharpens/edges, emphasizes details.
- **Band-pass filter**: keeps a frequency ring, rejects both low and high → isolates features of a certain scale/period.
- Periodic noise appears as isolated spikes in the spectrum, easily removed by notch filters.

Distance from origin: D(u,v) = sqrt((u-u0)² + (v-v0)²), u0 = v0 = N/2.

### Architecture/Fields

| Filter | H(u,v) shape | Effect |
|--------|--------------|--------|
| Ideal low-pass (ILPF) | 1 inside D0, 0 outside | Smoothing + ringing |
| Butterworth low-pass (BLPF) | smooth roll-off | Smooth, less ringing |
| Gaussian low-pass (GLPF) | e^(-D²/2D0²) | Very smooth, no ringing |
| Ideal high-pass | 1 outside D0, 0 inside | Edge enhancement + ringing |
| Butterworth high-pass | smooth transition | Sharpening |
| Gaussian high-pass | 1 - e^(-D²/2D0²) | Sharpening |
| Band-pass | ring kept | Feature isolation |
| Band-stop/notch | ring rejected | Periodic noise removal |

Ideal low-pass:

```
H(u,v) = 1   if D(u,v) ≤ D0
       = 0   otherwise
```

Butterworth low-pass:

```
H(u,v) = 1 / (1 + [D(u,v)/D0]^(2n))
```

Gaussian low-pass:

```
H(u,v) = e^(-D(u,v)² / (2 D0²))
```

### Working

1. Pad image to avoid wraparound; compute DFT F(u,v).
2. Construct H(u,v) (LP/HP/BP).
3. Multiply pixel-wise: G = H·F.
4. Inverse DFT to get filtered image.

### Algorithm

```
freq_filter(f):
  F = FFT(f)
  F = fftshift(F)               # center zero-frequency
  H = build_filter(type, D0)
  G = H .* F
  g = real(IFFT(ifftshift(G)))
```

### Workflow Diagram

```
f(x,y) ──FFT──> F(u,v) ──×H(u,v)──> G(u,v) ──IFFT──> g(x,y)
                        ^
                        |
              low-pass / high-pass / band-pass
```

### Example

Gaussian low-pass filter: keeps gradual image variations, blurs sharp edges; Gaussian high-pass (1 − GLPF): keeps edges and texture, suppresses smooth background.

### Advantages

- Easier to design sharp/custom filters (ideal, Butterworth, Gaussian).
- Convolution in space = multiplication in frequency (often faster for large masks).
- Periodic noise removal with notch filters.

### Disadvantages

- Requires padding and FFT (complexity, boundary effects).
- Ideal filters cause ringing (Gibbs phenomenon).
- Less intuitive spatial localization of edges.

### Applications

- Image smoothing/blurring, sharpening, periodic noise removal, MRI/CT enhancement, satellite image processing, texture analysis.

### Comparison

| Feature | Ideal LPF | Butterworth LPF | Gaussian LPF |
|---------|-----------|-----------------|--------------|
| Transition | abrupt | smooth | very smooth |
| Ringing | severe | moderate | none |
| Parameters | D0 | D0, n | D0 |
| Use | teaching | general | most common |

| Feature | Spatial averaging | Low-pass frequency filtering |
|---------|-------------------|------------------------------|
| Domain | Spatial | Frequency |
| Operation | Convolution mask | Multiply by H(u,v) |
| Effect | Smooth/blur | Attenuate high frequencies |
| Cost | O(N²k²) | O(N² log N) |

### Important Exam Points

- Low-pass = smoothing; high-pass = sharpening/edges; band-pass = keeps a frequency band.
- H(u,v): ILPF sharp cutoff D0; BLPF order n controls sharpness; GLPF σ (or D0).
- Centered DFT: F(u,v) shifted so zero-frequency is at (N/2, N/2).
- Ideal HPF ≈ 1 − ILPF; Gaussian HPF = 1 − GLPF.
- High-frequency emphasis filtering: multiply by D^n or add k·high-pass to enhance edges.

### Conclusion

Frequency-domain pre-processing filters images by shaping the magnitude spectrum with LP/HP/BP transfer functions, offering intuitive control of which spatial-frequency content (smooth regions vs. edges/noise) is kept.

---

## 5. Image Restoration Techniques

### Introduction

Image restoration aims to recover the original image from a degraded observation (blur, noise, camera motion). It differs from pre-processing/smoothing: smoothing is a general denoising/blurring operation, whereas restoration uses a model of the degradation.

### Definition

**Image restoration** estimates the original image f from the observed degraded image g given a degradation model, typically:

```
g(x,y) = h(x,y) ∗ f(x,y) + ν(x,y)
```

or in frequency domain:

```
G(u,v) = H(u,v) F(u,v) + N(u,v)
```

where h is the point-spread function (PSF) of the blur and ν is noise.

### Core Concept

- Restoration is a **deterministic, model-based inverse problem**; smoothing is a heuristic local operation.
- The degradation model (H) must be known or estimated (blind deconvolution if not).
- Restoration methods: inverse filtering, Wiener filtering, regularized/constrained least squares, iterative (Richardson–Lucy, Landweber), median restoration for impulse noise.

Difference table:

| Aspect | Image smoothing / pre-processing | Image restoration |
|--------|----------------------------------|-------------------|
| Goal | Suppress noise / improve appearance | Recover original image |
| Model | No explicit degradation model | Uses degradation model H and noise |
| Method | Local averaging, median, masks | Inverse/Wiener/iterative deconvolution |
| Result | Blurred/smoothed image (edges blurred) | Deblurred, sharper image |
| Noise | Often removes noise (low frequencies) | Balances noise amplification vs. deblurring |

### Architecture/Fields

| Technique | Idea | Formula |
|-----------|------|---------|
| Inverse filtering | F = G/H | sensitive to zeros of H |
| Wiener filtering | F = H*(u,v)/[|H|² + Sn/Sf] · G | optimal MMSE |
| Constrained least squares | minimize ||Qf||² subject to data | regularization λ |
| Richardson–Lucy | iterative ML deconvolution | f_{k+1} = f_k [ (g/(h∗f_k)) ∗ ȟ ] |
| Median restoration | median filter for impulse noise | special case for salt-pepper |

Wiener filter:

```
F̂(u,v) = [ H*(u,v) / ( |H(u,v)|² + K ) ] G(u,v)
K = Sn(u,v) / Sf(u,v)   (noise-to-signal power ratio)
```

### Working

1. Model the degradation: g = h ∗ f + ν (identify H).
2. Transform to frequency domain: G = H F + N.
3. Estimate F with a restoration filter (inverse/Wiener/regularized).
4. Inverse transform to get restored image.
5. Optional: iterate (Richardson–Lucy) to minimize noise amplification.

### Algorithm

```
WienerRestore(g, H, Sn, Sf):
  G = FFT(g)
  F_est = H* / (|H|^2 + Sn/Sf) .* G
  f = real(IFFT(F_est))
```

### Workflow Diagram

```
Degraded g ──FFT──> G ──×R(u,v)──> F_est ──IFFT──> restored f
                        ^
                   R = H*/(|H|²+K)
                   (Wiener/inverse/regularized)
```

### Example

Motion-blurred image with known blur kernel (e.g., horizontal motion of length L): Wiener deconvolution divides by H(u,v) except where |H| is small, producing a sharper image than simple averaging.

### Advantages

- Recovers details lost by blur/noise; better than smoothing when degradation model is known.
- Wiener filter is optimal (minimum mean-square error) for stationary signals.
- Iterative methods handle boundary and Poisson noise (Richardson–Lucy).

### Disadvantages

- Requires accurate degradation model (H) and noise statistics.
- Inverse filtering amplifies noise where H is small (zeros).
- Ill-posed: small errors in H cause large artifacts; needs regularization.
- Computationally intensive; artifacts (ringing) remain.

### Applications

- Deblurring motion/out-of-focus images, medical imaging (CT/MRI), surveillance, astronomy (telescope deblurring), document restoration.

### Comparison

| Method | Model needed | Noise behavior | Cost |
|--------|--------------|----------------|------|
| Inverse filter | H | Noise amplified | Low |
| Wiener filter | H, Sn/Sf | Balanced | Medium |
| Constrained LS | H, prior | Regularized | Medium-high |
| Richardson–Lucy | H | ML estimate | High (iterative) |
| Median (impulse) | impulse noise | Good for salt-pepper | Low |

### Important Exam Points

- Degradation model: g = h ∗ f + ν → G = H·F + N.
- Inverse filtering: F = G/H — unstable where H ≈ 0.
- Wiener filter: F̂ = H*/(|H|² + Sn/Sf) · G — balances deblurring vs noise.
- Restoration ≠ smoothing: restoration inverts a known degradation model; smoothing is generic noise suppression and blurs edges.
- Blind deconvolution estimates H and f simultaneously when H unknown.
- Impulse noise is handled by median/restoration, not averaging.

### Conclusion

Image restoration recovers the original from a known degradation model (blur + noise) using inverse/Wiener/iterative deconvolution, unlike smoothing which only suppresses noise and blurs edges.

---

## 6. Zero-Crossing-Based Edge Detection Using the Second Derivative

### Introduction

Second-derivative methods locate edges at positions where the second derivative of the image intensity crosses zero. Combined with Gaussian smoothing (LoG), they give the Marr–Hildreth operator.

### Definition

A **zero-crossing** of the second derivative ∂²g/∂x² (or Laplacian ∇²g) occurs where the gradient has an inflection point — the location of an edge in the first-derivative sense. The **Laplacian of Gaussian (LoG)** is:

```
LoG(x,y) = ∇²G(x,y) = -(1/(πσ⁴)) · (1 - (x²+y²)/(2σ²)) · e^(-(x²+y²)/(2σ²))
```

### Core Concept

- First derivative of a step edge = peak; second derivative = zero-crossing at the edge.
- Zero-crossings are closed contours; Laplacian is rotation invariant.
- LoG = smoothing (Gaussian) + second derivative; zero-crossings of LoG*g mark edges.
- Role: detect edges via zero-crossings rather than thresholding gradient magnitude; provides scale via σ.

Zero-crossing condition:

```
∇²g(x,y) = 0   and   sign changes across the point
```

1D example:

```
g(x) step edge
∂g/∂x: peak at edge
∂²g/∂x²: + lobe | zero-crossing at edge | - lobe
```

### Architecture/Fields

| Operator | Form | Property |
|----------|------|----------|
| Laplacian | ∂²g/∂x² + ∂²g/∂y² | Isotropic, 2nd derivative |
| LoG (Marr–Hildreth) | ∇²G_σ ∗ g | Smooths then detects zero-crossings |
| DoG (approximate LoG) | G_σ1 ∗ g − G_σ2 ∗ g | Faster, σ2 ≈ 1.6 σ1 |

### Working

1. Convolve image with Gaussian (or LoG directly).
2. Compute Laplacian (or LoG response).
3. Find zero-crossings (sign changes between neighboring pixels).
4. Select zero-crossings with sufficient gradient magnitude (strength criterion).

### Algorithm

```
zero_crossing(g):
  L = laplacian(gaussian(g, σ))       # or convolve with LoG kernel
  for each pixel p:
    if L(p) has neighbor with opposite sign and |L(p)| > T:
        mark p as edge
```

LoG kernel (5×5 approx):

```
| -1  -1  -1  -1  -1 |
| -1   2   2   2  -1 |
| -1   2   8   2  -1 |
| -1   2   2   2  -1 |
| -1  -1  -1  -1  -1 |
```

### Workflow Diagram

```
g(x,y) ──Gaussian smoothing──> g_s ──Laplacian──> L ──zero-crossing──> edges
           (or direct LoG convolution)        sign-change test
```

### Example

A step edge blurred by Gaussian σ=1: Laplacian response shows a positive lobe before the edge, negative after, and a zero crossing exactly at the edge — this point is marked as the edge location.

### Advantages

- Edge localization via zero-crossing is accurate (inflection point).
- LoG reduces noise (Gaussian pre-smoothing).
- Rotation invariant (Laplacian isotropic).
- σ parameter gives scale-space edges.

### Disadvantages

- Noise sensitive (2nd derivative amplifies high frequencies) — needs smoothing.
- Produces closed contours, may miss edge direction.
- Zero-crossings can be spurious; need gradient-strength threshold.
- Thicker edges / double-edge responses possible without post-processing.

### Applications

- Edge detection in medical/CT images, blob detection (LoG), scale-space analysis, feature detection (Difference of Gaussians in SIFT).

### Comparison

| Feature | Gradient (Sobel) | Laplacian | LoG zero-crossing |
|---------|------------------|-----------|-------------------|
| Derivative | 1st | 2nd | 2nd (of smoothed) |
| Edge criterion | threshold peak | sign of ∇²g | zero-crossing |
| Rotation invariance | No | Yes | Yes |
| Noise immunity | Medium | Low | High (σ smoothing) |
| Localization | Medium | Good | Good |

### Important Exam Points

- Zero-crossing of ∂²g = inflection point of ∂g = edge location.
- Laplacian: ∇²g = ∂²g/∂x² + ∂²g/∂y², rotation invariant.
- LoG (Marr–Hildreth): convolve with ∇²G_σ, find zero-crossings.
- DoG ≈ LoG when σ2/σ1 ≈ 1.6 (used in SIFT).
- LoG kernel is "Mexican-hat"; responses form closed contours.

### Conclusion

Zero-crossing edge detection locates edges where the second derivative (Laplacian) of a (Gaussian-smoothed) image changes sign; LoG combines smoothing and 2nd-derivative detection, giving scale-dependent, rotation-invariant edges.

---

## 7. Gradient-Based Edge Detectors

### Introduction

Gradient-based edge detectors use convolution masks approximating first partial derivatives (Gx, Gy). Roberts, Prewitt, Sobel, and others differ in mask design, noise immunity, and direction sensitivity.

### Definition

A **gradient-based edge detector** convolves the image with two (or more) derivative masks to compute Gx and Gy, then forms the edge magnitude M = √(Gx²+Gy²) (or |Gx|+|Gy|).

### Core Concept

- Gx, Gy approximate ∂g/∂x, ∂g/∂y.
- M large → edge; θ = atan2(Gy, Gx) → edge orientation.
- Mask size trades off localization vs. noise averaging: larger masks smooth more but blur localization.

Masks:

```
Roberts (2x2):
  Gx = | 1  0 |   Gy = |  0  1 |
       | 0 -1 |        | -1  0 |

Prewitt (3x3):
  Gx = | -1 0 1 |   Gy = | -1 -1 -1 |
       | -1 0 1 |        |  0  0  0 |
       | -1 0 1 |        |  1  1  1 |

Sobel (3x3, weighted):
  Gx = | -1 0 1 |   Gy = | -1 -2 -1 |
       | -2 0 2 |        |  0  0  0 |
       | -1 0 1 |        |  1  2  1 |
```

### Architecture/Fields

| Detector | Mask | Spatial averaging | Direction |
|----------|------|-------------------|-----------|
| Roberts | 2×2 | None | Diagonal |
| Prewitt | 3×3 | Uniform | H/V |
| Sobel | 3×3 | Weighted (center 2) | H/V |
| Scharr | 3×3 | weighted [3,10,3] | better rotation |
| Prewitt/Sobel 45° | rotated | — | diagonal |

Scharr:

```
Gx = | -3  0  3 |
     | -10 0 10 |
     | -3  0  3 |
```

### Working

1. Convolve g with horizontal and vertical masks → Gx, Gy.
2. Compute M and θ.
3. Threshold M to binarize edge map.

### Algorithm

```
grad_edge(g):
  Gx = convolve(g, mx)
  Gy = convolve(g, my)
  M  = sqrt(Gx .* Gx + Gy .* Gy)
  edges = M > T
```

### Workflow Diagram

```
g ──* mx──> Gx ──┐
    └─* my──> Gy ┴─> M = √(Gx²+Gy²) ──> threshold ──> edges
```

### Example

Vertical step edge: Sobel Gx response is a ridge along the edge (strong positive on one side, negative on the other if using signed), Gy ≈ 0; M peaks at the edge column.

### Advantages

- Simple, fast, local, easy to implement.
- Sobel weights center pixel more → better noise immunity than Prewitt.
- Directional masks usable for detecting specific orientations.

### Disadvantages

- Thick edges; sensitive to noise; needs threshold.
- Roberts: no averaging → noisy; Sobel/Prewitt: only H/V bias.

### Applications

- Feature extraction for segmentation, OCR, template matching, computer vision pipelines.

### Comparison

| Operator | Mask | Noise immunity | Localization | Sensitivity |
|----------|------|----------------|--------------|-------------|
| Roberts | 2×2 | Low | Good | Edges at 45° |
| Prewitt | 3×3 | Medium | Medium | H/V |
| Sobel | 3×3 | Medium-high | Medium | H/V |
| Scharr | 3×3 | Higher | Better rotation | H/V |
| Laplacian | 2nd deriv | Low | Good (zero-cross) | isotropic |

### Important Exam Points

- Roberts: 2×2 diagonal gradient, simple, noisiest.
- Prewitt: 3×3 uniform averaging + derivative.
- Sobel: center-weighted 3×3, more robust to noise than Prewitt.
- Gradient magnitude: √(Gx²+Gy²) or |Gx|+|Gy|.
- Edge direction θ = atan2(Gy, Gx); edge orientation = θ ± 90°.

### Conclusion

Gradient-based detectors (Roberts, Prewitt, Sobel, Scharr) approximate first derivatives via small convolution masks; Sobel/Prewitt trade mask size for noise averaging while Roberts is simplest but noisiest, and all need thresholding to produce an edge map.

---

## 8. Parametric Edge Models

### Introduction

Parametric edge models describe the intensity variation near an edge with a mathematical surface (facet model) fitted locally, then compute edge location from the model parameters.

### Definition

A **parametric edge model** approximates the image intensity g(x, y) in a small window by a low-order polynomial (facet), e.g., flat, sloped (planar), quadratic, or bi-cubic, and estimates the edge position/orientation from the fitted coefficients.

### Core Concept

- Edge = boundary between two facets of different brightness.
- Fit a surface to brightness values; the edge is where the surface changes orientation.
- Higher-order models capture curved edges; bi-cubic captures more complex local shapes.
- Edge localization improves as the model order increases (but complexity and noise sensitivity increase).

Models:

```
Flat:          g(x,y) = a
Sloped (plane):g(x,y) = a + b x + c y
Quadratic:     g(x,y) = a + b x + c y + d x² + e xy + f y²
Bi-cubic:      g(x,y) = Σ Σ a_ij x^i y^j ,  i,j ≤ 3
```

### Architecture/Fields

| Model | Parameters | Description |
|-------|------------|-------------|
| Flat | 1 | constant intensity |
| Sloped | 3 | plane, single edge |
| Quadratic | 6 | curved edge, 2nd-order |
| Bi-cubic | 16 | complex local shape |

### Working

1. Choose a local window around each pixel.
2. Fit the polynomial model (least squares) → coefficients.
3. Compute gradient/edge response from coefficients (e.g., partial derivatives at center).
4. Threshold or locate zero-crossing of first derivative → edge.

### Algorithm

```
facet_edge(g):
  for each window W:
    fit a,b,c,... (least squares)
    gx = ∂g/∂x at center = b (slope model)
    gy = ∂g/∂y at center = c
    M = sqrt(gx² + gy²)
    if M > T: edge
```

### Workflow Diagram

```
local window ──least-squares fit──> polynomial coefficients ──> derivative at center ──> M, θ ──> edge
```

### Example

A linear step edge: in a 3×3 window straddling the edge, a sloped plane model fits with b ≠ 0; the edge location is where the model predicts a rapid brightness change (inflection), improving sub-pixel localization.

### Advantages

- Sub-pixel edge localization.
- Incorporates noise reduction (least-squares averaging over window).
- Different model orders suit different edge shapes.

### Disadvantages

- More parameters, higher computational cost.
- Higher-order models sensitive to noise and corners/junctions.
- Window size selection is critical.

### Applications

- Accurate edge/corner localization in metrology, medical imaging, robot navigation, sub-pixel registration.

### Comparison

| Model | Edge shape captured | Parameters | Localization | Noise immunity |
|-------|---------------------|------------|--------------|----------------|
| Flat | none (baseline) | 1 | n/a | high |
| Sloped | straight step edge | 3 | good | medium |
| Quadratic | curved edge | 6 | better | low |
| Bi-cubic | complex | 16 | best (if well-behaved) | low |

| Approach | Gradient mask | Parametric model |
|----------|---------------|------------------|
| Model | fixed derivative mask | polynomial surface |
| Localization | pixel-level | sub-pixel |
| Cost | low | high |
| Robustness to corners | medium | low (high-order models) |

### Important Exam Points

- Facet models: flat, sloped, quadratic, bi-cubic.
- Edge localization from fitted polynomial derivatives; higher order → better localization of curved edges but more noise-sensitive.
- Least-squares fitting over a window averages noise.
- Window size controls the trade-off: larger window smooths more but misplaces curved edges.

### Conclusion

Parametric edge (facet) models fit local polynomial surfaces — flat, sloped, quadratic, bi-cubic — to image brightness and estimate edges from the model’s derivatives, enabling accurate (even sub-pixel) edge localization.

---

## 9. Edge Detection in Multispectral Images

### Introduction

Multispectral images have multiple spectral bands (e.g., RGB, satellite bands). Edges may appear in one band or across bands; detecting them requires combining information from all bands.

### Definition

**Multispectral edge detection** finds edges in an image with multiple bands f₁(x,y), …, f_B(x,y) either per band or by combining band gradients into a vector edge measure.

### Core Concept

- Edge in one band: brightness changes abruptly in that band → apply standard edge detector per band.
- Multi-band edge: edge location consistent across several bands → combine band magnitudes (e.g., vector sum) to strengthen true edges, suppress band-specific noise.
- Methods: (1) detect edges independently per band then fuse; (2) compute vector gradient across bands and take magnitude.

Multi-band gradient magnitude:

```
M(x,y) = sqrt( Σ_b [ (∂f_b/∂x)² + (∂f_b/∂y)² ] )
```

or per-band then OR:

```
M(x,y) = Σ_b M_b(x,y)   or   M(x,y) = max_b M_b(x,y)
```

### Architecture/Fields

| Approach | Method |
|----------|--------|
| Individual-band | Run Sobel/Canny on each band, combine (OR/AND/sum) |
| Multi-band vector | Treat pixel as vector; gradient of vector magnitude |
| Band fusion | PCA/color transforms then edge detect |
| Spectral ratio | Use band ratios to enhance edges |

### Working

1. For each band b: compute Gx_b, Gy_b with a gradient operator.
2. Compute per-band magnitude M_b.
3. Combine: total magnitude M = Σ M_b (or vector sum), or mark edge if any band exceeds threshold (OR), or AND for strong consistent edges.
4. Threshold to produce final edge map.

### Algorithm

```
multispectral_edges(f[1..B]):
  M = 0
  for b in 1..B:
    Gx = convolve(f[b], mx); Gy = convolve(f[b], my)
    M = M + sqrt(Gx^2 + Gy^2)
  return M > T
```

### Workflow Diagram

```
Band1 ──edge det──> M1 ──┐
Band2 ──edge det──> M2 ──┼──> combine (sum / OR / AND) ──> M ──> threshold ──> edges
BandB ──edge det──> MB ──┘
```

### Example

Satellite image: a road edge may be clear in the near-infrared band but faint in blue. Multi-band fusion (sum of per-band Sobel magnitudes) enhances the road boundary; a per-band threshold may miss it in blue only.

### Advantages

- Uses complementary information across bands → more complete edges.
- Suppresses band-specific noise (edges present in multiple bands are kept).
- Better for remote sensing and color images.

### Disadvantages

- Computational cost grows with number of bands.
- Band misalignment/registration errors produce spurious edges.
- Choosing fusion rule (OR vs AND vs sum) is application-dependent.

### Applications

- Remote sensing (land-cover boundaries), color image segmentation, medical multispectral imaging, agriculture/monitoring.

### Comparison

| Method | Sensitivity to edges in one band | Robustness to noise | Cost |
|--------|----------------------------------|---------------------|------|
| Individual-band + OR | High | Low | Low |
| Individual-band + AND | Low | High | Low |
| Vector/multi-band magnitude | High | Medium-high | Medium |
| Band fusion (PCA) | Medium | Medium | Medium-high |

### Important Exam Points

- Two approaches: individual-band edge detection, and multi-band (vector) edge detection.
- Per-band edges can be combined by OR (loose) or AND (strict).
- Multi-band gradient: M = √(Σ_b (Gx_b² + Gy_b²)).
- Edges common across bands are more reliable than band-specific artifacts.

### Conclusion

In multispectral images, edges are detected either independently in each band and fused (OR/AND/sum) or by combining band gradients into a vector magnitude; multi-band fusion yields more reliable edges than any single band.

---

## 10. Scale in Image Processing

### Introduction

Scale (size of the observation window / smoothing parameter σ) fundamentally affects edge detection and image analysis: edges at different scales correspond to details of different sizes.

### Definition

**Scale** in image processing is the size of the neighborhood (or the standard deviation σ of the Gaussian kernel) used for smoothing/derivative computation. The **scale-space** representation is the set of images L(x,y;σ) = G(x,y;σ) ∗ f(x,y) for increasing σ.

### Core Concept

- Small σ → detects fine edges and noise; large σ → detects only coarse edges, suppresses fine detail.
- Edges persist across scales (coarse structure) while noise disappears quickly.
- Choosing a single scale is often unsatisfactory; scale-space analyzes edges at all scales.
- Importance in edge detection: matches edge detection to object size; avoids missing large edges (small σ) or losing small features (large σ).

Scale-space:

```
L(x, y; σ) = G(x, y; σ) ∗ f(x, y)
G(x,y;σ) = 1/(2πσ²) · e^(-(x²+y²)/(2σ²))
```

### Architecture/Fields

| Scale | Effect on edges | Use |
|-------|-----------------|-----|
| Small σ (e.g., 1) | fine edges, more noise | small objects, texture |
| Medium σ (e.g., 2-4) | balanced | general edges |
| Large σ (e.g., 8+) | coarse edges only | large objects, shape |

| Concept | Definition |
|---------|------------|
| Scale-space | smoothed images for σ = σ0 … σmax |
| Gaussian smoothing | linear, no new edges created as σ grows |
| Zero-crossing vs scale | edges move/merge as σ increases |
| DoG | approximation to LoG across scales |

### Working

1. Select a set of σ values.
2. Smooth image with G_σ for each σ.
3. Compute edges (gradient or LoG zero-crossings) at each scale.
4. Combine scales: e.g., track edges across σ, or detect extrema in scale-space (SIFT).

### Algorithm

```
scale_space(f, sigmas):
  for σ in sigmas:
    Lσ = gaussian(f, σ)
    Eσ = edges(Lσ)          # gradient or LoG
  use Eσ for multi-scale analysis / merge
```

### Workflow Diagram

```
f ──σ1──> L1 ──> edges (fine)
  ──σ2──> L2 ──> edges (medium)
  ──σ3──> L3 ──> edges (coarse)
        \__ multi-scale edge analysis / SIFT-like scale selection
```

### Example

Image with a tree and a leaf: at small σ, both tree boundary and leaf veins are edges; at large σ, only the tree outline remains — large σ suppresses fine detail. Choosing σ according to the object size of interest yields the right edges.

### Advantages

- Separates noise (small-scale) from structure (large-scale).
- Provides robust edge detection across object sizes.
- Enables multi-scale feature detection (SIFT, blob detection).

### Disadvantages

- No single "best" scale; requires analyzing multiple σ.
- Large σ blurs and shifts edges (localization worsens).
- Computational cost of computing multiple scales.

### Applications

- SIFT/feature detection, blob detection (LoG/DoG), medical imaging (multi-scale vessel detection), video tracking, scale-invariant recognition.

### Comparison

| Scale | Edges detected | Noise | Localization |
|-------|----------------|-------|--------------|
| Small σ | fine, many | high | sharp |
| Medium σ | balanced | moderate | good |
| Large σ | coarse, few | low | coarse |

| Method | Fixed scale | Multi-scale |
|--------|-------------|-------------|
| Parameters | one σ / window | range of σ |
| Robustness | depends on match | high |
| Cost | low | high |

### Important Exam Points

- Scale-space: L(x,y;σ) = G_σ ∗ f; σ controls smoothing/scale.
- Small σ → fine edges/noise; large σ → coarse edges.
- Gaussian smoothing creates a true scale-space (no new zero-crossings / edges as σ increases — causality).
- LoG/DoG zero-crossings or scale-space extrema detect features at multiple scales (SIFT uses DoG).
- Edge detection performance depends strongly on choosing σ appropriate to object size.

### Conclusion

Scale (σ of the Gaussian kernel) determines which edges are detected: small scales keep fine edges and noise, large scales keep only coarse structure. Multi-scale (scale-space) analysis is essential for robust edge detection and feature extraction in image analysis.

---

*End of Unit 2 Study Material.*
