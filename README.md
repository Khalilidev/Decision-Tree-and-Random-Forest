# Decision Tree vs. Random Forest Regression

## Project Overview
This project implements and compares Decision Tree and Random Forest regression models using the `Car_Price_Prediction.csv` dataset, with performance evaluated by the $R^2$ (Coefficient of Determination) score.

## Objectives
- Implement Decision Tree and Random Forest regression models.
- Evaluate model performance using the $R^2$ metric.
- Visualize and compare true values against predicted values.

## Dataset Summary
The dataset contains the following columns:
- `Make` (Categorical)
- `Model` (Categorical)
- `Year` (Numerical)
- `Engine Size` (Numerical)
- `Mileage` (Numerical)
- `Fuel Type` (Categorical)
- `Transmission` (Categorical)
- `Price` (Target Variable)

The trained models use these features to predict the price of a car.

## Libraries Used
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## Process
1. **Load the Dataset**: Import and inspect the car price data.
2. **Feature Encoding**: Encode categorical variables (e.g., One-Hot Encoding / Label Encoding).
3. **Data Splitting**: Split the dataset into training and testing sets.
4. **Decision Tree Training**: Fit a Decision Tree Regressor to the training data.
5. **Random Forest Training**: Fit a Random Forest Regressor to the training data.
6. **Model Evaluation**: Evaluate both models using the $R^2$ score.
7. **Visualization**: Plot predicted vs. actual prices to analyze model performance.

## Results
After completing the experiments, we observed that the Random Forest Regressor (configured with `n_estimators >= 10`) outperformed the single Decision Tree, yielding a higher $R^2$ score and significantly lower prediction errors.

## Author
**Ali Asghar Khalili**  
*Computer Engineering Student & Student-Teacher*

## Contact
- Telegram: [@khalilidev](https://t.me/khalilidev)