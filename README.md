🏠 House Price Prediction using Linear Regression

A simple Machine Learning project that predicts the price of a house based on its size (in square feet) using **Linear Regression** from Scikit-learn.

📌 Project Description

This project trains a Linear Regression model on a small dataset containing house sizes and their corresponding prices. The user enters the house size, and the model predicts the estimated house price.

📂 Dataset

| House Size (sq ft) | Price (₹) |
|--------------------|-----------|
| 1000 | 200000 |
| 1500 | 300000 |
| 2000 | 400000 |
| 2500 | 500000 |
| 3000 | 600000 |

🛠️ Technologies Used

- Python
- NumPy
- Scikit-learn

📦 Required Libraries

Install the required libraries using pip:

```bash
pip install numpy scikit-learn
```

▶️ How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/house-price-prediction.git
```

2. Navigate to the project folder.

```bash
cd house-price-prediction
```

3. Run the Python file.

```bash
python house_price_prediction.py
```
📸 Sample Output

```
Enter house size in square feet: 2200
Predicted House Price: ₹ 440000.0
```

📈 Working

1. Import the required libraries.
2. Create the training dataset.
3. Train the Linear Regression model.
4. Accept house size as input from the user.
5. Predict the house price.
6. Display the predicted price.

## 📚 Machine Learning Algorithm

**Linear Regression**

Linear Regression is a supervised learning algorithm used to predict continuous numerical values. It finds the best-fit straight line between the input feature (house size) and the target value (house price).

## 🚀 Future Improvements

- Use a larger real-world housing dataset.
- Include additional features like:
  - Number of bedrooms
  - Number of bathrooms
  - Location
  - Age of the house
- Add data visualization.
- Build a web application using Flask or Streamlit.

## 👨‍💻 Author

Sanjay Palaniyappan senthil kumar
