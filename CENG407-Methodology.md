# **Methodology**

## **1. Introduction**

This section outlines the proposed methodology for aerial object detection and tracking, describing the different approaches applied, from the initial design to the latest implemented system. The system architecture defines the overall data flow and modular interactions between detection and tracking components.

## **2\. System Architecture**

### **Object Detection Model**

In the tracking algorithm, the role of the object detection model is to identify whether a drone is present in the input frame. If a drone is detected, the model outputs its location as bounding box coordinates.

### **Prediction Function**

The purpose of the prediction function is to estimate the next possible position of a track using its past positions stored in memory. This output is then used as a potential location for the object in the next frame.

### **Tracker**

The purpose of the tracker is to assign an ID to each object and consistently follow it with the same ID across frames. To achieve this, detections from the model are compared with the track information stored in memory.

### **Embedder**

The embedder is used to compare the model's detection with the stored track in memory. Visual features of a specific region belonging to an object are extracted and compared with the corresponding features stored in memory.

## **3\. Tracking**

This tracking algorithm will remain the same for the **four detection model approach** that we will describe shortly. Therefore, we wanted to explain the tracking process first.

### **Tracker Overview**  
The Tracker class updates its information at every frame through the update method. Its primary goal is to maintain a stable tracking process by comparing the list of detections from the model with the memory of existing tracks.

### **Cost Matrix Construction**  
This comparison relies on a cost matrix constructed from two main metrics: **appearance cost** and **IoU cost**.

### **Appearance Cost**  
The appearance cost represents the visual similarity of a specific object region. This can be derived from the feature map and is computed using an embedder or through ROI Align. By comparing the appearance of detections with the appearance stored in memory for each track, the appearance cost is obtained. Cosine similarity was used for calculating appearance cost.

### **IoU Cost**  
The IoU cost represents the mismatch between two bounding boxes. The track's predicted position at the current time step is obtained using the prediction_function, and its overlap with the detection's position is measured to compute the IoU cost.

### **Assignment Using Hungarian Algorithm**  
These two costs are combined in a weighted sum to form the final cost matrix. The Hungarian algorithm is then applied to this matrix to find the optimal track-detection assignments with the lowest cost, i.e., the highest similarity. This allows each track to be updated with the new detection information.

**Handling Missing and New Tracks**  
Tracks without matching detections are marked as missing and, if they remain unmatched for a certain duration, are removed from memory. If a detection does not match any existing track, it is considered a new object, and a new track is created for it.

## **4\. Motion Prior**

We aimed to use a track's previous positions to predict its next position with a prediction function and use this information to assist the model. In some approaches, we added a fourth channel containing the motion heatmap, while in other approaches, we highlighted the corresponding region in the image to achieve this.

### Normal Image

<img width="493" height="395" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG407-Methodology-Normal%20Image.png" /> 

Highlighted    

<img width="489" height="392" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG407-Methodology-Highlighted%20Image.png" />      

Heatmap
 
<img width="489" height="392" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/CENG407-Methodology-Heatmap.png" />



## **5\. Detection Model Approaches**

To determine the optimal balance between detection accuracy, temporal consistency, and real-time inference speed, we evaluated four distinct architectural strategies. This iterative process allowed us to identify the limitations of structural modifications and pivot towards a data-centric solution.

- **1\. Custom Hybrid 4-Channel Architecture:** An initial experimental network designed from scratch, featuring a Hybrid CNN-Transformer backbone and Group Normalization. It was explicitly built to process a 4-channel input tensor (RGB + Motion Prior) for early fusion of appearance and motion cues.
- **2\. Modified 4-Channel YOLO:** An attempt to adapt YOLO detectors by modifying the first convolutional layer to accept 4 channels. This approach aimed to combine YOLO with the motion prior but faced challenges regarding the default Ultralytics library.
- **3\. YOLO Normal and Highlighted Training:** We considered how to add a motion prior to the classic YOLO with its standard 3-channel structure. We decided to implement this through the data by creating a highlighted dataset. Then, we trained the YOLO model using both the normal and highlighted datasets together.
- **4\. Two Separate Models:** To stabilize training and prevent learning conflicts between datasets, two separate YOLO models were implemented: one for standard object detection and another designed to utilize motion-prior-enhanced inputs.

