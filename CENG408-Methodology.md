## Introduction
In this section, we will briefly summarize what we did in the previous term and describe what we have done, what we plan to do, and our goals for the second term.

---

## CENG407 Summary
In the previous phase, we performed drone detection using RGB (3-channel) images. After establishing a general tracking algorithm, we tried four different methods for the object detection model.

- In the first method, we attempted to feed the previously used position information as a 4th channel into our custom CNN model.  
- In the second method, we tried to modify YOLO to receive 4 channels.  
- In the third method, we attempted to feed the YOLO image with its estimated position highlighted in preprocessing.  
- In our fourth and final method, we trained two separate YOLO models for different tasks.

---

## CENG408 Phase 
Our goal for this semester was to detect drones using Infrared (IR, 1-channel) images.

| RGB | Infrared|
|----------|----------|
| <img src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG408-Methodology-RGB.png" width="400"/> | <img src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG408-Methodology-Infrared.png" width="400"/> |


We couldn't directly apply our previous methods because they were designed for 3-channel images, while IR images are single-channel. Since the system expects 3-channel input, we replicated the 1-channel image across all three channels.

We then explored how to apply highlighting in this structure:

- In previous methods, highlighting was applied across the entire RGB image.  
- Now, with identical channels, we had two approaches:
  - Apply highlighting to only one channel while keeping the original data in the other two.
  - Spread the highlighting across all three channels.

We conducted a small experiment to compare these two approaches. The results are shown below.

---

| Metric     | Raw Image | 3 Channel Highlight | 1 Channel Highlight |
|------------|----------|---------------------|---------------------|
| Precision  | 89.4%    | 92.7%               | 94.1%               |
| Recall     | 72.9%    | 77.6%               | 83.4%               |
| mAP50      | 80.3%    | 84.3%               | 88.0%               |
| mAP50-95   | 44.9%    | 46.6%               | 50.4%               |

The results show that:

- Applying highlighting improves performance compared to no highlighting.
- Applying highlight to a single channel performs better than spreading it across all three channels.

Therefore, we decided to use the single-channel highlighting method.

## CLAHE Decision

Another idea we explored was applying histogram equalization to enhance visibility in IR images. This method can help distinguish drones from the background and reveal otherwise invisible objects.

However:
- It introduced noise into the image.
- It increased the false positive rate.

We included this method in our tests and observed the results.

| Metric     | Raw Image   | CLAHE Applied |
|------------|-------------|---------------|
| Precision  | 95.9%       | 92.9%         |
| Recall     | 79.7%       | 80.2%         |
| mAP50      | 86.6%       | 84.4%         |
| mAP50-95   | 49.4%       | 48.5%         |

---


Although histogram equalization increased the recall value, it significantly reduced precision. This is expected due to the noise introduced by the method.

Because of the low precision, we decided not to use histogram equalization.

| Without CLAHE | With CLAHE |
|---------|---------|
| ![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG408-Methodology-Without%20CLAHE.png) | ![](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG408-Methodology-WithCLAHE.png) |

---

## Future Work
Our next goals are:

- To establish a general-purpose system that works with IR images.
- To optimize this system under minimum hardware requirements using the Jetson Nano development kit provided within the scope of HAVELSAN SUIT.

Ultimately, we aim to:

- Develop a robust system that works under general conditions.
- Create an optimized version that performs well under limited hardware conditions.

We believe this approach will allow our system to run efficiently across a wide range of hardware.








