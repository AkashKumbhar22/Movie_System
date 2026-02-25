# Movie_System
Predicts movie according to mood
# 🎬 Emotion-Based Movie Recommendation System

An AI-powered movie recommendation web app that detects user emotions from text input and suggests movies accordingly.

This project combines Natural Language Processing (NLP), Machine Learning, and a web interface to deliver personalized movie recommendations.

---

## 🚀 Features

- 🎭 Detects user emotion from text input
- 🎥 Recommends movies based on detected emotion
- 🌐 Supports multiple languages
- ⭐ Ranks movies using rating + popularity score
- 🖥️ Interactive UI built using Streamlit

---

## 🧠 How It Works

1. User enters their current mood (text input)
2. NLP model analyzes the text and detects emotion
3. Emotion is mapped to movie genres
4. Movies are filtered from dataset
5. Top movies are ranked and displayed

---

## 🏗️ Tech Stack

### 🔹 Programming Language
- Python

### 🔹 Libraries & Frameworks
- pandas → Data processing
- numpy → Numerical computations
- transformers → NLP model
- torch → Deep learning backend
- streamlit → Web application UI

### 🔹 Model Used
- Pretrained emotion classification model:
  - `j-hartmann/emotion-english-distilroberta-base`

---

## 📊 Dataset

- TMDB Movie Dataset (CSV format)
- Contains:
  - Title
  - Overview
  - Genres
  - Ratings
  - Vote count
  - Languages

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone <your-repo-link>
cd movie_recmmendation_model-main


2️⃣ Create Virtual Environment
python -m venv venv
venv\Scripts\activate
3️⃣ Install Dependencies
pip install streamlit pandas numpy transformers torch
4️⃣ Add Dataset

Download dataset manually and place it in project root:

TMDB_movie_dataset_v11.csv
5️⃣ Run the Application
streamlit run app.py
