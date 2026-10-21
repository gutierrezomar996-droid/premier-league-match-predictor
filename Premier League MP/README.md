
# Premier League Match Predictor
A machine learning project that predicts Premier League match outcomes using historical data.

# Overview
This project uses a Random Forest classifier to predict match results (Win/Draw/Loss) based on engineered team performance features.

# Features
- Data preprocessing with pandas
- Feature engineering (team performance metrics)
- Time-based train/test split
- Model training using scikit-learn

## Results
- Accuracy: ~60%
- Strong performance on home wins
- Lower performance on draws (common challenge, hard to predcit because its less frequent)

## Tech Stack
- Python
- pandas
- scikit-learn

## Future Improvements
- Add rolling averages (team form)
- Improve draw prediction
- Deploy as a web app