## **5.1 Custom Hybrid 4-Channel Architecture:**

<img width="611" height="581" alt="resim" src="https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/Custom%20Hybrid%204-Channel%20Architecture.png" />


### **5.1.1 Input Data Representation**

The input stage acts as the interface between the raw camera feed and the deep learning model. The input module is designed to combine visual features with tracking predictions. The data fed into the backbone is a 4-channel tensor (640×512×4) composed of RGB + motion heatmap.

This Motion Prior is derived from the Prediction Function which calculates the target's next probable coordinates. By feeding this prediction back into the input as a heatmap, our aim was to allow the Model Backbone to prioritize features in the predicted area.

### **5.1.2 Detection Architecture**

The implemented architecture is a custom-designed detector. The network integrates a Hybrid CNN-Transformer Backbone with a Feature Pyramid Network (FPN) and a Decoupled Detection Head. The detailed structure is described below.

### **Backbone:**

The backbone extracts multi-scale features from a 4-channel input composed of RGB and motion information. It follows a hierarchical CNN design with a stem layer and four convolutional stages that progressively reduce spatial resolution while increasing channel depth. Group Normalization is used instead of Batch Normalization to stabilize training with small batch sizes. In the final stage, a Global Transformer block is integrated to capture long-range dependencies and global contextual information, complementing local features learned by convolutional layers.

### **Neck: Multi-Scale Feature Aggregation (FPN) Neck**

The YOLO-like neck is designed to handle scale variation by fusing features from multiple backbone stages. It uses lateral connections and a top-down pathway to upsample high-level semantic features and combine them with higher-resolution shallow features. This feature fusion produces multi-scale output maps (p2, p3, p4), where p2 preserves fine details for small object detection and p4 provides stronger semantic information for larger objects.

### **Detection Head**

The YOLO-like head performs final predictions independently on each feature pyramid level (p2, p3, p4). It follows a decoupled design with separate branches for classification and localization. For each scale, a 1×1 convolutional classification branch predicts objectness scores, while a parallel regression branch outputs bounding box offsets. Applying the head across multiple pyramid levels enables scale-aware detection, allowing small objects to be detected at higher-resolution features and larger objects at lower-resolution features.

### **Implementation Challenges**

We built this model completely from scratch. Unlike other methods, it did not start with pre-trained weights. This meant it required a lot of training and still struggled to achieve the desired metrics, which were the main challenges of this approach.

## **5.2 Modified 4-Channel YOLO:**

Following the custom architecture experiments, we attempted to adapt YOLO (You Only Look Once) architecture to directly accept the temporal motion information. The objective was to combine the proven inference speed and detection accuracy of YOLO with the "Motion Prior" logic.

### **5.2.1 Structural Modification** 

Standard YOLO models are designed to process 3-channel RGB images. To integrate the motion prior without losing spatial correspondence, we modified the model's entry point:

- **Input Tensor Expansion:** 
The input layer was redefined to accept a 4-channel tensor (RGB + Motion Heatmap), where the first three channels represent the RGB data and the fourth channel represents the heatmap of the predicted target location.
- **Backbone Adaptation:** The first convolutional layer (stem) of the YOLO backbone was structurally altered. The input channel parameter (in_channels) was increased from 3 to 4, adding a new set of learnable filters dedicated to processing the motion heatmap.

### **5.2.2 Implementation Challenges:**

