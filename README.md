# Handwritten Digit Recognition (MNIST)

A convolutional neural network (CNN) that recognises handwritten digits (0 to 9), with a Streamlit web app where you upload an image and get a prediction.

## Features

- CNN model built with TensorFlow, trained on the MNIST dataset
- Streamlit web app with image upload and instant prediction
- [Add if true: OpenCV preprocessing (resize, grayscale, normalise) before prediction]

## Results

- **Test accuracy:** [confirm your exact number from the training output, e.g. 98.x%]
- Dataset: MNIST, 60,000 training images and 10,000 test images (28x28 grayscale, digits 0 to 9)

## Model

- Architecture: [e.g. 2 convolution layers + max pooling + dropout + dense layers]
- Optimiser / epochs: [e.g. Adam, 10 epochs]
- Improvements: [what raised accuracy, e.g. normalisation, dropout, tuning, with before and after numbers]

## Tech Stack

Python, TensorFlow, CNN, OpenCV, NumPy, Streamlit

## How to Run

```bash
git clone https://github.com/lakshmipriyakanduri/Handwritten-Character-Recognition-1.git
cd Handwritten-Character-Recognition-1
pip install -r requirements.txt
python train.py          # trains and saves the model
streamlit run app.py     # starts the web app
```

## Screenshots
![Output 1](Screenshot%202026-04-28%20215034.png)

![Output 2](Screenshot%202026-04-29%20104245.png)

![Test accuracy and prediction](test_accuracy_and_prediction.png)

![App screenshot](screenshots/app.png)

## Limitations

- Recognises digits (0 to 9) only, not letters.
- Works best on a single, centred, dark digit on a plain light background.

## Author

Lakshmipriya Kanduri – [LinkedIn](https://linkedin.com/in/lakshmipriya-kanduri-a6624838a) | [GitHub](https://github.com/lakshmipriyakanduri)
