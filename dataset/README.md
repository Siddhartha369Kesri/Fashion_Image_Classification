Dataset – Fashion Image Classification
This project uses the Fashion-MNIST dataset, which is a collection of grayscale fashion product images.

Dataset Information:
- Total Training Images: 60,000
- Total Testing Images: 10,000
- Image Size: 28 × 28 pixels
- Number of Classes: 10
- Image Format: Grayscale

Dataset Classes:
1. T-shirt/Top
2. Trouser
3. Pullover
4. Dress
5. Coat
6. Sandal
7. Shirt
8. Sneaker
9. Bag
10. Ankle Boot

This file contains:
- X_train: Training images
- y_train: Training labels
- X_test: Testing images
- y_test: Testing labels

Data Preprocessing:
- Converted image data into float32.
- Normalized pixel values between 0 and 1.
- Reshaped images for CNN input.

Source:
Fashion-MNIST dataset provided through TensorFlow/Keras.
