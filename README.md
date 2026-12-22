# Seville Rent Estimator

A student Data Science and Machine Learning project developed during my **Erasmus+ exchange semester at Loyola University Andalusia in Seville, Spain**.

The project explores rental listing data and builds a basic model to estimate monthly rent for flats in Seville.

## Project workflow

- Inspect the dataset and understand its columns
- Clean duplicated listings, inconsistent categories and invalid values
- Explore rental patterns using charts and summary statistics
- Create features such as building age and listing month
- Split the data into training and testing sets
- Build a simple baseline for comparison
- Train a Linear Regression model using a preprocessing pipeline
- Evaluate results with MAE, RMSE and R²
- Use a prediction function to estimate rent for a new flat
- Compare a few what-if scenarios and discuss model limitations

## Tools and libraries

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## Academic context

**Erasmus+ Exchange Semester — Loyola University Andalusia, Seville, Spain**

This project was completed as part of my academic work while studying abroad at Loyola University Andalusia. It gave me practical experience applying Python and introductory machine learning techniques to a real-world topic relevant to the city where I was studying.

## How to run

1. Download or clone this repository.
2. Make sure the assignment dataset `seville_rentals.csv` is in the same folder as `seville_rent_estimator.ipynb`.
3. Install the packages:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook in Jupyter Notebook, JupyterLab, or VS Code.
5. Run the cells from top to bottom.

## Dataset note

The notebook uses `seville_rentals.csv`, which was provided for the original assignment. It is not included here because I have not confirmed that I have permission to redistribute it. Without the CSV, the notebook will display a clear message explaining what is missing.

## Project status and limitations

Academic/student project. The notebook documents a learning workflow; model performance should be judged from the actual output after running it with the dataset. The estimates are not guaranteed market prices.

## Author

Selma Yseini  
Computer Science student at South East European University (SEEU)  
Erasmus+ exchange student at Loyola University Andalusia, Seville, Spain
