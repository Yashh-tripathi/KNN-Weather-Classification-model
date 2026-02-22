# 🌦️ KNN Weather Classification App

A Machine Learning web app built using **Streamlit** that predicts whether the weather will be:

☀️ Sunny
🌧️ Rainy

based on:

* Temperature
* Humidity

The model uses the **K-Nearest Neighbors (KNN)** algorithm for classification.

---

## 🚀 Features

✅ Predict weather in real-time
✅ Interactive sliders for input
✅ Adjustable K value
✅ Visual plot of classification
✅ Training data visualization
✅ Simple and intuitive UI

---

## 🛠️ Tech Stack

* Python
* Streamlit
* NumPy
* Matplotlib
* Scikit-learn

---

## 🧠 Machine Learning Model

This app uses:

* **K-Nearest Neighbors (KNN)** algorithm
* Inputs:

  * Temperature (°C)
  * Humidity (%)

The prediction is made based on similarity to nearby training points.

---

## 📂 Project Structure

KNN-Weather-App/
│── app.py        # Streamlit app
│── README.md     # Documentation

---

## ▶️ Run Locally

### 1️⃣ Install Dependencies

```bash
pip install streamlit scikit-learn matplotlib numpy
```

---

### 2️⃣ Run the App

```bash
streamlit run app.py
```

---

### 3️⃣ Open in Browser

Streamlit will generate a local URL like:

[http://localhost:8501](http://localhost:8501)

---

## 🎮 How It Works

1. Adjust:

   * Temperature
   * Humidity
   * K value

2. Model predicts:

   ☀️ Sunny OR 🌧️ Rainy

3. Visualization shows:

   * Training points
   * New prediction point

---

## 📊 Visualization

* Orange → Sunny
* Blue → Rainy
* Star → Predicted Weather

---

## 🎯 Learning Outcomes

This project demonstrates:

* KNN Classification
* Interactive ML apps using Streamlit
* Data visualization with Matplotlib
* Real-time predictions
* Basic supervised learning

---

## 📸 Future Improvements

* Use real weather dataset
* Add probability score
* Multi-class prediction (Cloudy, Stormy, etc.)
* Deploy on Streamlit Cloud
* Add date-based forecasting

---

## 👨‍💻 Author

Yash Tripathi
