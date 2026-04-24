# Experiments & Results

In this section, we will talk about the experiments we conducted. 

# Table of Contents

| No | Section |
|----|---------|
| 1 | CLAHE (Image Enhancement Test) |
| 2 | 3-Channel Highlight Representation |
| 3 | 1-Channel Highlight Optimization |
| 4 | Temporal Position Injection (C2PSA Integration) |
| 5 | Highlight Shape Comparison (Box vs Circle vs Ellipse) |
| 6 | Temporal Frame Differencing |
| 7 | Jetson Nano 4GB Deployment Performance |

# Experiment 1 - CLAHE

We tested if CLAHE (Contrast Limited Adaptive Histogram Equalization) improves infrared drone detection. We compared two cases: original images and CLAHE-applied images.

The results show that CLAHE did not clearly improve the model. Precision decreased (from 0.959 to 0.929), which means the model made more false detections. Recall increased slightly (from 0.797 to 0.802), so it found a few more real drones. However, both mAP50 and mAP50-95 decreased a little.

Overall, CLAHE gives a small recall gain but reduces overall detection quality. So, it is not clearly better for this task.

| Metric        | Original Images (RAW) | CLAHE Images |
|--------------|----------------------|--------------|
| Precision (P) | 0.959                | 0.929        |
| Recall (R)    | 0.797                | 0.802        |
| mAP50         | 0.866                | 0.844        |
| mAP50-95      | 0.494                | 0.485        |


# Experiment 2 - 3-Channel Highlight

We tested if applying highlight to all 3 channels improves infrared drone detection. We compared the normal (raw) images with 3-channel highlight images.

The results show that 3-channel highlight improves the model in all metrics. Precision increased, so the model makes fewer false detections. Recall also increased, which means it finds more real drones. Both mAP50 and mAP50-95 improved, so overall detection performance is better.

This means applying highlight to all 3 channels is useful for this task.

| Metric        | Normal (RAW) | 3-Channel Highlight |
|--------------|--------------|---------------------|
| Precision (P) | 0.894        | 0.927               |
| Recall (R)    | 0.729        | 0.776               |
| mAP50         | 0.803        | 0.843               |
| mAP50-95      | 0.449        | 0.466               |


# Experiment 3 - 1-Channel Highlight

We also tested applying highlight to only one channel. We compared 3-Channel highlighted images with 1-channel highlight images.

The results show a strong improvement. Precision increased, so predictions are more accurate. Recall increased a lot, meaning the model finds many more drones. mAP50 and mAP50-95 also improved clearly.

This means 1-channel highlight works very well and gives the best performance among the tested methods.

| Metric        | 3-Channel Highlight | 1-Channel Highlight |
|--------------|---------------------|---------------------|
| Precision (P) | 0.927               | 0.941               |
| Recall (R)    | 0.776               | 0.834               |
| mAP50         | 0.843               | 0.880               |
| mAP50-95      | 0.466               | 0.504               |


# Experiment 4 - Temporal Position Injection

In this test, we added past position information to the model by injecting it into the C2PSA layer. The goal was to improve detection using temporal information.

However, the results show that this method does not make a real difference. The changes in precision, recall, and mAP values are very small. These differences are not significant and can be considered as noise.

This method does not affect the model performance in a meaningful way.

| Metric        | Normal (RAW) | Temporal Position Injection | 1-Channel Highlight |
|--------------|--------------|-----------------------------|---------------------|
| Precision (P) | 0.966        | 0.962                       | 0.941               |
| Recall (R)    | 0.833        | 0.838                       | 0.834               |
| mAP50         | 0.869        | 0.871                       | 0.880               |
| mAP50-95      | 0.502        | 0.502                       | 0.504               |


# Experiment 5 - Highlight Shape

In this test, we compared different highlight shapes for showing the predicted next position of a drone in the image. We tested a rectangular box, a circle, and a directional ellipse to see which one gives the best tracking performance.

The results show that the rectangular box is the most accurate overall, especially in precision and localization quality. The ellipse detects more objects but produces more false positives, while the circle performs the worst in general.

| Metrik               | Rectangle  | Circle | Ellipse |
|----------------------|---------------------------|-------------------------------|------------------------|
| Precision (P)  | 0.966                     | 0.920                         | 0.877                  |
| Recall (R)  | 0.816                     | 0.832                         | 0.853                  |
| mAP50  | 0.898                     | 0.889                         | 0.898                  |
| mAP50-95 | 0.612                     | 0.492                         | 0.500                  |



# Experiment 6 - Temporal Frame Differencing

We tested if adding motion history to input improves detection. We created a custom 3-channel input combining our best 1-Channel Highlight with a "Frame Difference" layer. This layer calculated the absolute pixel difference between the current frame ($t$) and three frames ago ($t-3$), creating a visual motion trail.

| Metric        | (T-3) Difference + Highlight) | Only Highlight |
|--------------|------------------------|----------------------|
| Precision (P) | 0.978                  | 0.981                |
| Recall (R)    | 0.895                  | 0.896                |
| mAP50         | 0.942                  | 0.946                |
| mAP50-95      | 0.655                  | 0.676                |

