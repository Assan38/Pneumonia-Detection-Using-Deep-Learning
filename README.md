# PneumoAI

PneumoAI is an AI-based system for detecting pneumonia from chest X-ray images. It uses a ResNet50 deep-learning model to classify an uploaded X-ray as **Normal** or **Pneumonia**.

The project includes a Flask web application that allows users to upload an X-ray image and view the prediction, confidence score, and Grad-CAM explanation.

## About the Project

Pneumonia is a serious respiratory infection that requires accurate and timely diagnosis. This project demonstrates how artificial intelligence can assist with chest X-ray analysis by providing an automated second-opinion tool.

The system is based on transfer learning with the ResNet50 convolutional neural network. The model was trained and fine-tuned to identify patterns associated with pneumonia and normal chest X-ray images.

## How It Works

1. The user uploads a chest X-ray image.
2. The application preprocesses the image to a 224 x 224 pixel format.
3. The ResNet50 model predicts whether the image is Normal or Pneumonia.
4. The application displays the confidence score.
5. Grad-CAM generates a heatmap showing the regions that influenced the prediction.

## Technologies Used

- Python
- TensorFlow and Keras
- ResNet50
- Grad-CAM
- Flask
- OpenCV
- NumPy
- HTML, CSS, and Bootstrap

## Model Purpose

The model provides a visual and automated method for pneumonia detection. Grad-CAM improves interpretability by highlighting the lung regions that contribute most to the model's decision.

This project is intended for academic and educational use. It is not a certified medical diagnostic tool and should not replace evaluation by a qualified healthcare professional.
