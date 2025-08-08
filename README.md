🖋️ MNIST Digit Classification
This project demonstrates how to classify handwritten digits (0–9) from the MNIST dataset using machine learning and deep learning techniques. The goal is to train a model that can accurately recognize and predict digits from grayscale images.

📂 Dataset
Name: MNIST (Modified National Institute of Standards and Technology)

Samples: 70,000 grayscale images

Training set: 60,000 images

Test set: 10,000 images

Image size: 28 × 28 pixels

Classes: Digits from 0 to 9

The dataset is widely used for benchmarking image classification algorithms.

⚙️ Features of the Project
Data loading and preprocessing

Normalization of pixel values

Model training using Convolutional Neural Networks (CNN)

Accuracy evaluation on the test set

Visualization of predictions and misclassifications

📦 Requirements
bash
Copy
Edit
python>=3.8
tensorflow
numpy
matplotlib
Install dependencies with:

bash
Copy
Edit
pip install -r requirements.txt
🚀 How to Run
Clone this repository:

bash
Copy
Edit
git clone https://github.com/yourusername/mnist-digit-classification.git
cd mnist-digit-classification
Run the training script:

bash
Copy
Edit
python train.py
View results and predictions.

📊 Results
Model: CNN with ReLU activation and Softmax output

Test Accuracy: ~98% (may vary depending on training configuration)

Visualization of predictions:

Example Input	Predicted Label	True Label
7	7
2	2

