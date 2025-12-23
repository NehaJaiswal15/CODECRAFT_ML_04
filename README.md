# Hand Gesture Recognition using CNN

This project implements a **hand gesture recognition system** using a **Convolutional Neural Network (CNN)** to classify hand gestures from images. The model is trained on the **Leap Motion Hand Gesture Recognition dataset** and is designed for gesture-based human–computer interaction.

## Dataset
- Leap Motion Hand Gesture Recognition Dataset  
- https://www.kaggle.com/gti-upm/leapgestrecog  
- Images are grayscale, resized to **64×64**, and normalized  
- Dataset is not included in the repository

## Approach
- Image preprocessing (grayscale, resize, normalization)
- CNN model with convolution, pooling, and dense layers
- Train–test split with early stopping
- Multi-class classification using Softmax

## Results
- Test Accuracy: **~99%**
- Efficient training on CPU with limited samples per class

## Technologies Used
- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- scikit-learn

## Author
**Neha Jaiswal**  
CodeCraft Internship
