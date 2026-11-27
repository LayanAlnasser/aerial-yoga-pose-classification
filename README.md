
# Aerial Yoga Pose Classification

This computer vision project classifies aerial yoga poses from still images. It recognizes three poses: **Butterfly**, **Spiderman**, and **Vampire**.

## How It Works

1. MediaPipe Pose Landmarker detects body landmarks in each image.
2. The notebook uses the right shoulder, hip, knee, and ankle to create eight normalized coordinate features.
3. A Support Vector Machine (SVM) with an RBF kernel classifies the pose.
4. After training, you can upload a new image to see the predicted pose.

## Dataset and Results

The dataset contains **30 AI-generated images**, with **10 images per pose**. The model trained on 21 images and correctly classified all 9 images in the test set, achieving **100% test accuracy on this small synthetic dataset**.

The prototype identifies pose categories. Real-world performance still needs testing with real photos from different people and camera angles.

## How to Run

1. Download `Aerial yoga classification.ipynb` and open it in Google Colab.
2. Run the cells in order. When prompted, upload the dataset ZIP containing the three pose classes.
3. Run the training cell to view the classification report and confusion matrix.
4. Run the final cell and upload one image to try a prediction.

## Tools

Python, Google Colab, MediaPipe, scikit-learn, pandas, and Matplotlib.
