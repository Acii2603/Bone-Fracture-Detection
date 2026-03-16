# Body-Part-Aware Ensemble Learning for Bone Fracture Detection

This repository implements an anatomically specialized deep learning framework for the automated diagnosis of bone fractures from X-ray radiographs. By moving away from monolithic "one-size-fits-all" models, this approach partitions the problem space by anatomical region to achieve clinical-grade performance.

## 🚀 Key Features
* **Anatomical Partitioning:** Routes radiographs to specific processing tracks (wrist, elbow, finger, forearm, hand, humerus, and shoulder) to simplify the decision boundaries the neural networks must learn.
* **Architectural Diversity:** Employs four distinct state-of-the-art architectures to leverage different inductive biases:
    * **ConvNeXt & EfficientNet:** Optimized for high-frequency textural disruptions (cracks) in compact structures like hands and wrists.
    * **Vision Transformers (ViT):** Utilized to identify global geometric misalignments in long bones via multi-head self-attention.
    * **ResNet-18:** Serves as a robust baseline and feature extractor.
* **Bayesian Optimization:** Implements the Tree-structured Parzen Estimator (TPE) via Optuna to efficiently identify optimal hyperparameters.
* **Clinical Explainability:** Integrates **Grad-CAM** for CNNs and **Attention Rollout** for ViTs to highlight pixels influential to the diagnosis.

## 📊 Performance & Results
The framework was evaluated on the **MURA dataset** (40,005 radiographs). The Body-Part-Aware approach achieved an average accuracy gain of **10.69%** over the global baseline.

| Body Part | Baseline (ResNet-18) | Proposed (Ensemble/Optimized) | Accuracy Gain | Winning Architecture |
| :--- | :--- | :--- | :--- | :--- |
| **Forearm** | 55.48% | **78.73%** | **+23.25%** | **ViT-Base** |
| **Hand** | 58.91% | **78.91%** | **+20.00%** | **ConvNeXt** |
| **Humerus** | 82.63% | **88.88%** | **+6.25%** | **ConvNeXt** |
| **Finger** | 68.11% | **77.65%** | **+9.54%** | **Ensemble** |

## 🛠️ Methodology
1. **Preprocessing:** Robust pipeline including "Resize with Pad" to 224x224 to prevent bone distortion and affine transformations for augmentation.
2. **Training:** Utilizes Weighted Binary Cross-Entropy to handle class imbalance.
3. **Ensemble Aggregation:** A soft voting mechanism averages logit outputs from specialized models to provide a calibrated consensus.
4. **Uncertainty Calibration:** Applies temperature scaling and entropy computation to flag high-uncertainty predictions for manual review.

## 🏥 Clinical Impact
This framework is designed as a middleware layer between radiographic acquisition and PACS. In real-world triage settings, similar AI systems have demonstrated the potential to reduce report turnaround times by nearly 83%.

---
*Developed at the Faculty of Automatic Control and Computer Science, University POLITEHNICA Bucharest.*
