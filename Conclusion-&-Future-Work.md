# *Conclusion*

This project presents a highly efficient, two-stage object tracking system engineered specifically to operate in restricted environments where other modern models completely fail. By prioritizing fundamental computer engineering principles over brute-force artificial intelligence, we deliver a robust, real-time tracking solution for platforms where running traditional heavy AI is physically impossible.

Our system's extreme efficiency is built on a custom, conditional routing architecture rather than a single, heavy neural network. The algorithmic pipeline operates as follows:

### **1-Initial Detection:** 
A lightweight YOLOv26n "Noisy" model scans the full frame to locate the target.

### **2-Mathematical Prediction:**
Once a target is found, we do not waste computational power by scanning the entire next frame. Instead, our custom dynamic point weighted regression function calculates the target's trajectory and mathematically predicts its next position(lightweight, the processing requirements are negligible).

To evaluate the accuracy of our spatial logic, we tested the performance of the dynamic point weighted regression function. At $k=5$, the function successfully achieved a future Intersection over Union (IoU) of 0.35 between the predicted area and the actual target location. This level of overlap provides a highly reliable Region of Interest (ROI), ensuring the target remains clearly visible for the Expert model.


### **3-Focused Tracking:**
Based on this geometric prediction, the system isolates and highlights a specific Region of Interest (ROI). This highlighted image is then fed exclusively to the "Expert" model.

Unlike the heavy Vision Transformer (ViT) architectures analyzed in recent literature, which drop to completely unusable frame rates (e.g., 1-3 FPS) on embedded edge devices like the Jetson series, our pipeline thrives under severe hardware limitations, maintaining stable and high FPS.

The advantages of our system are not limited to edge computing. Even under ideal conditions with massive computational power (such as an NVIDIA RTX 3090), our pipeline operates up to 40 times faster than top-tier models like SiamDT or ROMTrack. In exchange for this incredible, 40-fold speed advantage, our system delivers a highly acceptable average tracking accuracy (51.85 SA). We successfully demonstrate that sacrificing a few accuracy points to achieve extreme inference speeds is a much smarter and more practical trade-off for real-world defense applications.

Unlike DeepSORT[3], which relies on a time-series expert as the primary decision-maker, our system completely reverses this dynamic. By using our mathematical regression solely to highlight the region of interest, we ensure that the visual detection model remains the ultimate authority for the final bounding box.

Despite these massive speed advantages, our system has a few specific limitations:

### **Complex Occlusions:** 
Because we prioritize hardware efficiency, our accuracy in highly complex visual scenarios—such as severe, prolonged occlusions or extreme target deformations—cannot entirely match heavy global-search models.

### **Pipeline Dependency:**
Our tracking loop strictly depends on the Noisy model's initial detection. If the first detection fails or loses the target completely, the Expert model cannot engage, requiring the system to restart the search phase.

## **Comparison with other Tracking Architectures (AntiUAV410 Test Data)**

| Tracking Architecture | Architecture Base | State Accuracy (SA) | Inference Speed (RTX 3090) | Edge Device Speed (Estimated Jetson Orin) | Computational Load / Complexity | Edge AI Suitability |
|---|---|---|---|---|---|---|
| SiamDT | Global ViT | 66.34 | 8 FPS | < 1 FPS (Unusable) | Extremely Heavy (~225.3 G-MACs) |  Not Suitable |
| SeqTrack | Transformer | 50.50 | ~45 FPS | ~8 FPS | Heavy (~32.0 G-MACs) |  Not Suitable |
| OSTrack-256 | Transformer | 52.47 | 137 FPS | ~20 - 25 FPS (Insufficient) | Heavy (~29.1 G-MACs) |  Limited |
| ARTrack-256 | Auto-Regressive | 47.17 | ~30 FPS | ~5 FPS (Slideshow-Level) | Very Heavy (~32 G-MACs)|  Not Suitable |
| YOLOv26n + Regression (Ours) | CNN + Math | 51.85 | 300+ FPS | 100+ FPS (Smooth) | Ultra Lightweight (5.4 B-FLOPs) |  Highly Suitable |

Overall, this project successfully redefines the speed-accuracy trade-off. By combining lightweight neural networks with strong, geometry-based logic, we have delivered a practical engineering solution that runs seamlessly where others cannot, offering unmatched speed with highly competitive accuracy.

# *Future Work:*

There are several promising directions for future research and development to further enhance its capabilities:

**Multi-Camera Cooperative Tracking:**  
Currently, the system operates on a single visual feed. In the future, we plan to implement a cooperative tracking network across multiple cameras or a swarm of drones. By sharing geometric coordinates and temporal data between different nodes, the system could maintain a global tracking state even if one camera temporarily loses its visual line of sight.

**Advanced Embedded Optimizations:**  
Although our pipeline is highly efficient, further hardware-specific optimizations can be applied. We aim to explore INT8 quantization for TensorRT engines and utilize dedicated Deep Learning Accelerators (DLA) found on modern edge devices such as NVIDIA Jetson AGX Orin. This would maximize frame rate while significantly reducing total power consumption (Watts).

**Alternative Prediction Functions:**  
The dynamic weighted regression effectively guides the Expert model, but we plan to explore alternative lightweight mathematical models. For instance, an adaptive regression scheme where the $k$ value dynamically changes based on the target’s estimated velocity could further improve IoU performance beyond 0.35, especially for highly unpredictable targets.

**Multi-Modal Sensor Fusion (Radar/LiDAR):**  
To overcome limitations under severe visual occlusion, future iterations will focus on sensor fusion. By integrating radar or LiDAR inputs alongside EO/IR camera feeds, the initial detection phase could become significantly more robust against fog, extreme weather conditions, and camouflage, enabling a truly all-weather tracking system.

*Note on Data Sources:* Please note that the baseline tracking methodologies, comparative performance metrics (such as State Accuracy and MACs) discussed in this evaluation are sourced directly from the benchmark studies by Wang et al. [1] and Xie et al. [2]. Additionally, some hardware-specific performance metrics (such as certain FPS estimations) were mathematically estimated based on the architectural data provided in these two papers.

# *References*


[1] Y. Wang, T. Xu, and J. Li, "FocusTrack: A Self-Adaptive Local Sampling Algorithm for Efficient Anti-UAV Tracking," arXiv preprint arXiv:2504.13604, 2025. doi: 10.48550/arXiv.2504.13604.

[2]B. Xie, C. Zhang, F. Wang, P. Liu, F. Lu, Z. Chen, and W. Hu, "CST Anti-UAV: A Thermal Infrared Benchmark for Tiny UAV Tracking in Complex Scenes," arXiv preprint arXiv:2507.23473, 2025. doi: 10.48550/arXiv.2507.23473. https://arxiv.org/pdf/2507.23473

[3] T. Zhang, F. Shao, R. Zhang, Y. Zhuang, and L. Yang, "DeepSORT-Driven Visual Tracking Approach for Gesture Recognition in Interactive Systems," arXiv preprint arXiv:2505.07110, 2025. doi: 10.48550/arXiv.2505.07110.







