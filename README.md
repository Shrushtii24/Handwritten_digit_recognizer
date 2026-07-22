# Handwritten Digit Recognizer

A Python-based Handwritten Digit Recognizer using a Convolutional Neural Network (CNN) trained on the MNIST dataset. The project also includes a Tkinter GUI where users can draw digits and get real-time predictions.

## Features

- Train a CNN model using the MNIST dataset
- Recognize handwritten digits (0-9)
- Interactive drawing canvas using Tkinter
- Real-time digit prediction with confidence score
- Pre-trained model (`mnist.h5`) included

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Tkinter
- Pillow (PIL)
- OpenCV (optional)
- PyWin32

## Project Structure

```
Handwritten-digit-recognizer/
│── train_digit_recognizer.py   # Train the CNN model
│── gui_digit_recognizer.py     # GUI for digit recognition
│── mnist.h5                    # Trained model
│── README.md
```

## Dataset

- MNIST Handwritten Digits Dataset
- 60,000 training images
- 10,000 testing images
- Image size: 28 × 28 pixels
- 10 output classes (Digits 0-9)

## Installation

1. Clone the repository

```bash
git clone https://github.com/your-username/Handwritten-digit-recognizer.git
```

2. Navigate to the project folder

```bash
cd Handwritten-digit-recognizer
```

3. Install the required libraries

```bash
pip install tensorflow keras numpy pillow pywin32
```

## How to Run

### Train the Model

```bash
python train_digit_recognizer.py
```

### Run the GUI

```bash
python gui_digit_recognizer.py
```

Draw a digit on the canvas and click **Recognise** to predict it.

## Model

- CNN Architecture
- Convolution Layers
- Max Pooling Layers
- Dense Layers
- Dropout for regularization
- Softmax output layer

## Output

The application displays:
- Predicted Digit
- Prediction Confidence (%)

## Future Improvements

- Improve model accuracy
- Support letters (A-Z)
- Better drawing interface
- Cross-platform compatibility
- Deploy as a web application

## Author

Shrushti Panchdhane
