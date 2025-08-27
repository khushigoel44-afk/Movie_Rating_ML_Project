*************************************
 Movie Rating Prediction Model
*************************************

This project builds a machine learning model to predict movie ratings
based on user, movie, and review sentiment features.

Files included:
- notebook.ipynb : Full Google Colab notebook with preprocessing, model training, and evaluation
- model.pkl      : Trained model (Linear Regression)
- README.txt     : Instructions about the model

Requirements:
- Python 
- pandas
- scikit-learn
- nltk
- joblib

Usage:
1. Open notebook.ipynb in Jupyter/Colab.
2. Run all cells to reproduce training and evaluation.
3. To load the trained model directly:
   >>> import joblib
   >>> model = joblib.load('model.pkl')
   >>> model.predict([[movie_encoded, user_encoded, sentiment]])

Notes:
- Features used: movie_encoded, user_encoded, sentiment score from VADER
- Target: Movie rating
- Model used: Linear Regression

Name: [Your Name]
Date: [Date]
