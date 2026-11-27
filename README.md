# Crop Recommendation System

A machine learning project that recommends crops from soil and weather readings using a Random Forest classifier, with a Streamlit web app.

## Inputs
Nitrogen (N), phosphorus (P), potassium (K), temperature, humidity, pH and rainfall.

## Dataset
[Crop Recommendation Dataset (Kaggle)](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset): 2,200 rows, 22 crops.
Download `Crop_recommendation.csv` and place it in the project folder.

## Files
- `crop_recommendation.ipynb`: data exploration, training and evaluation
- `app.py`: Streamlit web app
- `requirements.txt`: Python libraries needed

## How to run
1. Install the libraries: `pip install -r requirements.txt`
2. Open `crop_recommendation.ipynb` and run all cells. This creates `crop_model.pkl`.
3. Start the app: `streamlit run app.py`

## Limitations
The model covers only the 22 crops in the dataset. It is a learning project and has not been tested on real farm data.
