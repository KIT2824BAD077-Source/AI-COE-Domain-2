Dog and Cat Image Classification Using CNN

Project Description

This project develops a Convolutional Neural Network (CNN) to classify images into two categories: Dog and Cat.

The model uses three convolutional layers to extract image features and identify whether the input image contains a dog or a cat.

Objectives

- To understand and implement a CNN model.
- To classify dog and cat images automatically.
- To learn image preprocessing and model training.
- To evaluate the model using accuracy.

Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Matplotlib
- Hugging Face Datasets
- Google Colab

Dataset

Dataset Name: Cat and Dog Image Dataset
Source: Hugging Face – "Bingsu/Cat_and_Dog"

The dataset contains images of cats and dogs. Images are resized to 64 × 64 pixels before training.

CNN Architecture

The model consists of:

1. Input Layer – 64 × 64 RGB image
2. Convolutional Layer 1 – 32 filters
3. Max Pooling Layer 1
4. Convolutional Layer 2 – 64 filters
5. Max Pooling Layer 2
6. Convolutional Layer 3 – 128 filters
7. Max Pooling Layer 3
8. Flatten Layer
9. Dense Layer – 128 neurons
10. Dropout Layer
11. Output Layer – Binary classification

Project Workflow

1. Load the dog and cat image dataset.
2. Preprocess and resize the images.
3. Build the CNN model with three convolutional layers.
4. Compile the model using the Adam optimizer.
5. Train the model using the training images.
6. Evaluate the model.
7. Predict whether a new image is a dog or a cat.

How to Run the Project

1. Open Google Colab.
2. Upload or open the project notebook.
3. Run all code cells in order.
4. Wait for the model training to finish.
5. Upload a new dog or cat image to test the prediction.

Output

The trained CNN model predicts whether the uploaded image belongs to the Dog or Cat category.

Conclusion

This project demonstrates how a Convolutional Neural Network can be used for image classification. By using three convolutional layers, the model learns image features and classifies dog and cat images.

