# FinBERT Financial News Sentiment Dashboard

## Setup (one time)
    python -m venv venv
    # Windows:      venv\Scripts\activate
    # Mac / Linux:  source venv/bin/activate
    pip install -r requirements.txt

## Run the dashboard
    streamlit run app.py
Opens at http://localhost:8501. First run downloads FinBERT (~440 MB).

## Run the evaluation script (accuracy, F1, confusion matrix)
    python finbert_sentiment.py
