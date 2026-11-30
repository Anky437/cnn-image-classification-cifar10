# CNN Image Classification using CIFAR-10

## Project Overview

This project implements a Convolutional Neural Network (CNN) using TensorFlow and Keras to classify images from the CIFAR-10 dataset into 10 different categories.

The model uses convolutional layers, max pooling, batch normalization, dropout regularization, and data augmentation to learn image features and improve classification performance.

## Objectives

- Build a CNN architecture for image classification.
- Apply data augmentation to improve model generalization.
- Train the model using TensorFlow and Keras.
- Implement early stopping to reduce overfitting.
- Evaluate model performance using standard classification metrics.

## Dataset

**CIFAR-10 Dataset**

- 60,000 colour images.
- 50,000 training images.
- 10,000 testing images.
- Image dimensions: 32 × 32 × 3.
- 10 image categories.

Dataset categories:
Airplane, Automobile, Bird, Cat, Deer, Dog, Frog, Horse, Ship and Truck.

Dataset was loaded using the Hugging Face Datasets library.

## CNN Architecture

The model consists of:

1. Input layer (32 × 32 × 3).
2. Data augmentation.
3. Three convolutional blocks with 32, 64 and 128 filters.
4. ReLU activation and max pooling.
5. Batch normalization.
6. Flatten layer.
7. Fully connected dense layer with 128 neurons.
8. Dropout regularization (50%).
9. Softmax output layer with 10 classes.

**Total parameters:** 357,482

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Training Configuration

- Optimizer: Adam
- Loss function: Sparse Categorical Crossentropy
- Maximum epochs: 20
- Batch size: 64
- Early stopping: Enabled
- Validation loss monitoring: Enabled
- Data augmentation: Random flipping, rotation and zooming

## Model Performance

The trained model achieved the following results on the separate CIFAR-10 test dataset:

| Metric | Score |
|---|---:|
| Test Accuracy | 72.27% |
| Macro Precision | 72.77% |
| Macro Recall | 72.27% |
| Macro F1-Score | 71.89% |
| Test Loss | 0.8175 |

The model performed particularly well on automobile images, while cat images were comparatively more challenging to classify.

## Project Files

- `CNN_Image_Classification_CIFAR10.ipynb` — Complete implementation and execution notebook.
- `cnn_cifar10_results.zip` — Trained model, project report, classification report, confusion matrix, training graphs, sample predictions and training history.

## How to Run

1. Download the Jupyter Notebook from this repository.
2. Open Google Colab.
3. Upload the notebook.
4. Execute the notebook cells sequentially.
5. The dataset will be downloaded automatically.
6. Train and evaluate the CNN model.

## Conclusion

This project demonstrates the implementation of a CNN for multi-class image classification using TensorFlow and Keras. Data augmentation and dropout regularization were used to improve generalization. The model achieved 72.27% test accuracy on CIFAR-10, demonstrating the effectiveness of convolutional neural networks in image classification.

---

**Project Type:** Academic Assignment / On-the-Job Training (OJT)  
**Domain:** Artificial Intelligence and Machine Learning  
**Framework:** TensorFlow / Keras
