**# Help Desk Ticket Classifier

I work in IT support and wanted to see if I could use machine learning to automatically categorize help desk tickets based on their descriptions.

This is a personal project that combines my IT experience with what I learned while studying computer science and AI engineering.

## How it works

The application takes a ticket description and predicts which category it belongs to using TF-IDF and logistic regression. It also displays a confidence score for the prediction.

The model currently supports eight ticket categories:

- Access
- Network
- Hardware
- Software
- Email
- Printer
- New Hire
- End of Employment

## Tools and libraries

- Python
- pandas
- scikit-learn
- FastAPI
- Jinja2
- HTML/CSS
- joblib

## Running locally

Clone the repository and install the dependencies.

```bash
git clone https://github.com/jadajack95/ticket-classification-system-pink.git
cd ticket-classification-system-pink
python -m pip install -r requirements.txt
```

Train the models and start the application.

```bash
python train_model.py
python -m uvicorn main:app --reload
```

Open http://127.0.0.1:8000 in your browser.

## Preview

![Application preview](images/apppreview.png)

## Current progress

The category classifier is working, but I want to improve the dataset and test the model against a wider variety of ticket descriptions.

I have also trained a separate priority classification model that is not yet integrated into the web application.

## Future improvements

- Improve the training dataset
- Add priority predictions
- Flag low-confidence predictions
- Store ticket submissions in a database
- Deploy the application online

## About me

I currently work in IT support and have a B.S. in Computer Science and an M.S. in AI Engineering. I'm interested in identity management, automation, cybersecurity, and practical applications of AI.

[LinkedIn](https://www.linkedin.com/in/jada-carter-284a101b4/)
**
