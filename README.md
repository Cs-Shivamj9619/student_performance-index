# Student Performance Index Predictor

An interactive Streamlit web application that predicts a student's performance index (out of 100) from 7 academic and lifestyle features using a pre-trained machine learning model (`student_index.pkl`).

## Repository Structure
- `spi.py` — Streamlit web app that collects inputs, encodes binary selections, loads the trained model with `joblib`, and displays the predicted performance index.
- `student_index.pkl` — Serialized pre-trained machine learning model (1 KB).
- `requirements.txt` — Python dependencies.

## Input Features
The app accepts 7 inputs:
- **Gender** — `Male` / `Female`
- **Hours Studied** — Slider (`1–10`)
- **Previous Score** — Slider (`40–100`)
- **Extracurricular Activities** — `Yes` / `No`
- **Tuition** — `Yes` / `No`
- **Sleep Hours** — Slider (`4–10`)
- **Sample Question Papers Practiced** — Slider (`0–10`)

## How to Run

1. Clone the repository:

        git clone https://github.com/Cs-Shivamj9619/student_performance-index.git
        cd student_performance-index

2. Install dependencies:

        pip install -r requirements.txt

3. Launch the Streamlit app:

        streamlit run spi.py

## Tech Stack
Python • Streamlit • scikit-learn • XGBoost • pandas • NumPy • joblib
