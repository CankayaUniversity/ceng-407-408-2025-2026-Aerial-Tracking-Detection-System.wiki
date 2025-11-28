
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
## REFERENCES
[1]H. Zhang, X. Li, and Y. Wang, "Enhancing YOLOv8 for Small Object Detection in Traffic Scenes," arXiv preprint arXiv:2408.04786, 2024. [Online]. Available: https://arxiv.org/abs/2408.04786

[2]J. Jocher et al., "YOLO by Ultralytics," 2023. [Online]. Available: https://github.com/ultralytics/yolov8

[3] R. B. Girshick, *py-faster-rcnn*, 2015. [Online]. Available: https://github.com/rbgirshick/py-faster-rcnn. [Accessed: Nov. 28, 2025].

[4]T. Shehzadi, K. A. Hashmi, D. Stricker, and M. Z. Afzal, "Object Detection with Transformers: A Review," arXiv preprint arXiv:2306.04670, 2023. [Online]. Available: https://arxiv.org/abs/2306.04670