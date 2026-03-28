# Handwritten Digit Recognition (MNIST)

This project explores various machine learning paradigms applied to the classic MNIST handwritten digit classification dataset. It compares traditional algorithms with deep learning approaches, evaluating performance, compute cost, and accuracy matrices.

## Models Evaluated & Comparisons

| Model | Hyperparameters Tuned | Architecture / Approach | Evaluation Output |
| :--- | :--- | :--- | :--- |
| **K-Nearest Neighbors (KNN)** | `k` values (3, 5, 7), Weighting (`uniform`, `distance`) | Instance-based, distance metrics | Accuracy scores, Confusion matrices |
| **Logistic Regression** | Regularization `C` (`0.01`, `1.0`) | Multinomial with `lbfgs` solver | Accuracy scores, Confusion matrices |
| **Convolutional Neural Net (CNN)** | Filter sizes (`32`, `64`), Learning Rates (`0.001`, `0.0001`) | Keras Conv2D + MaxPooling + Dropout | Test loss & accuracy, Confusion matrices |

## Conclusion
Comparing these approaches highlights the tradeoff between simplicity and predictive power. While KNN and Logistic Regression serve as fast, interpretable baselines, the deep learning CNN architecture achieves superior classification accuracy by effectively capturing the spatial hierarchies inherent to handwritten image data. Tuning hyperparameters like filter sizes and learning rates further maximized the CNN's performance.

## Tech Stack
- **Language:** Python
- **Libraries:** TensorFlow, Keras, scikit-learn, NumPy, Matplotlib, Seaborn

## Setup & Execution

### Prerequisites
Python 3.8+ is recommended. This project uses Jupyter Notebook format for exploratory data visualization and model comparions.

### Installation
Clone the repository and install dependencies:
```bash
git clone https://github.com/Ksalgotra1/Handwritten-Digit-Recognition.git
cd Handwritten-Digit-Recognition
pip install -r requirements.txt
```

### Running the Code
Open the Jupyter notebook:
```bash
jupyter notebook digit_recognition.ipynb
```
Run all cells to download the MNIST dataset, train the KNN, Logistic Regression, and CNN models, and output the seaborn confusion matrices.

---
*Created by Krishna Salgotra*
