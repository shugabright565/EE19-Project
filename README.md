# EE19-Project
GET 324 mini project for group EE19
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
