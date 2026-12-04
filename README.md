# Canny Edge Detection Using OpenCV

## Aim
To implement the Canny Edge Detection algorithm on a sample image using OpenCV in Python, analyze the detected edges, and evaluate the impact of varying threshold and Gaussian smoothing parameters.

## Requirements
- Anaconda
- Jupyter Notebook
- Python Libraries: `opencv-python` (`cv2`), `numpy`, `matplotlib`

## Steps
- Open Jupyter Notebook using Anaconda.
- Load the sample image in grayscale format (or generate a synthetic test image).
- Apply Gaussian Blur to reduce high-frequency image noise.
- Perform Canny Edge Detection using `cv2.Canny()` with default threshold values.
- Vary the lower/upper thresholds and Gaussian kernel sizes to compare their effects.
- Display and save the original and processed edge maps side by side.

## Algorithm
```text
Load Sample Image (Grayscale)
      ↓
Apply Gaussian Blur (Noise Reduction)
      ↓
Compute Intensity Gradients (Sobel Filter)
      ↓
Non-Maximum Suppression (Edge Thinning)
      ↓
Double Thresholding & Hysteresis Edge Tracking
      ↓
Display & Compare Edge Maps
```

## Program
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

# 1. Load a sample image in grayscale (falls back to a synthetic test image if file not found)
image = cv2.imread('sample.jpg', cv2.IMREAD_GRAYSCALE)

if image is None:
    # Create a 400x400 synthetic image with sharp shapes, gradients, and slight noise
    image = np.zeros((400, 400), dtype=np.uint8)
    cv2.rectangle(image, (50, 50), (180, 180), 200, -1)       # High-contrast square
    cv2.circle(image, (290, 120), 60, 140, -1)              # Medium-contrast circle
    cv2.line(image, (50, 280), (350, 350), 90, 3)           # Low-contrast diagonal line
    noise = np.random.normal(0, 12, image.shape).astype(np.int16)
    image = np.clip(image.astype(np.int16) + noise, 0, 255).astype(np.uint8)

# 2. Pre-processing: Gaussian Blur to suppress noise
blur_light = cv2.GaussianBlur(image, (3, 3), 1.0)
blur_heavy = cv2.GaussianBlur(image, (9, 9), 2.0)

# 3. Apply Canny Edge Detection with varied parameters
edges_default = cv2.Canny(blur_light, threshold1=100, threshold2=200)
edges_low_thresh = cv2.Canny(blur_light, threshold1=30, threshold2=90)
edges_high_thresh = cv2.Canny(blur_light, threshold1=180, threshold2=250)
edges_heavy_blur = cv2.Canny(blur_heavy, threshold1=100, threshold2=200)

# 4. Print edge pixel statistics
results = [
    ('Default (Blur 3x3, T=100/200)', edges_default),
    ('Low Thresholds (T=30/90)', edges_low_thresh),
    ('High Thresholds (T=180/250)', edges_high_thresh),
    ('Heavy Blur (Blur 9x9, T=100/200)', edges_heavy_blur),
]

for name, edge_map in results:
    edge_pixels = np.count_nonzero(edge_map)
    pct = (edge_pixels / edge_map.size) * 100
    print(f"{name}: {edge_pixels} edge pixels ({pct:.2f}% of image)")

# 5. Plot and save all outputs side-by-side
plt.figure(figsize=(12, 8))
plt.subplot(2, 3, 1)
plt.imshow(image, cmap='gray')
plt.title('Original Grayscale')
plt.axis
```

## Output:

<img width="955" height="787" alt="image" src="https://github.com/user-attachments/assets/03a9d863-7ccb-486a-8b85-407e7c262447" />


## Result
Thus, the Canny Edge Detection program was successfully executed using OpenCV in Python, object boundaries were accurately extracted, and the effects of varying hysteresis thresholds and Gaussian smoothing kernels were analyzed.
