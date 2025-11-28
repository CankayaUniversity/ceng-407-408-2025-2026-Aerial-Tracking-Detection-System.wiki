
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

![drones-08-00680-g026-550](https://github.com/user-attachments/assets/7628b939-d72b-4d20-8571-14fe035f76b7) <img width="560" height="300" alt="resim" src="https://github.com/user-attachments/assets/ee8b43dd-17c2-47f2-8172-8f902e1576c7" />


_Figure 1:_ Concurrent detection of two drones with YOLOv9.


_Figure 2:_ The basic YOLOv4 Deep Learning Network Architecture.


---

## Faster R-CNN

Faster R-CNN also relies on CNN structures in both the backbone and neck. However, its main difference appears in the head. The head works in two stages: first, the Region Proposal Network (RPN) generates possible object regions, and then a second head classifies these regions and refines their bounding boxes. This two-stage approach usually provides higher accuracy but takes more computation time[3].

<img width="808" height="327" alt="resim" src="https://github.com/user-attachments/assets/cb9f1dbf-3049-43a9-a4df-782598771311" />

_Figure 3:_ Faster R-CNN

---


## Transformer-based Models

Transformer-based models work in a different way. Instead of focusing mainly on local features, transformers try to understand the global context of the entire image. They use attention mechanisms to capture long-range relationships, and the feature maps are combined and processed to make final predictions. Although transformers offer strong global feature learning, they require significantly more computational power[4].

<img width="489" height="488" alt="resim" src="https://github.com/user-attachments/assets/b86c7cb0-559a-431a-b949-5387e024d4cb" />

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
