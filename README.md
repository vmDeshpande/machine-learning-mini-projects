# Machine Learning Assignments 📘🤖

This repository contains a structured set of **Machine Learning assignments and mini-projects**, each organized as an independent module with its own code, dependencies, and documentation.
The goal of this repo is to practice and demonstrate core ML concepts through clean, modular implementations.

---

## 📂 Repository Structure

Each project lives in its own folder and can be run independently:

```
Assignments Machine Learning/
│
├── movie-recommendation/
│   ├── main.py
│   ├── README.md
│   └── requirements.txt
│
├── house-price-prediction/
│   ├── main.py
│   ├── README.md
│   └── requirements.txt
│
├── iris-classification/
│   ├── main.py
│   ├── predict.py
│   ├── evaluate_model.py
│   ├── README.md
│   └── requirements.txt
```

---

## 🚀 Projects Overview

### 🎬 Movie Recommendation System

* Collaborative filtering–based recommender system
* Uses **KNN with cosine similarity**
* Dataset: MovieLens

**Concepts covered:** Recommender systems, similarity metrics, model evaluation

---

### 🏠 House Price Prediction

* Predicts housing prices using:

  * Linear Regression
  * Neural Network
* Dataset: California Housing Dataset
* Includes feature scaling and performance comparison

**Concepts covered:** Regression, feature scaling, MSE, model comparison

---

### 🌸 Iris Flower Classification

* Multi-class classification using a Neural Network
* Separate scripts for:

  * Training (`main.py`)
  * Prediction (`predict.py`)
  * Evaluation (`evaluate_model.py`)

**Concepts covered:** Classification, neural networks, softmax, one-hot encoding

---

## 🛠 Tech Stack

* Python
* NumPy
* Pandas
* Scikit-learn
* TensorFlow / Keras
* Scikit-surprise

---

## ▶️ How to Run a Project

Navigate to the project folder:

```bash
cd house-price-prediction
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the main script:

```bash
python main.py
```

---

## 🎯 Purpose

This repository is intended for:

* Practicing machine learning fundamentals
* Understanding different ML problem types (regression, classification, recommendation)
* Building a clean and organized ML project structure

---

## 📄 License

This repository is open-source and intended for educational and learning purposes.
