<h1 align="center">Help Desk Ticket Classifier </h1>

<p align="center">
  <i>A little machine learning meets everyday IT.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-F4C2D7?style=flat-square&logo=python&logoColor=803D5C"/>
  <img src="https://img.shields.io/badge/FastAPI-F4C2D7?style=flat-square&logo=fastapi&logoColor=803D5C"/>
  <img src="https://img.shields.io/badge/scikit--learn-F4C2D7?style=flat-square&logo=scikitlearn&logoColor=803D5C"/>
  <img src="https://img.shields.io/badge/Machine_Learning-F4C2D7?style=flat-square"/>
</p>

---

## About the project

I work in IT support and wanted to see if I could use machine learning to automate part of the ticket triage process.

This project combines my experience in IT with what I've learned while studying computer science and AI engineering.

The idea is simple: enter a ticket description and let the model predict which category it belongs to.

<p align="center">
  <img src="images/apppreview.png" width="700" alt="Ticket classifier application preview"/>
</p>

## Under the hood

The application uses TF-IDF to convert ticket descriptions into numerical features and logistic regression to predict the ticket category.

FastAPI connects the trained model to a web interface, where users can submit a ticket and receive a prediction with a confidence score.

### Ticket categories

| | |
|---|---|
| Access | Network |
| Hardware | Software |
| Email | Printer |
| New Hire | End of Employment |

### Tools and libraries

- **Python** — application logic
- **pandas** — data processing
- **scikit-learn** — machine learning
- **FastAPI** — backend
- **Jinja2 and HTML/CSS** — frontend
- **joblib** — model storage

## Running locally

Clone the repository and install the dependencies:

```bash
git clone https://github.com/jadajack95/ticket-classification-system-pink.git
cd ticket-classification-system-pink
python -m pip install -r requirements.txt
```

Train the models:

```bash
python train_model.py
```

Start the application:

```bash
python -m uvicorn main:app --reload
```

Open http://127.0.0.1:8000 in your browser.

## What I'm working on

The current dataset contains 480 labeled ticket examples. I'm continuing to improve the dataset and evaluate how the model performs with unfamiliar ticket descriptions.

I've also trained a separate priority classification model that hasn't been integrated into the web application yet.

- [x] Train ticket category model
- [x] Build web interface
- [x] Display confidence scores
- [ ] Clean and expand dataset
- [ ] Integrate priority predictions
- [ ] Add low-confidence alerts
- [ ] Add SQL database integration
- [ ] Implement logging and testing
- [ ] Deploy online

---

## About me

I'm an IT support professional with a B.S. in Computer Science and an M.S. in AI Engineering.

I'm interested in automation, identity and access management, cybersecurity, and finding practical ways to use AI in IT.

[Connect with me on LinkedIn](https://www.linkedin.com/in/jada-carter-284a101b4/)
