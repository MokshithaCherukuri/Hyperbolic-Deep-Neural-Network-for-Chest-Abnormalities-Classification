Project: Hyperbolic Deep Neural Network for Multi-Label Chest X-ray Classification Problem Statement Develop an AI-assisted system to accurately detect multiple thoracic diseases from a single chest X-ray image. Conventional CNN-based models represent features in Euclidean space, which does not effectively capture hierarchical relationships among diseases, leading to reduced performance for correlated and rare disease classes.

Objective Develop a robust multi-label chest X-ray classification model capable of predicting multiple diseases simultaneously.

Improve feature representation by integrating DenseNet121 with hyperbolic embeddings (Lorentz model) to capture hierarchical disease relationships.

Provide interpretable predictions using Grad-CAM to assist clinicians in understanding model decisions.

Deploy the trained model as an interactive Streamlit web application for real-time inference.

Evaluation Metrics Accuracy – Measures the overall prediction correctness.

Precision – Measures the proportion of predicted positive disease labels that are correct.

Recall – Measures the model's ability to detect actual disease cases.

F1-Score – Balances precision and recall for imbalanced multi-label data.

AUROC (Area Under the ROC Curve) – Evaluates the model's ability to distinguish between disease and non-disease classes across different decision thresholds. This is the primary metric because medical datasets are highly imbalanced.
