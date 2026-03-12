
# 🏠 House Price Prediction using Linear Regression

## 📌 Project Overview
This project implements a **Machine Learning model** to predict house prices using **Linear Regression**.
The model analyzes housing data such as **area and number of bedrooms** to estimate the price of a house.

This project demonstrates a basic machine learning workflow including:
- Data loading
- Model training
- Prediction
- Model evaluation
- Data visualization

---

## 🎯 Objectives
- Understand the implementation of **Linear Regression**
- Train a model to **predict house prices**
- Evaluate model performance using **Mean Squared Error (MSE)** and **R² Score**
- Visualize the relationship between **house area and price**

---

## 🧠 Machine Learning Algorithm
**Linear Regression**

Linear Regression is a supervised machine learning algorithm used to model the relationship between independent variables and a continuous dependent variable.

---

## 📊 Features Used
The dataset contains the following features:

- **Area** – Size of the house (in square feet)
- **Bedrooms** – Number of bedrooms

**Target Variable**
- **Price** – Price of the house

---

## 📂 Project Structure

House-Price-Prediction/
│
├── house_data.csv        # Dataset
├── train_model.py        # Model training script
├── requirements.txt      # Required Python libraries
└── README.md             # Project documentation

---

## ⚙️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## 🚀 Project Workflow

1. Import required libraries
2. Load the dataset using Pandas
3. Select features and target variable
4. Split dataset into training and testing sets
5. Train the Linear Regression model
6. Make predictions
7. Evaluate model performance
8. Visualize results

---

## 📈 Model Evaluation
The model performance is evaluated using:

- **Mean Squared Error (MSE)**
- **R² Score**

These metrics help measure prediction accuracy.

---

## 🔮 Example Prediction
Example prediction made by the model:

- **Area:** 1400 sq ft
- **Bedrooms:** 3

The trained model predicts the estimated **house price** based on these inputs.

---

## ▶️ How to Run the Project

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/house-price-prediction.git
```

### 2. Navigate to the Project Folder
```bash
cd house-price-prediction
```

### 3. Install Required Libraries
```bash
pip install -r requirements.txt
```

### 4. Run the Model
```bash
python train_model.py
```

---

## 💡 Future Improvements
- Add more features like **location, bathrooms, age of house**
- Use **Multiple Linear Regression**
- Try advanced models such as **Random Forest or XGBoost**
- Deploy the model using **Flask or Streamlit**

---

## 👨‍💻 Author
**Abhay Kumar**  
B.Tech Student | Machine Learning Enthusiast

---

⭐ If you like this project, consider giving it a **star on GitHub**!
