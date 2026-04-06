
# Literature & Related Work

## Introduction

Currently, drones can perform unauthorized flights in many sensitive areas, such as event venues, security zones, military bases, airport vicinities, airspaces, naval bases, and national borders. These intrusions pose significant risks concerning security and privacy. This project aims to address these concerns by offering a solution designed to enhance security and detect unauthorized drone activities.

In this system, the camera first captures the video frames, and each frame is processed by an object detection model to check whether any objects are present. The detection output is then sent to the tracking algorithm, which tries to follow the same object across consecutive frames. The detector works in three parts: the backbone extracts features, the body combines the feature maps, and the head predicts the object classes.

In the tracking stage, the information from the detected objects is compared with the stored data, using the feature maps produced by the backbone. After that, the Hungarian algorithm is used to match objects with their corresponding tracks. At the end of the process, each object is displayed in a bounding box with its assigned ID, and this cycle continues continuously.

---

# Object Detection

Object Detection is the fundamental first step of this project, focusing on identifying the exact location of drones within camera footage. This process will utilize deep learning models to ensure high-accuracy identification.

Specifically, we will implement and compare models like **YOLO**, **Faster R-CNN**, and **transformer-based models**. These models are designed to draw bounding boxes around the drone objects, distinguishing them from the background and other objects in diverse environmental conditions.

The detection phases will be evaluated using key metrics such as **Precision**, **Recall**, and **mAP (mean Average Precision)**.

---

## YOLO (You Only Look Once)

YOLO-based models use a CNN backbone to extract local features from the image. These features are then combined in the neck, and the head produces bounding box predictions in a single step. Non-maximum suppression (NMS) removes duplicate boxes[1][2].

![drones-08-00680-g026-550](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Literature-Related%20Work%20YOLO1.jpg) <img width="560" height="300" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Literature-Related%20Work%20YOLO2.png" />


_Figure 1:_ Concurrent detection of two drones with YOLOv9.


_Figure 2:_ The basic YOLOv4 Deep Learning Network Architecture.


---

## Faster R-CNN

Faster R-CNN also relies on CNN structures in both the backbone and neck. However, its main difference appears in the head. The head works in two stages: first, the Region Proposal Network (RPN) generates possible object regions, and then a second head classifies these regions and refines their bounding boxes. This two-stage approach usually provides higher accuracy but takes more computation time[3].

<img width="808" height="327" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Literature-Related%20Work%20Faster%20R-CNN.png" />

_Figure 3:_ Faster R-CNN

---


## Transformer-based Models

Transformer-based models work in a different way. Instead of focusing mainly on local features, transformers try to understand the global context of the entire image. They use attention mechanisms to capture long-range relationships, and the feature maps are combined and processed to make final predictions. Although transformers offer strong global feature learning, they require significantly more computational power[4].

<img width="489" height="488" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Literature-Related%20Work%20Transformer-based.png" />

_Figure 4:_ Transformer-based Model

---

# Model Comparison

| Model | Advantages | Disadvantages |
|-------|------------|---------------|
| *YOLO* | Very fast, suitable for real-time detection. Good performance on common objects. Learns local features well. | Less accurate than two-stage methods. Limited ability to understand global context. |
| *Faster R-CNN* | Strong performance on small or overlapping objects. Two-stage design improves precision. | Slower and more computationally expensive. Not ideal for real-time applications. |
| *Transformer-based* | Learns global context effectively. Handles long-range dependencies. Can reach state-of-the-art accuracy. | Requires high computational power. Training is complex and expensive. Slower inference. |

---

# Tracking Algorithm

This process aims to maintain the drone's unique identity across consecutive video frames, even when it briefly disappears or the detection model is uncertain. Once the drone is initially detected our tracking algorithm, similiar to DeepSORT and ByteTrack[5][6][7][8], will be implemented for this purpose.

---

## 1. Kalman Filter (Prediction)

The *Kalman Filter* is a quick, real-time mathematical tool used to *predict* where a tracked drone will be in the very next moment. It works in two phases:

