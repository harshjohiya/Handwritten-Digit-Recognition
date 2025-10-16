Handwritten Digit Recognition using CNN

This project is a deep learning model designed to recognize and classify handwritten digits from 0 to 9. It utilizes a Convolutional Neural Network (CNN) built with TensorFlow and Keras to achieve high accuracy on this classic machine learning problem.

Overview

The goal of this project is to create a robust classifier for the popular handwritten digits dataset. The notebook covers all the essential steps in a deep learning workflow:

Data Loading and Preprocessing: Loading the dataset and preparing it by reshaping, one-hot encoding, and normalizing the images.

Data Visualization: Plotting the distribution of digits and viewing sample images to understand the dataset.

Model Building: Designing a CNN architecture with multiple convolutional, pooling, and dense layers.

Training and Evaluation: Training the model with data augmentation to improve generalization and evaluating its performance on a validation set.

Dataset
The model is trained on a dataset containing 42,000 grayscale images of handwritten digits, each with a resolution of 28x28 pixels. The dataset is well-balanced, providing a similar number of examples for each digit class (0-9).

Model Architecture
The core of this project is a Convolutional Neural Network. The architecture consists of:

Multiple Conv2D layers with ReLU activation to learn hierarchical features from the images.

MaxPooling2D layers to downsample the feature maps and reduce computational complexity.

Dropout layers for regularization to prevent overfitting.

A Flatten layer to transition from convolutional to dense layers.

Dense layers for classification, with a final 10-unit Softmax layer to output the probability for each digit.

How to Use
Clone the repository:

Bash

git clone https://github.com/harshjohiya/Handwritten-Digit-Recognition.git
Install dependencies:

Bash

pip install numpy pandas matplotlib seaborn tensorflow
Run the Jupyter Notebook: Open and run the Handwritten_digit_recognition.ipynb notebook in a Jupyter environment.

Results 🚀
The model was trained for 30 epochs and achieved a final validation accuracy of approximately 98.8%, demonstrating its effectiveness in correctly classifying unseen handwritten digits.
