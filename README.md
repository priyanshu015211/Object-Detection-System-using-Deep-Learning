# Object Detection and Digit Localization using TensorFlow

A deep learning project focused on digit classification and object localization using TensorFlow and TensorFlow Datasets (TFDS). The model predicts both the digit class and the corresponding bounding box coordinates within generated images.

## Features

* Digit classification using deep learning
* Bounding box prediction and localization
* Synthetic image generation for training
* TensorFlow Dataset integration
* Visualization of predicted bounding boxes
* Image preprocessing and coordinate normalization

## Tech Stack

* Python
* TensorFlow
* TensorFlow Datasets (TFDS)
* NumPy
* Matplotlib
* PIL (Python Imaging Library)

## Dataset

The project uses the MNIST dataset loaded directly through TensorFlow Datasets (TFDS).

## Project Workflow

1. Load and preprocess MNIST digit images
2. Generate synthetic images with randomized digit placement
3. Normalize image coordinates and bounding boxes
4. Train a TensorFlow-based deep learning model for:

   * digit classification
   * bounding box prediction
5. Evaluate prediction and localization performance
6. Visualize predicted and actual bounding boxes

## Core Concepts Used

* Computer Vision
* Object Localization
* Deep Learning
* Bounding Box Regression
* TensorFlow Data Pipelines
* Image Processing

## Objective

The objective of this project is to build a deep learning-based digit localization system capable of identifying both object class and spatial position within generated images.

## Future Improvements

* Extend to multi-object detection
* Improve localization accuracy
* Add CNN-based architectures
* Integrate real-time inference
* Deploy as an interactive web application

## Installation

```bash
pip install -r requirements.txt
```

## Run the Notebook

```bash
jupyter notebook object_detection.ipynb
```

## Requirements

* tensorflow
* tensorflow-datasets
* numpy
* matplotlib
* pillow

## Author

Priyanshu R Bhagat
