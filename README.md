# EE19-Project
GET 324 mini project for group EE19
# Concrete Bridge Deck Crack Detection

A Streamlit web application that uses deep learning to detect cracks in concrete bridge deck images. The application combines a crack classification model with an anomaly detection model to ensure that only valid concrete surface images are analyzed.

## Features

- Upload concrete surface images (.jpg, .jpeg, .png)
- Detect whether the surface is **Cracked** or **Non-Cracked**
- Uses an anomaly detection model to reject non-concrete images
- Displays prediction confidence
- Warns users when the prediction confidence is uncertain
- Simple and interactive Streamlit interface

---

## Project Structure

```
project/
│
├── app.py
├── crackDetectionModel.keras
├── anomalyDetector.keras
├── anomalyThreshold.txt
├── requirements.txt
└── README.md
```

---

## Requirements

- Python 3.10+
- TensorFlow
- Streamlit
- NumPy
- Pillow

Install the required packages using:

```bash
pip install -r requirements.txt
```

Example `requirements.txt`

```text
streamlit
tensorflow
numpy
Pillow
```

---

## Running the Application

Start the Streamlit application by running:

```bash
streamlit run app.py
```

The application will automatically open in your default web browser.

---

## How It Works

### 1. Image Upload

The user uploads an image of a concrete surface.

### 2. Image Preprocessing

The uploaded image is:

- Converted to RGB
- Resized to **120 × 120**
- Normalized to values between **0 and 1**
- Expanded to match the model input shape

### 3. Anomaly Detection

The image is first passed through an autoencoder-based anomaly detection model.

The reconstruction error is computed:

```
Mean Squared Error = mean((Original - Reconstructed)^2)
```

If the reconstruction error exceeds the predefined threshold stored in `anomalyThreshold.txt`, the application rejects the image and informs the user that it does not appear to be a concrete surface.

### 4. Crack Classification

If the image passes anomaly detection, it is sent to the crack classification model.

Output interpretation:

- Prediction > 0.5 → Cracked
- Prediction ≤ 0.5 → Non-Cracked

The application also calculates the prediction confidence.

### 5. Uncertain Predictions

If the prediction falls between **0.40** and **0.60**, the application displays an uncertainty warning and recommends uploading a clearer image.

---

## Models Used

### Crack Detection Model

A TensorFlow/Keras binary classification model trained to classify concrete surfaces into:

- Cracked
- Non-Cracked

### Anomaly Detection Model

An autoencoder trained on valid concrete images.

Its purpose is to reject:

- Buildings
- Roads
- Trees
- Vehicles
- People
- Other non-concrete images

before crack classification.

---

## Input Specifications

Supported formats:

- JPG
- JPEG
- PNG

Input size:

```
120 × 120 pixels
```

Color format:

```
RGB
```

---

## Output

Possible outputs include:

### Cracked

```
Prediction: Cracked
Confidence: 96.42%
```

### Non-Cracked

```
Prediction: Non-Cracked
Confidence: 98.10%
```

### Invalid Image

```
This doesn't look like a concrete surface.
Please upload a photo of a concrete surface.
```

### Uncertain Prediction

```
Uncertain prediction (confidence: 0.53).
Try a clearer image.
```

---

## Technologies Used

- Python
- Streamlit
- TensorFlow / Keras
- NumPy
- Pillow

---

## Future Improvements

- Support batch image prediction
- Grad-CAM visualization for explainable AI
- Crack severity estimation
- Mobile-friendly interface
- REST API deployment
- Cloud deployment using Streamlit Community Cloud or Docker

---

## License

This project is intended for educational and research purposes. Ensure appropriate validation before using it in real-world structural health monitoring applications.

---

## Author

Developed as a deep learning application for automated concrete bridge deck crack detection using TensorFlow and Streamlit.
Reg number: 22/EG/EE/2009
