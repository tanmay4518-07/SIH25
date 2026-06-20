# Intelibin ♻️

An AI-powered smart waste classification system designed for intelligent waste management and sorting. Developed as part of SIH25.

## 🚀 Overview
Intelibin utilizes Deep Learning to automatically identify and classify waste types. The project is designed with flexibility in mind, offering both standard web-based inference and lightweight, quantized models optimized for edge-device deployment (such as Raspberry Pi or similar AIoT hardware).

## 🛠️ Tech Stack
* **Backend:** Python (Web framework via `app.py`)
* **Machine Learning:** TensorFlow / Keras
* **Edge Optimization:** TensorFlow Lite
* **Frontend:** HTML, CSS

## 📂 Project Structure
* `app.py` / `main.py` — Main application server scripts for handling web requests.
* `predictions.py` — Core inference logic for processing inputs and returning model predictions.
* `model.h5` — Standard trained Deep Learning model.
* `model.tflite` / `quantized_model.tflite` — Compressed models optimized for low-latency edge inference.
* `applite.py` / `lite.py` — Execution scripts specifically tailored for running the TFLite models.
* `templates/` & `static/` — Frontend web interface assets.

