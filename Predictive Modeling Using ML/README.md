# Predictive Modeling Using Machine Learning

This project classifies malaria blood-cell images as **Parasitized** or **Uninfected** using supervised learning.

## Contents

- `Predictive_Modeling_Using_ML.ipynb` — end-to-end notebook with data setup, transfer learning, training curves, validation-based threshold selection, and held-out test evaluation.
- `best_malaria_efficientnet.keras` — best saved EfficientNetB0 checkpoint from the run recorded in the notebook.

## Dataset

The notebook uses the public NIH malaria cell-image dataset (27,558 images). To keep this repository lightweight, the downloaded `cell_images/` directory and `cell_images.zip` archive are not committed. Run the notebook's dataset setup cell to download and extract them locally.

## Run

Open the notebook in JupyterLab and run its cells from top to bottom. It uses TensorFlow/Keras, scikit-learn, Matplotlib, and Seaborn. The completed run in this notebook trained on a balanced CPU-friendly sample; adjust the sample limits and epochs in the notebook for your hardware.

The model is for educational use only and is not a medical diagnostic tool.