This combined method decreased our peak performance. While basic detection metrics remained stable, the strictest localization metric (mAP50-95) dropped from 0.676 to approximately 0.650.
Feeding temporal motion trails directly into the input layer interferes with its pixel-level edge detection. Therefore, the clean, noise-free 1-Channel Highlight (Experiment 3) remains our most robust method.

# Experiment 7 - Jetson Nano 4GB Performance

We tested our model on a Jetson Nano 4GB device using FP16 (half precision) to evaluate real-time performance on edge hardware. The model was able to run inference with an average latency of about 62 ms per frame, which corresponds to approximately 16 frames per second.

These results show that the system can operate in real time even on a low-power embedded device. While the performance is lower compared to a desktop GPU, it is still enough for practical drone detection and tracking scenarios where real-time processing is required. The use of FP16 also helped reduce computation load and improved efficiency without significantly affecting usability.


| Metric                | Result |
|----------------------|--------|
| Device               | Jetson Nano 4GB |
| Precision Mode       | FP16 (Half Precision) |
| Inference Time       | 62 ms / frame |
| FPS                  | ~16 FPS |


# Training & Validation Setup

For all our experiments, we used the YOLO26n base model. Our refined dataset contained approximately 43,000 images.

To make fair comparisons, we used the same basic training settings for both the Normal (RAW) model and the Highlighted model:

**Image Size**: 640x640 pixels.

**Epochs**: 150 epochs. We also used an early stopping patience of 25 epochs to stop training if the model stopped improving.

**Optimization**: We used Cosine Annealing (cos_lr=True) to make the learning curve smoother at the end of the training. Automatic Mixed Precision (amp=True) was enabled to save GPU memory and train faster.

**Mosaic Augmentation**: The mosaic probability was set to 0.5. However, we disabled it for the last 10 epochs (close_mosaic=10). This helps the model adapt to real-world, unmixed images before the training finishes.

**Batch Size**: We used a batch size of 16 to 32, depending on the memory limits of the GPU.

**Special Augmentation Settings for the Highlighted Model**
We applied specific hyperparameter changes for the Highlighted models. The standard YOLO model changes image colors (Hue, Saturation, Value) randomly during training to learn better.

However, in our highlighted dataset, we draw a specific blue tracking box on the images. If the model changes the colors, our blue box might become red or green, which would ruin the tracking logic. To prevent this, we set the Hue augmentation to exactly zero (hsv_h=0.0). We also reduced the Saturation (hsv_s=0.3) and Value (hsv_v=0.3) augmentations. This ensured that the highlight box always stayed blue and clearly visible during the whole training process.

The Normal (RAW) model did not need these limits, so it used the standard YOLO color augmentations.

## Metrics

| Model| Precision (P) | Recall (R) | mAP50 | mAP50-95 |
|---------------------|--------------:|-----------:|------:|---------:|
| Normal / RAW Model | 0.970 | 0.838 | 0.871 | 0.507 |
| Highlighted Model   | 0.981 | 0.894 | 0.946 | 0.676 |
| Improvement/Gap | +0.011 | +0.056 | +0.075 | +0.169 |

### Precision (P) - Prediction Accuracy:

Precision measures how often the model is correct when it claims to have found a drone. A high score means the model rarely triggers false alarms (for example, mistaking a bird or a cloud for a drone).

The Normal model already performed very well with a score of 0.970. However, the Highlighted model improved this to 0.981. This indicates that the highlighted box provides the model with greater certainty, bringing the false positive rate down to almost zero.

---

### Recall (R) - Detection Rate:

Recall measures the percentage of actual drones in the images that the model successfully detected. If this metric is low, it means the model is missing real targets.

This is one of the most significant improvements. While the Normal model detected 83.8% of the drones, the Highlighted model detected 89.4%. This 5.6% increase demonstrates that the highlight helps the model discover drones that are camouflaged, distant, or otherwise hard to spot.

---

### mAP50 (Mean Average Precision at 50% Overlap):

This is the standard benchmark for object detection success. It considers a detection successful if the predicted box overlaps the actual drone by at least 50%.

The score surged from 0.871 to 0.946. This 7.5% increase provides clear mathematical proof that the highlight method significantly boosts the model's overall detection capability.

---

### mAP50-95 (mean Average Precision averaged over Intersection over Union thresholds from 0.50 to 0.95):

This is a much stricter metric. It evaluates not only whether the model found the drone, but also how perfectly it drew the bounding box around the target's edges. It is typically the hardest metric to improve in AI research.

While the Normal model scored 0.507, the Highlighted model leaped to 0.676. This is a remarkable 16.9% increase. It proves that the Highlighted model doesn't just locate the drone; it draws a highly accurate, tight, and precise box around it.

---

## Overall Conclusion
These results mathematically validate our initial theory: applying a visual highlight to the input image acts as a powerful guide for the model. This simple addition transforms a standard object detection model into a highly sensitive, precise drone detector.