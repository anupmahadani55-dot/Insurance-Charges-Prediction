# Insurance Charges Prediction

## About the Project

I made this project to predict medical insurance charges using machine learning. In this project, I used Linear Regression to understand how different factors like age, BMI, smoking habits, number of children and region affect insurance charges.

I used Google Colab to work on this project. First, I checked the dataset, cleaned the data, created some graphs and then trained the model.

## Dataset

The dataset contains the following columns:

- Age
- Sex
- BMI
- Children
- Smoker
- Region
- Charges

There were originally 1338 rows in the dataset. I found one duplicate row and removed it. After cleaning, the dataset had 1337 rows and no missing values.

## Tools and Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## What I Did in This Project

1. Loaded the dataset.
2. Checked missing values and duplicate rows.
3. Cleaned the dataset.
4. Performed Exploratory Data Analysis (EDA).
5. Created distribution graphs and a correlation heatmap.
6. Converted categorical data into numerical data.
7. Split the data into training and testing sets.
8. Trained the Linear Regression model.
9. Checked the model performance.
10. Predicted insurance charges for a new person.

## Model Performance

| Metric | Result |
|---|---|
| Algorithm | Linear Regression |
| R2 Score | 80.69% |
| Adjusted R2 Score | 80.10% |
| MAE | 4177.05 |
| RMSE | 5956.34 |
| Training Data | 80% |
| Testing Data | 20% |

## Sample Prediction

I also tested the model with a new person's details.

- Age: 30
- Sex: Male
- BMI: 25.5
- Children: 1
- Smoker: No
- Region: Southwest

**Predicted Insurance Charges: 5013.57**

## Files in This Repository

- `insurance_model.ipynb` - Complete project notebook
- `insurance.csv` - Dataset used in the project
- `README.md` - Project information

## What I Learned

While working on this project, I learned how to clean a dataset, perform EDA, create graphs and train a machine learning model. I also learned how to check model performance and make predictions using new data.

Overall, this project helped me understand how machine learning works with real-world data.

## How to Run

1. Open Google Colab.
2. Upload the notebook file.
3. Upload the insurance dataset.
4. Run the cells one by one.

## Author

**Anup Mahadani**