- *Predict:* It calculates the drone's expected new position based on its past movement.
- *Update:* It adjusts the prediction by combining it with the new detection data from the model.

*Advantage:* It allows the system to keep tracking a drone even if the camera or detection model *temporarily fails* to spot it (e.g., during a quick turn or occlusion). *Limitation:* It assumes the movement is *linear*, meaning its accuracy decreases with sudden, non-linear drone movements[9].

---

## 2. Hungarian Algorithm (Matching)

The *Hungarian Algorithm* is an optimization method used to find the *best possible match* between two sets of data at the *minimum cost. In our case, the two sets are the **existing tracked drones (Tracks)* and the *newly detected drones (Detections). It uses a **Cost Matrix* to assign each new detection to the correct established track[10].

---

# Tracking Process Step-by-Step

Our tracking system integrates these algorithms in a multi-step sequence to ensure accurate and continuous drone monitoring:

## 1. Object Detection
- *Detection Model Input*: The object detection model (YOLO, Faster R-CNN, etc.) first detects drones in the current frame, providing their bounding box coordinates and confidence levels.
- *Track Prediction*: For every drone already being tracked, the prediction function predicts its expected location in the new frame.

## 2. Calculating Cost Matrix (Similarity)
The system calculates how similar each predicted track is to every new detection, which helps create the Cost Matrix for the Hungarian Algorithm.

- *Intersection over Union (IoU) CostIoU Cost:* 
This measures the overlap between the predicted box (from the Kalman Filter) and the newly detected box. A low overlap (high IoU cost) suggests a poor match.

- *Appearance Cost (Embedding):*   
For advanced tracking methods like DeepSORT, an Embedder extracts visual features from the cropped drone image. . The Cosine Similarity compares the current drone's appearance with the appearance stored in the existing track. A low similarity means a high appearance cost.

- *Final Cost Matrix:*
The IoU cost, and Appearance cost are combined (often weighted) to form the final numerical cost matrix, where a lower number represents a better match.

## 3. Matching & Track Management
- *Hungarian Matching:* The Hungarian Algorithm finds the assignments between existing tracks and new detections that result in the lowest total cost (the best overall matches).
- *Identity Update:* If a match has a similarity rate above a set threshold (e.g., 90%), the system confirms the identity and updates the track's information using the new detection data.
- *Handling Unassigned Objects:*

  - *New Detection:* If a detection is unassigned, it means a new drone has entered the area, and a new track is immediately created for it.
  - *Lost Track:* If a track is unassigned, the drone was likely temporarily missed by the detection model. The Kalman Filter prediction is used to maintain its predicted position. If the drone remains undetected after a set number of frames (e.g., 10), the track is considered lost and deleted.
 

---

# Related Works

The field of Anti-UAV tracking faces unique challenges, primarily due to the small size and high speed of drones, complex backgrounds, and often relying on Thermal Infrared (TIR) images for all-weather operation. The current leading tracking methods mainly rely on deep learning, particularly the Siamese network architecture.

## SiamDT (Siamese Drone Tracker)

SiamDT, a prominent method introduced as part of the Anti-UAV410 benchmark dataset, addresses the issue of tracking tiny drones against highly cluttered and dynamic backgrounds, especially in Thermal Infrared videos.[11]

- **Core Approach:** SiamDT utilizes a multi-branch Siamese architecture that performs dual-semantic feature extraction. This means the network is highly effective at distinguishing the drone target from similar objects or general background interference.
- **Key Advantage:** It offers superior performance and high tracking accuracy on small targets and in complex outdoor scenes, making it a powerful reference for anti-drone systems.
- **Relevance to Our Project:** While SiamDT provides exceptional accuracy, the complexity of its design (involving components like DS-RPN and VR-CNN) often results in a high computational cost. This highlights the necessity for our project to investigate the trade-off between the high accuracy of such complex models and the need for real-time performance using more hardware-efficient models like YOLO-based structures.

---

