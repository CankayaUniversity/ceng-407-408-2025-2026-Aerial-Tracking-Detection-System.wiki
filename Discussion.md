# *Discussion*

### Experiment 1: CLAHE Enhancement

In the first experiment, we tested whether CLAHE image enhancement can improve infrared drone detection performance. The idea was to increase image contrast and help the model detect drones more clearly. However, the results show that CLAHE does not improve performance. Precision decreased and overall mAP scores also dropped slightly, while recall increased only a little. This means the model started making more false detections. The reason for this is that CLAHE can also amplify noise in infrared images, and this noise may confuse the model instead of helping it. This also highlights a limitation of contrast-based preprocessing methods: they may not generalize well across different environmental conditions, especially when sensor noise is significant.

---

### Experiment 2: 3-Channel Highlight Representation

In the second experiment, we applied a 3-channel highlight representation to improve feature visibility. The goal was to help the model focus better on important regions in the image. The results show a clear improvement in all metrics, including precision, recall, and mAP values. This indicates that the model learned better and detected drones more accurately. This improvement happens because highlighting the same information in all three channels strengthens important visual signals and makes them easier for the model to learn.


---

### Experiment 3: 1-Channel Highlight Method

In the third experiment, we tested a 1-channel highlight method to see if reducing redundant information could further improve performance. The results show that this method gives the best overall performance among all experiments. All metrics improved clearly, especially recall and mAP scores. This means the model detects more drones and makes more accurate predictions. This happens because using only one channel removes unnecessary duplicated information and allows the model to focus more directly on the most important features.

Despite these advantages for highlight-based methods, potential limitation of this method relies heavily on the quality of the highlight generation process; errors in this step could directly affect detection performance.

---

### Experiment 4: Temporal Information (C2PSA)

In the fourth experiment, we added temporal position information into the model using the C2PSA layer. The goal was to improve detection by using past position data. However, the results show almost no meaningful change in performance. Precision, recall, and mAP values stayed almost the same. This means the method does not provide real benefit. The reason may be that the spatial features from images are already strong enough, and the temporal information was not effectively integrated into the detection process. Also, adding temporal data increases model complexity without guaranteed performance gains.

---

### Experiment 5: Highlight Shape Comparison

In the fifth experiment, we compared different highlight shapes, including rectangle, circle, and ellipse, to represent predicted drone positions. The goal was to see which shape gives better tracking performance. The results show that the rectangle shape performs the best overall, especially in precision and mAP50-95. The ellipse increases recall slightly but reduces precision, while the circle performs the worst. This happens because rectangle shapes match object bounding boxes more naturally, while circle and ellipse shapes do not fit object geometry well.

---

### Experiment 6: Edge Deployment (Jetson Nano)

In the final experiment, we tested the model on a Jetson Nano 4GB device using FP16 precision to evaluate real-time performance on edge hardware. The model achieved about 62 ms inference time per frame and around 16 FPS. This shows that the system can run in real time even on low-power devices. Although performance is lower compared to desktop GPUs, it is still enough for practical drone detection tasks. This is mainly because FP16 reduces computation load and memory usage, making the model more efficient for embedded systems.

---

## Ethical Considerations

From an ethical perspective, drone detection systems can be used in sensitive surveillance contexts. While such systems may improve safety and security, they also raise concerns about privacy, potential misuse, and unintended monitoring of individuals or civilian areas. It is important to ensure that these technologies are deployed responsibly, with clear regulations and safeguards.

---

## Scalability

From a scalability perspective, the model is lightweight and efficient making it a cost-effective solution, so it can run on many different types of devices. It does not need high computational power, which makes it suitable for both powerful GPUs and low-power edge devices. This makes the model flexible and easy to use in different environments, including real-time applications on simple hardware.

---

## Conclusion

Overall, the experiments show that highlight-based improvements are the most effective method, especially the 1-channel highlight approach. On the other hand, CLAHE and temporal position injection do not provide meaningful improvements. The system is also suitable for real-time deployment on edge devices like Jetson Nano.
