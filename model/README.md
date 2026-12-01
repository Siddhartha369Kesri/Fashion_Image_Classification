Trained CNN Model

Model Information

This folder contains the trained Convolutional Neural Network (CNN) model used for Fashion Image Classification.

Model File:
"fashion_mnist_cnn_model.keras"

Model Architecture:
- Conv2D: 32 filters
- MaxPooling2D
- Conv2D: 64 filters
- MaxPooling2D
- Flatten
- Dense: 128 neurons
- Dropout: 0.3
- Output: 10 classes

Model Performance:
- Test Accuracy: 90.61%
- Test Loss: 0.2640

Framework:
TensorFlow and Keras.

The saved model can be loaded for future predictions without retraining.