Expanding the input from three to four channels breaks compatibility with standard YOLO architectures and prevents the use of pre-trained weights. In addition, processing a motion heatmap with deep convolutional layers is methodologically inefficient, as CNN kernels are designed for high-frequency visual features rather than sparse, low-frequency spatial maps. This results in increased computational cost without producing meaningful feature representations.

## **5.3 Normal and Highlighted Training:**

We trained the YOLO model using a standard 3-channel (RGB) drone dataset. To enhance the model's performance, we first used the prediction_function to generate highlighted images from the original dataset. These highlighted images emphasize the areas where the model predicts objects.  
Next, we combined the original dataset and the highlighted dataset to create a joint training set. The model was then trained on this combined dataset. Our aim was for the model to learn from both normal and emphasized features, improving its ability to detect drones in various conditions.

### **Implementation Challenges:**

One of the main challenges was that when combining the two datasets, the model oscillated between them and never learned in a balanced and stable manner. This made it difficult for the model to generalize effectively across both normal and highlighted data.

## **5.4 Two Separate Models (Proposed Method):**

To solve the stability issues from the previous method and the learning problems caused by using two datasets together, we decided to use two separate YOLO models. The first model was trained on the normal dataset, while the second model was trained on the highlighted dataset. The first model was used for initial detection, and the second model was used to leverage the motion prior information.

The first model, trained on the normal dataset, ensures stable and reliable detection under standard conditions. The second model, trained on the highlighted dataset, leverages motion priors to detect drones in areas where movement is likely. By combining these models, we benefit from both stable baseline detection and enhanced sensitivity to probable motion regions, improving overall tracking accuracy and robustness.

## **6\. Model Training**

The original dataset contained approximately 150,000 images. Since consecutive video frames were visually very similar, we reduced redundancy by selecting frames at five-frame intervals (e.g., frame 0000, 0005, 0010). After this filtering process, 30,000 images remained.  
The reduced dataset was then divided into five equal subsets, and the models were trained using an incremental learning strategy, where training was performed sequentially on each subset.  
These dataset subsets were used differently in the third and fourth detection model methods.  
In Method 3, an additional highlighted dataset was created by emphasizing motion-related regions in the images. This highlighted dataset was combined with the original dataset, and a single YOLO model was trained using both datasets together.  
In Method 4, two separate YOLO models were trained on different datasets. The first model was trained using the original dataset and was used for standard object detection. The second model was trained using the highlighted dataset and was used to exploit motion prior information during tracking.

**Test & Evaluation**
After completing the system design, we moved to the testing and evaluation phase. To evaluate the tracking performance, we selected four widely used global metrics in drone tracking studies: MOTA, Precision, Recall, and State Accuracy.

## **7\. Evaluation Metrics**

**MOTA (Multiple Object Tracking Accuracy):**
MOTA measures the overall tracking performance by considering false positives, false negatives, and ID switches. A higher MOTA value indicates a more stable and accurate tracking system.

**Precision:**
Precision represents the ratio of correct detections to all detections produced by the model. High precision means that most detected objects are true drones, with fewer false alarms.

**Recall:**
Recall measures the ratio of correctly detected drones to all ground-truth drones. High recall indicates the system’s ability to detect most of the existing drones in the scene.

**State Accuracy (StateAcc):**
State Accuracy evaluates how accurately the tracker maintains the correct state of an object over time, including position consistency and ID stability during tracking.

**Overall Test Results**
The initial evaluation on the full test dataset produced the following average results:

| Metric     | Value |
|------------|-------|
| MOTA       | 0.6269 |
| Precision  | 0.9631 |
| Recall     | 0.6422 |
| StateAcc  | 0.4397 (worldwide trackers average: 42.6 worldwide best tracker: 0.68) |


The test dataset contains several challenging scenarios, such as drones hovering in front of buildings, passing behind structures, motion blur, occlusions caused by trees, and low-visibility frames. Since the current goal of this study is to achieve basic and stable tracking, these scenarios were labeled as challenging and evaluated separately.

