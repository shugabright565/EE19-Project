# Concrete Bridge Deck Crack Detection (Group 19)

Engineering Mini-Project for **GET 324: Cloud Computing and AI Model Deployment for Engineering Applications**.

## 📌 Overview
This project presents an end-to-end computer vision pipeline that automatically classifies concrete bridge deck surfaces as **CRACKED** or **NON-CRACKED**. It leverages transfer learning via a pre-trained **MobileNetV2** backbone trained on the Kaggle Concrete Crack Images dataset and provides a real-time web application deployed on Streamlit Community Cloud.

## 📁 Repository File Tree
```text
.
├── app.py                     # Streamlit web application
├── crack_detection_model.h5   # Trained TensorFlow model artifact
├── requirements.txt           # Cloud deployment dependencies
└── README.md                  # Project documentation
22/EG/EE/2119
=======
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
=======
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
=======


Concrete Bridge Deck Crack Detection

Overview
--------
A Streamlit web app that detects cracks in concrete surfaces using two TensorFlow models:
- An anomaly detector to verify the input is a concrete surface.
- A binary classifier to predict "Cracked" vs "Non-Cracked".

When an image is uploaded, the app:
1. Resizes and normalizes the image.
2. Uses the anomaly detector to compute reconstruction error and compares it to a threshold.
3. If the image passes the anomaly check, uses the crack classifier to predict the label and confidence.
4. Shows warnings for uncertain predictions.

Requirements
------------
- Python 3.8+
- streamlit
- tensorflow (compatible with your saved models)
- numpy
- pillow

Example install:
pip install streamlit tensorflow numpy pillow

Files expected
--------------
Place these files in the same directory as the Streamlit app script:
- crackDetectionModel.keras — trained crack vs non-crack classifier (tf.keras model)
- anomalyDetector.keras — trained autoencoder/anomaly detector (tf.keras model)
- anomalyThreshold.txt — single float value representing the acceptable reconstruction error threshold

App usage
---------
1. Put the model files and anomalyThreshold.txt in the app directory.
2. Save the script (example name: app.py).
3. Run:
   streamlit run app.py
4. In the browser UI, upload a JPG/PNG image of a concrete surface.
5. The app will show the uploaded image and output one of:
   - Error: image does not look like a concrete surface (anomaly detector)
   - Warning: uncertain prediction (model confidence near 50%)
   - Success: Prediction: Cracked / Non-Cracked (with confidence)

Implementation notes
--------------------
- Image size: 120x120 pixels (imgSize = 120).
- Input normalization: scaled to [0,1].
- The anomaly check uses mean squared reconstruction error vs the threshold loaded from anomalyThreshold.txt.
- Crack model outputs a single probability; threshold 0.5 is used for the final label. Predictions in [0.4,0.6] are treated as uncertain.
- Models are loaded via tf.keras.models.load_model and cached with st.cache_resource.

Troubleshooting
---------------
- Model loading errors: ensure the model files are compatible with the installed TensorFlow version.
- Large model files may take time to load; Streamlit caches models with st.cache_resource to reduce reload time.
- If the anomaly detector incorrectly rejects images, re-evaluate or recalibrate the threshold stored in anomalyThreshold.txt.

License
-------
Add your preferred license (e.g., MIT) or delete this section.

Acknowledgements
----------------
Mention dataset, model training details, or references as appropriate.
Reg Number: 22/EG/EE/1959
=======
EE19-Project: Crack and Non-Crack Concrete Classification
Overview
This repository contains the GET 324 mini project developed by group EE19. The project focuses on the classification of concrete surfaces into two categories — cracked concrete and non-cracked (intact) concrete — using image-based analysis and machine learning techniques.
Cracks in concrete structures are one of the earliest visible indicators of structural deterioration. Manual inspection is slow, subjective, and often inconsistent across large infrastructure such as bridges, buildings, and pavements. This project explores how a data-driven approach can automate and improve the reliability of crack detection.
Objective
To build a system capable of distinguishing between cracked and non-cracked concrete surfaces from images.
To evaluate the effectiveness of machine learning/classification techniques for structural health monitoring.
To demonstrate a practical mini-project application of concepts learned in GET 324.
Methodology
Data Collection – Images of concrete surfaces were gathered, labeled as either "cracked" or "non-cracked."
Preprocessing – Images were cleaned, resized, and normalized to prepare them for model training.
Feature Extraction / Model Training – A classification model was trained to learn the visual patterns that distinguish cracked surfaces from intact ones.
Evaluation – The model's performance was tested and assessed using standard classification metrics (accuracy, precision, recall).
Result Interpretation – Findings were analyzed to determine the reliability of the model for real-world crack detection.
Tools & Technologies
Python
Machine learning / image classification libraries
Jupyter/Google Colab notebooks (typical for this type of project)
Applications
Automated structural health monitoring
Reducing the cost and time of manual concrete inspection
Early detection of structural damage before it becomes critical
Supporting maintenance planning for civil infrastructure
My Point of View
Crack detection is a small but important example of how engineering and technology intersect to solve real-world problems. As an Electrical/Electronics Engineering student, I see this project as more than a classroom exercise — it reflects a growing need for automated, data-driven inspection systems that can complement (not replace) skilled human judgment. A model that can flag cracked concrete quickly and consistently gives engineers more time to focus on decision-making rather than routine visual inspection. The real value of this project lies in showing that even a simple classification system can meaningfully support structural safety and maintenance planning, especially in resource-limited settings where regular manual inspections are not always feasible.
Group
EE19
Registration Number: 22/EG/EE/2079
=======

**GET 324 Mini Project – Group EE19**

Concrete Bridge Deck Crack Detection using Deep Learning

---

## Overview

This project detects cracks on concrete bridge deck surfaces from images.  
It combines two neural networks:

1. **Anomaly Detector** – verifies that the uploaded image is actually a concrete surface  
2. **Crack Detection Model** – classifies the surface as *Cracked* or *Non-Cracked*

A simple Streamlit web app lets users upload an image and instantly get a prediction with confidence score.

---

## Features

- Upload JPG / JPEG / PNG images
- Automatic rejection of non-concrete images (anomaly detection)
- Binary classification: **Cracked** vs **Non-Cracked**
- Confidence score for every prediction
- Handles uncertain predictions (0.4–0.6 range)
- Lightweight and easy to run locally

---

## Project Structur
22/EG/EE/1999
=======
# EE19-Project — Concrete Bridge Deck Crack Detection

GET 324 mini project for group EE19.

A Streamlit web app that classifies uploaded images of concrete surfaces as **Cracked** or **Non-Cracked**. Before classification, an anomaly-detection autoencoder first checks whether the uploaded image actually looks like a concrete surface, to reduce false predictions on irrelevant images.

## How it works

1. **Anomaly check** — An autoencoder (`anomalyDetector.keras`) reconstructs the uploaded image. If the reconstruction error exceeds a stored threshold (`anomalyThreshold.txt`), the app rejects the image as "not a concrete surface."
2. **Crack classification** — If the image passes the anomaly check, a CNN classifier (`crackDetectionModel.keras`) predicts whether the surface is cracked or non-cracked.
3. **Confidence handling** — Predictions with confidence between 0.4 and 0.6 are flagged as uncertain, prompting the user to try a clearer image.

## Tech stack

- [Streamlit](https://streamlit.io/) — web app interface
- [TensorFlow / Keras](https://www.tensorflow.org/) — model loading and inference
- [Pillow (PIL)](https://python-pillow.org/) — image handling
- [NumPy](https://numpy.org/) — array/image preprocessing

## Project structure

```
EE19-Project/
├── EE19/
│   ├── app.py                     # Streamlit app (main entry point)
│   ├── crackDetectionModel.keras  # CNN model for crack classification
│   ├── anomalyDetector.keras      # Autoencoder for anomaly detection
│   └── anomalyThreshold.txt       # Reconstruction error threshold
└── README.md
```

> Note: update the file/folder names above if they differ from your actual repo layout.

## Getting started

### Prerequisites

- Python 3.9+
- pip

### Installation

```bash
git clone https://github.com/shugabright565/EE19-Project.git
cd EE19-Project/EE19
pip install streamlit numpy pillow tensorflow
```

### Run the app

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
=======
Then open the local URL Streamlit prints (typically `http://localhost:8501`) in your browser.