## FocusTrack

FocusTrack presents a different approach, moving away from global scanning methods to prioritize computational efficiency without sacrificing much accuracy. The goal of this algorithm is to keep the drone effectively focused within the field of view, making it a strong candidate for real-world deployment[12].

- **Core Approach:** FocusTrack is structured as a self-adaptive local sampling algorithm. Instead of searching the entire frame (like global trackers), it focuses its search area and uses strategies to adapt this area based on the drone's movement and position.
- **Key Advantage:** By using an Adaptive Search Region Adjustment (SRA) strategy, FocusTrack significantly reduces the computational overhead associated with processing the entire image. This design makes it a more efficient and faster option for real-time systems compared to high-cost global trackers like SiamDT.
- **Relevance to Our Project:** FocusTrack’s emphasis on efficient resource utilization and maintaining high accuracy through localized tracking directly aligns with our project’s goal of delivering a low-cost and software-based real-time solution. It validates the research direction of using optimized local methods for Anti-UAV tasks.

Both SiamDT and FocusTrack represent state-of-the-art methodologies for drone tracking, demonstrating that high-accuracy systems are achievable. However, the literature indicates a clear challenge: hybrid models often provide the highest accuracy but suffer from high computational cost, limiting real-time deployment.
Therefore, our research is essential to comparatively evaluate the performance of different architectures (YOLO, Faster R-CNN, Transformer-based) against the established benchmarks (Precision, Recall, mAP) to develop a system that achieves the necessary high-accuracy detection and stable tracking (MOTA, MOTP) while maintaining real-time performance for practical security applications.

---

# Hardware Considerations

## Comparison of Camera Sensors

| **Feature** | **RGB Camera (Visible Light)** | **Thermal Camera (Infrared)** | **Hybrid System (Both)** |
| --- | --- | --- | --- |
| **Detection Basis** | Visual features:  <br>color, shape, texture. | Heat signature  <br>(temperature difference). | Combined:  <br>features + heat signature. |
| **Performance in Daylight** | Excellent detail and  <br>high resolution. | Good, but lacks visual detail  <br>and context. | Optimal, providing detail  <br>and heat data. |
| **Performance at Night/Fog** | Poor (requires active illumination). | Excellent (works in total darkness, smoke, fog). | Excellent (thermal detects, RGB adds detail if possible). |
| **Computational Load** | High (often high-resolution data). | Lower (typically lower resolution, less complex visual data). | High, requires sensor fusion/processing of two streams. |
| **Cost** | Low (inexpensive and widely available). | High (especially for high-resolution models). | Highest. |

## Evaluating Sensor Options: Performance and Cost

For effective drone detection, the choice of camera sensor involves a trade-off between cost and performance across different environmental conditions. RGB Cameras are the low-cost option, offering high-resolution, detailed images crucial for accurate object identification during daylight hours; however, their performance drops significantly in low light or fog. Conversely, Thermal Cameras are crucial for 24/7 surveillance because they detect the drone's heat signature, making them highly effective in complete darkness, smoke, or poor weather where visible light fails. Furthermore, thermal images tend to be less computationally demanding due to their lower resolution and simpler feature sets. Consequently, for mission-critical security applications, the Hybrid System using both camera types for sensor fusion is the best approach, as the thermal camera provides detection regardless of light conditions, while the RGB camera contributes the rich visual detail needed for high-accuracy classification and context during the day.

---

# Edge Platform Strategy: Jetson vs. Raspberry Pi

| **Feature** | **NVIDIA Jetson Nano/Orin** | **Raspberry Pi 5** |
| --- | --- | --- |
| **Primary Focus** | AI and Deep Learning (GPU-accelerated). | General Purpose Computing (CPU-focused). |
| **AI Performance (Inference)** | Significantly Higher (e.g., 20x to 30x faster for GPU-accelerated tasks). | Lower, relies on CPU and optional TPU accessories. |
| **Key Hardware** | Dedicated NVIDIA GPU (CUDA cores) for parallel processing. | Broadcom CPU (A76 cores) with a general-purpose GPU. |
| **Power Consumption** | Higher (typically 5W-10W). | Lower (typically 3W-5W under moderate load). |
| **Cost** | High. | Low. |
| **Software/Ecosystem** | NVIDIA JetPack, CUDA support, optimized for deep learning frameworks (PyTorch, TensorFlow). | Raspberry Pi OS, |