**Evaluation on Simple Scenarios**

After excluding the challenging cases, the evaluation was repeated on simpler tracking scenarios. The results are shown below:

| Metric    | Overall | Simple Cases | Improvement |
|-----------|---------|--------------|-------------|
| MOTA      | 0.6226  | 0.8663       | +0.2438     |
| Precision | 0.9626  | 0.9803       | +0.0177     |
| Recall    | 0.6380  | 0.8887       | +0.2507     |
| StateAcc | 0.4352  | 0.6825       | +0.2474 (worldwide trackers average: 42.6 worldwide best tracker: 0.68) |


These results show that the proposed system performs very well in simple tracking conditions, achieving high precision, recall, and tracking stability.
**Discussion**
The lower performance in challenging scenarios is mainly due to limited training data and the absence of specialized handling for heavy occlusions and extreme visual degradations. However, the strong performance in simpler cases demonstrates the effectiveness and correctness of the proposed tracking pipeline.
Therefore, this project should be considered ongoing and open to further improvement, especially by increasing the amount of training data and incorporating more advanced handling of challenging scenarios.


## *Demo:*

![output8optimizegif](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Aerial-Tracking-Detection-System/blob/main/Images/DEMO.gif)



## **8\. References**

H. Zhang, X. Li, and Y. Wang, "Enhancing YOLOv8 for Small Object Detection in Traffic Scenes," arXiv preprint arXiv:2408.04786, 2024. [Online]. Available: https://arxiv.org/abs/2408.04786

J. Jocher et al., "YOLO by Ultralytics," 2023. [Online]. Available: https://github.com/ultralytics/yolov8

R. B. Girshick, py-faster-rcnn, 2015. [Online]. Available: https://github.com/rbgirshick/py-faster-rcnn. [Accessed: Nov. 28, 2025].

T. Shehzadi, K. A. Hashmi, D. Stricker, and M. Z. Afzal, "Object Detection with Transformers: A Review," arXiv preprint arXiv:2306.04670, 2023. [Online]. Available: https://arxiv.org/abs/2306.04670

Y. Zhang, C. Wang, Y. Wang, and X. Zhang, "ByteTrack: Multi-Object Tracking by Associating Every Detection Box," arXiv preprint arXiv:2110.06864, 2021. [Online]. Available: https://arxiv.org/abs/2110.06864

Bewley, A., Ge, Z., Ott, L., Ramos, F., & Upcroft, B. (2016). Simple online and realtime tracking. 2016 IEEE International Conference on Image Processing (ICIP), IEEE. Available: https://doi.org/10.1109/ICIP.2016.7533003

Wojke, N., Bewley, A., & Paulus, D. (2017). Simple online and realtime tracking with a deep association metric. 2017 IEEE International Conference on Image Processing (ICIP). IEEE. Available: https://doi.org/10.1109/ICIP.2017.8296962

Zarur, A. (2020). DeepSORT-Realtime: Simple, fast object tracking with deep learning. GitHub repository. Available:https://github.com/levan92/deep_sort_realtime

Kalman, R. E. (1960). A new approach to linear filtering and prediction problems. Journal of Basic Engineering, 82(1), 35–45. Available: https://doi.org/10.1115/1.3662552

Kuhn, H. W. (1955). The Hungarian method for the assignment problem. Naval Research Logistics Quarterly, 2(1–2), 83–97. Available: https://doi.org/10.1002/nav.3800020109

B. Huang et al., "Anti-UAV410: A Thermal Infrared Benchmark and Customized Scheme for Tracking Drones in the Wild," IEEE Trans. Pattern Anal. Mach. Intell., 2023. [Online]. Available: https://github.com/HwangBo94/Anti-UAV410

"Focus to learn more," arXiv preprint arXiv:2504.13604, Apr. 2025. doi: 10.48550/arXiv.2504.13604. [Online]. Available: https://arxiv.org/abs/2504.13604