## Usage

1. Launch the app.
2. Upload an image of a concrete surface (`.jpg`, `.jpeg`, or `.png`).
3. The app will:
   - Reject the image if it doesn't resemble a concrete surface.
   - Otherwise, display a prediction of **Cracked** or **Non-Cracked** with a confidence score.

## Model details

| Parameter | Value |
|---|---|
| Input image size | 120 × 120 |
| Classes | `Non-Cracked`, `Cracked` |
| Pixel normalization | 0–1 (divided by 255.0) |
| Uncertain prediction range | 0.4 – 0.6 confidence |

## Team

GET 324 — Group EE19

## Author
22/EG/EE/2039
=======
# GET 324 Mini Project - Group EE19

## Project Overview
This repository contains the source code and documentation for the GET 324 mini-project, collaboratively developed by Group EE19. The primary objective of this project is to implement core computational and engineering principles to solve the assigned problem sets.

## Code Description
* **Algorithm Implementation:** Contains the necessary logic and structural code required by the GET 324 curriculum.
* **Execution:** Designed to process the required computational tasks accurately and efficiently.
* **Version Control:** Managed via Git to track group contributions and code integration.

---
**Contributor:** 22/eg/ee/2109
=======
# EE19 Project

## Overview

EE19 Project is a software application developed to provide an efficient and user-friendly solution for its intended purpose. The project is built with modern development practices, focusing on performance, scalability, and maintainability.

