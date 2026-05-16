# Handwritten Digit Recognition Using Deep Neural Networks

A high-performance deep learning project that classifies handwritten digits (0-9) from the famous MNIST dataset. This implementation focuses on using modern regularization techniques like Batch Normalization and Dropout to achieve high accuracy and stable training.

## Overview

The goal of this project is to build a Robust Artificial Neural Network (ANN) capable of recognizing handwritten digits with high precision. By leveraging the **TensorFlow/Keras** framework, the model processes 28x28 grayscale images and outputs the most probable digit class using a Softmax activation.

## Dataset Information

The project utilizes the **MNIST (Modified National Institute of Standards and Technology)** dataset:

- **Total Samples**: 70,000 grayscale images.
- **Training Set**: 60,000 images.
- **Test Set**: 10,000 images.
- **Resolution**: 28x28 pixels.
- **Classes**: 10 (Digits 0 through 9).

## Process & Methodology

I followed a structured machine learning pipeline to ensure the model's reliability:

1. **Data Exploration**: Visualized sample digits and checked class distributions to understand the input data.
2. **Preprocessing**:
   * **Normalization**: Scaled pixel values from [0, 255] to [0, 1] to accelerate convergence and reduce sensitivity to input scale.
   * **Label Encoding**: Converted integer labels to one-hot encoded vectors for compatibility with Categorical Crossentropy loss.
3. **Architecture Design**: Built a Sequential model with:
   * **Fully Connected (Dense) Layers**: Three hidden layers (256, 128, and 64 neurons) to learn complex patterns.
   * **Batch Normalization**: Applied to ensure internal covariate shift is minimized, leading to faster training.
   * **Dropout**: Implemented (30% and 20%) to prevent the model from relying too heavily on specific neurons, thereby reducing overfitting.
4. **Training**:
   * **Optimizer**: Adam (learning rate = 0.001).
   * **Loss Function**: Categorical Crossentropy.
   * **Validation**: 10% of training data was used for real-time monitoring of validation loss/accuracy.
5. **Evaluation**:
   * Visualized training vs. validation curves.
   * Generated a **Confusion Matrix** to identify specifically which digits (like 4 and 9) the model occasionally confuses.

## Libraries Used

| Library                    | Purpose                                                                    |
| :------------------------- | :------------------------------------------------------------------------- |
| **TensorFlow/Keras** | Primary framework for building and training the Deep Neural Network.       |
| **NumPy**            | Used for efficient numerical operations and array manipulations.           |
| **Matplotlib**       | Essential for plotting sample images and performance graphs.               |
| **Seaborn**          | Used to create an aesthetically pleasing heatmap for the Confusion Matrix. |

## Results

The model achieved an impressive **97.93% accuracy** on the unseen test set, demonstrating strong generalization capabilities. The loss curves indicate minimal overfitting, thanks to the effective use of Dropout and Batch Normalization.

## Project Structure

- `Handwritten Digit Recognition Using Deep Neural Networks.ipynb`: The complete source code, including data visualization and evaluation.
- `README.md`: Project documentation.
- `requirements.txt`: List of Python dependencies.
- `.gitignore`: Files to be excluded from version control.
- `LICENSE`: Open-source license for the repository.

---

## Author

**Md. Tausif Jafar**