Deploying the detection and tracking models "at the edge" requires selecting a small, powerful, and energy-efficient Single Board Computer (SBC). While the Raspberry Pi 5 is the more cost-effective option, serving well for general computing and simple tasks, it relies primarily on its CPU and lacks the necessary processing power for demanding, real-time deep learning inference. The NVIDIA Jetson platform (e.g., Nano, Orin Nano) is specifically designed for high performance edge AI and is the recommended choice for this project. Its major advantage is the dedicated NVIDIA GPU with CUDA cores, which provides significantly higher inference speeds often 20 to 30 times faster for parallel processing tasks than the Pi. This hardware acceleration is essential for achieving the real-time frame rates required by the computationally heavy object detection (YOLO, Transformer) and tracking algorithms that must process video streams efficiently for a functional security system.

---

## REFERENCES
[1]H. Zhang, X. Li, and Y. Wang, "Enhancing YOLOv8 for Small Object Detection in Traffic Scenes," arXiv preprint arXiv:2408.04786, 2024. [Online]. Available: https://arxiv.org/abs/2408.04786

[2]J. Jocher et al., "YOLO by Ultralytics," 2023. [Online]. Available: https://github.com/ultralytics/yolov8

[3] R. B. Girshick, *py-faster-rcnn*, 2015. [Online]. Available: https://github.com/rbgirshick/py-faster-rcnn. [Accessed: Nov. 28, 2025].

[4]T. Shehzadi, K. A. Hashmi, D. Stricker, and M. Z. Afzal, "Object Detection with Transformers: A Review," arXiv preprint arXiv:2306.04670, 2023. [Online]. Available: https://arxiv.org/abs/2306.04670

[5]Y. Zhang, C. Wang, Y. Wang, and X. Zhang, "ByteTrack: Multi-Object Tracking by Associating Every Detection Box," arXiv preprint arXiv:2110.06864, 2021. [Online]. Available: https://arxiv.org/abs/2110.06864

[6]Bewley, A., Ge, Z., Ott, L., Ramos, F., & Upcroft, B. (2016). Simple online and realtime tracking. 2016 IEEE International Conference on Image Processing (ICIP), IEEE. Available: https://doi.org/10.1109/ICIP.2016.7533003

[7]Wojke, N., Bewley, A., & Paulus, D. (2017). Simple online and realtime tracking with a deep association metric. 2017 IEEE International Conference on Image Processing (ICIP). IEEE.
Available: https://doi.org/10.1109/ICIP.2017.8296962

[8]Zarur, A. (2020). DeepSORT-Realtime: Simple, fast object tracking with deep learning. GitHub repository.
Available:https://github.com/levan92/deep_sort_realtime

[9]Kalman, R. E. (1960). A new approach to linear filtering and prediction problems. Journal of Basic Engineering, 82(1), 35–45. Available: https://doi.org/10.1115/1.3662552

[10]Kuhn, H. W. (1955). The Hungarian method for the assignment problem. Naval Research Logistics Quarterly, 2(1–2), 83–97. Available: https://doi.org/10.1002/nav.3800020109

[11]B. Huang et al., "Anti-UAV410: A Thermal Infrared Benchmark and Customized Scheme for Tracking Drones in the Wild," IEEE Trans. Pattern Anal. Mach. Intell., 2023. [Online]. Available: https://github.com/HwangBo94/Anti-UAV410

[12]"Focus to learn more," arXiv preprint arXiv:2504.13604, Apr. 2025. doi: 10.48550/arXiv.2504.13604. [Online]. Available: https://arxiv.org/abs/2504.13604
