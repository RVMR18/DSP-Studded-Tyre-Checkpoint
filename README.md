Engineering Decision Memo: Studded Tyre Checkpoint

Recommended System

Based on my experimental results, I recommend using YOLO11n-cls as the main classification system. It achieved 90.5% accuracy, 84.1% precision, 100% recall and 91.4% F1-score on the original test images. The classical SVM classifier achieved 66.2% accuracy. Therefore, YOLO performed better than the classical method.

Classification Errors and Threshold

I think false positives are more serious because an innocent driver could receive an unfair fine. However, false negatives are also important because a vehicle with studded tyres could pass without being detected.

Future Improvements

In the future, I would collect more images from different tyre manufacturers, tread patterns and camera angles. I would also include images taken during rain, at night and under different lighting conditions. More non-studded winter tyre images would be useful because some of these images were incorrectly classified as studded. Finally, I would collect more images from real roadside environments to improve the system's performance.
