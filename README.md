# Concrete Bridge Deck Crack Detection

A Streamlit web application for automated detection of cracks on concrete bridge deck surfaces using deep learning. The application uses a two-stage inference pipeline: an anomaly detector first verifies that the uploaded image is actually a concrete surface, and a dedicated classification model then predicts whether the surface is cracked or non-cracked.

## Overview

Manual inspection of bridge decks for structural cracks is time-consuming and requires trained personnel. This application provides a lightweight, image-based screening tool that allows a user to upload a photograph of a concrete surface and receive an instant prediction of its condition, along with a confidence score.

## Features

- **Image upload** — Accepts `.jpg`, `.jpeg`, and `.png` image files through a simple web interface.
- **Out-of-distribution (OOD) filtering** — Before classification, an autoencoder-based anomaly detector checks whether the uploaded image resembles a concrete surface at all, rejecting irrelevant images (e.g., photos of people, objects, or scenery).
- **Crack classification** — A trained convolutional model classifies valid concrete images as either **Cracked** or **Non-Cracked**.
- **Confidence-aware output** — Predictions with confidence between 0.4 and 0.6 are flagged as uncertain, prompting the user to upload a clearer image rather than returning a potentially unreliable result.
- **Cached model loading** — Models are loaded once and cached using Streamlit's resource caching for fast repeated inference.

## How It Works

1. **Preprocessing**
   The uploaded image is converted to RGB, resized to `120 x 120` pixels, and normalized to the `[0, 1]` range before being expanded into a batch of size 1.

2. **Anomaly Detection**
   The preprocessed image is passed through an autoencoder (`anomalyDetector.keras`). The mean squared reconstruction error between the input and its reconstruction is compared against a pre-computed threshold (`anomalyThreshold.txt`). If the error exceeds the threshold, the image is rejected as not being a concrete surface.

3. **Crack Classification**
   If the image passes the anomaly check, it is passed through the crack detection model (`crackDetectionModel.keras`), which outputs a probability. Based on this probability:
   - **0.4 – 0.6** → Result is flagged as uncertain.
   - **> 0.5** → Classified as **Cracked**.
   - **≤ 0.5** (outside the uncertain band) → Classified as **Non-Cracked**.

   The displayed confidence score is normalized to reflect certainty toward the predicted class.

## Project Structure

```
.
├── app.py                     # Main Streamlit application
├── crackDetectionModel.keras  # Trained crack classification model
├── anomalyDetector.keras      # Trained autoencoder for OOD/anomaly detection
├── anomalyThreshold.txt       # Reconstruction error threshold for anomaly detection
└── README.md
```

## Requirements

- Python 3.9+
- streamlit
- tensorflow
- numpy
- Pillow

Install dependencies with:

```bash
pip install streamlit tensorflow numpy pillow
```

## Usage

1. Ensure `crackDetectionModel.keras`, `anomalyDetector.keras`, and `anomalyThreshold.txt` are located in the same directory as the application script.
2. Run the application:

```bash
streamlit run app.py
```

3. Open the local URL provided by Streamlit in your browser.
4. Upload an image of a concrete surface and view the prediction.

## Model Details

| Component            | Purpose                                       | Input Size    |
|-----------------------|-----------------------------------------------|---------------|
| Anomaly Detector       | Verifies input is a valid concrete surface   | 120 × 120 × 3 |
| Crack Detection Model  | Classifies surface as Cracked / Non-Cracked  | 120 × 120 × 3 |

Both models expect normalized pixel values in the range `[0, 1]`.

## Limitations

- Prediction accuracy depends on image clarity, lighting conditions, and camera angle.
- The anomaly threshold is fixed at training time and may require recalibration if the operating environment changes significantly.
- This tool is intended as a preliminary screening aid and should not replace certified structural inspection.

## Future Improvements

- Support for batch image uploads and PDF report generation.
- Localization of crack regions using segmentation or bounding boxes.
- Severity grading of detected cracks.

---

**Author:** 22/EG/EE/1979
## Abraham Joe 
