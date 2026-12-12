# Chest X-Ray Pneumonia Classification

![Python](https://img.shields.io/badge/Python-3-blue) ![Deep Learning](https://img.shields.io/badge/Deep%20Learning-Computer%20Vision-orange) ![Task](https://img.shields.io/badge/Task-Binary%20Classification-green)

## Project Overview

This project explores the application of deep learning and computer vision to chest X-ray image classification. The objective is to develop a model that distinguishes between images labeled as normal and images labeled as pneumonia.

The project is intended for educational and machine learning research purposes.

## Dataset

The project uses the [Chest X-Ray Images (Pneumonia)](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia) dataset, published by Paul Mooney on Kaggle. It contains approximately 5,856 JPEG chest radiographs collected from pediatric patients aged one to five years at Guangzhou Women and Children's Medical Center, China.

### Class Labels

- **NORMAL:** Images labeled as normal.
- **PNEUMONIA:** Images labeled as pneumonia, including bacterial and viral cases.

### Dataset Structure

```text
chest_xray/
├── train/
│   ├── NORMAL/
│   └── PNEUMONIA/
├── val/
│   ├── NORMAL/
│   └── PNEUMONIA/
└── test/
    ├── NORMAL/
    └── PNEUMONIA/
```

## Project Workflow

1. **Data loading:** Import the labeled chest X-ray images.
2. **Exploratory data analysis:** Examine sample images, class distribution and image dimensions.
3. **Preprocessing:** Resize images, normalize pixel values and prepare training batches.
4. **Data augmentation:** Optionally apply appropriate training-only transformations to improve generalization.
5. **Model development:** Build a convolutional neural network (CNN) or use a pretrained image classification model through transfer learning.
6. **Training:** Optimize model parameters using the training data and monitor validation performance.
7. **Evaluation:** Assess classification performance on the independent test set.
8. **Prediction:** Preprocess unseen dataset images consistently and generate predicted class labels.

## Technologies

Suggested Python tools for this project:

- TensorFlow / Keras or PyTorch — deep learning
- NumPy — numerical operations
- Pillow or OpenCV — image preprocessing
- Matplotlib — visualization
- Scikit-learn — evaluation metrics
- Jupyter Notebook — experimentation

## Getting Started

1. Download the dataset from the Kaggle link above.
2. Extract the dataset into your local project directory.
3. Install the dependencies required by your implementation.
4. Open your project notebook or training script.
5. Train the model, evaluate it on the test set and inspect sample predictions.

## Model Evaluation

The following metrics can be used to assess the classifier:

| Metric | Description |
| --- | --- |
| Accuracy | Proportion of correctly classified images |
| Precision | Proportion of predicted pneumonia images correctly labeled |
| Recall | Proportion of pneumonia images correctly identified |
| F1-score | Harmonic mean of precision and recall |
| ROC-AUC | Ability to distinguish between the two classes across thresholds |
| Confusion matrix | Breakdown of correct and incorrect predictions |

Training and validation loss curves can also help identify overfitting. Actual model results should be added after evaluation; no performance values are assumed here.

## Limitations

- The dataset is imbalanced and has a very small predefined validation set.
- Images originate from a specific pediatric population, limiting generalizability.
- Training and validation data should be checked for duplicate images and patient-level overlap where identifiers are available.
- The model predicts dataset labels and cannot establish a medical diagnosis.
- This project is not clinically validated and must not be used to make medical decisions.

## Future Improvements

- Experiment with pretrained architectures such as ResNet, DenseNet and EfficientNet.
- Investigate class weighting and improved validation strategies.
- Compare multiple architectures using the same held-out test data.
- Explore Grad-CAM visualizations for model interpretability.
- Evaluate generalization on independent research datasets.

## References and Acknowledgments

- [Kaggle dataset — Paul Mooney](https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia)
- [Original dataset — Mendeley Data](https://data.mendeley.com/datasets/rscbjbr9sj/2)
- [Kermany et al. (2018), Identifying Medical Diagnoses and Treatable Diseases by Image-Based Deep Learning](https://doi.org/10.1016/j.cell.2018.02.010)

The dataset is attributed to its original creators and is listed under the CC BY 4.0 license in the Kaggle dataset description.
<img width="1030" height="1032" alt="image" src="https://github.com/user-attachments/assets/1b5b43eb-5995-41f6-8cf7-29b34ccfad9b" />

