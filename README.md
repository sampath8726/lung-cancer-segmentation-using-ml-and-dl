# Lung Cancer Segmentation – Flask Web App

A real-world web application for lung image segmentation using a pre-trained U-Net model. Includes a landing page, prediction page, and important precautions after each prediction.

## Setup

1. **Python**: Use Python 3.10+ (recommended for TensorFlow).

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Model file**: Place your trained model in the project root as `unet_model.h5`.  
   If you trained the model in the Jupyter notebook, copy the saved `unet_model.h5` from the notebook’s working directory into this project folder.

4. **Run the app**:
   ```bash
   python app.py
   ```
   Then open **http://127.0.0.1:5000** in your browser.

## Pages

- **Landing (`/`)**: Intro, short description, and link to the prediction page. Background image is loaded from the web; you can replace it with a local asset in `static/css/style.css` if needed.
- **Predict (`/predict`)**: Upload an image (PNG, JPG, JPEG, BMP, TIFF). The app resizes it to 256×256, runs the U-Net, and shows the original and predicted mask. A **precautions** block is shown before and after prediction (educational use, consult a doctor, etc.).

## Project structure

```
lung cancer/
├── app.py                 # Flask app and prediction logic
├── requirements.txt
├── unet_model.h5          # Your trained model (you add this)
├── templates/
│   ├── base.html
│   ├── index.html         # Landing page
│   └── predict.html       # Upload + result + precautions
└── static/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── main.js
    └── uploads/           # Created automatically
```

## Disclaimer

This tool is for **educational and research purposes only**. It does not provide medical diagnosis. Users must consult qualified healthcare professionals for any health-related decisions.