## Features

- Clean and intuitive user interface
- Responsive design
- Secure and reliable functionality
- Well-structured project architecture
- Easy deployment and maintenance

## Technologies Used

- Frontend: *(Add framework, e.g., React, HTML/CSS, JavaScript)*
- Backend: *(Add framework, e.g., Node.js, Express, Laravel, Django)*
- Database: *(e.g., MongoDB, MySQL, PostgreSQL)*
- Other Tools: *(Git, Docker, etc.)*

## Project Structure

```
EE19-Project/
├── src/
├── public/
├── assets/
├── components/
├── package.json
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/shugabright565/EE19-Project.git
```

2. Navigate to the project directory:

```bash
cd EE19-Project
```

3. Install dependencies:

```bash
npm install
```

4. Start the development server:

```bash
npm run dev
```

or

```bash
npm start
```

## Usage

Open your browser and navigate to:

```
http://localhost:3000
```

or the port specified by your development server.

## Contributing

Contributions are welcome! Feel free to fork the repository, create a feature branch, and submit a pull request.

## License

This project is licensed under the MIT License.

## Author
22/EG/EE/2019 - Robson, Israel Bassey

# Concrete Crack Detection System

> A lightweight vision pipeline that tells you, from a single photo, whether a concrete surface is cracked — and how confident it is about that call.

## Why This Project Exists

Cracks in concrete are one of the earliest visible signs of structural fatigue, and catching them early is far cheaper than repairing what they eventually lead to. Manual inspection is slow, subjective, and doesn't scale — two inspectors can look at the same wall and disagree. This project explores a small, practical question: **can a lightweight model do a first-pass triage of crack images reliably enough to be useful in the field?**

The result is a two-stage pipeline rather than a single classifier — a design choice explained below.

## How It Actually Works

Most crack-detection demos stop at "load a CNN, predict, done." This one adds a check *before* that step:

1. **Anomaly gate.** Before trusting the crack classifier's verdict, the image is passed through an autoencoder-style anomaly detector. It reconstructs the input and measures how far off the reconstruction is (`reconError`). If an image looks nothing like the surfaces the model was trained on — a random object, a blurry photo, the wrong kind of material entirely — the reconstruction error spikes and the app can flag it as out-of-distribution instead of confidently guessing wrong.
2. **Crack classification.** Only after that sanity check does the image go to the dedicated CNN that decides **Cracked** vs **Non-Cracked**, returning a confidence score alongside the label.

This two-stage approach — gatekeeper model, then specialist model — is the core design decision that separates this from a plain single-model classifier, and it's the part worth highlighting if you're comparing it against similar projects.

## Project Structure

```
EE19/
├── app.py                     # Streamlit application (UI + inference pipeline)
├── crackDetectionModel.keras  # CNN trained to classify Cracked / Non-Cracked
├── anomalyDetector.keras      # Autoencoder used as the out-of-distribution gate
└── anomalyThreshold.txt       # Reconstruction-error cutoff for the anomaly gate
```

## Running It

```bash
pip install streamlit tensorflow numpy pillow
streamlit run app.py
```

Upload an image of a concrete surface at the prompt. The app resizes it to 120×120, normalizes it, runs it through the anomaly gate, then the crack classifier, and returns a labeled prediction with a confidence percentage.

## Design Notes & Honest Limitations

- The model works on still images only — no video stream or live camera support yet.
- Confidence scores reflect the classifier's certainty, not a physical measurement of crack severity (width, depth, length aren't estimated).
- The anomaly threshold is a fixed value read from `anomalyThreshold.txt` rather than dynamically calibrated per deployment — worth tuning if you retrain on a different dataset.

## Possible Extensions

Ideas for anyone building on this: heatmap visualization of *where* the crack was detected (Grad-CAM), batch image processing with a results table, or a rough severity score derived from pixel-level crack geometry.

## Author

Epharim  
**Reg No:** 22/EG/EE/1989
=======
EE19-Project/
├── EE19/
│   ├── app.py                      # Streamlit application
│   ├── model.ipynb                 # Training & evaluation notebook
│   ├── crackDetectionModel.keras   # Trained crack classifier
│   ├── anomalyDetector.keras       # Trained autoencoder
│   ├── anomalyThreshold.txt        # Reconstruction error threshold
│   ├── requirements.txt            # Python dependencies
│   └── dataset_small/
│       ├── Positive/               # Cracked concrete images
│       └── Negative/               # Non-cracked concrete images
└── README.md
22/EG/EE/2049
