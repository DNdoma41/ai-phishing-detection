AI Phishing Detector












Overview

AI Phishing Detector is a cybersecurity-focused machine learning project that explores phishing email classification across both AI-generated and human-generated email sources.

This project combines natural language processing (NLP), feature engineering, and supervised machine learning techniques to analyze suspicious email patterns and support phishing detection research.

Project Objective

The goal of this project is to classify emails into four categories:

Legitimate AI-generated emails
Phishing AI-generated emails
Legitimate human-generated emails
Phishing human-generated emails

This reflects modern phishing threats, where attackers increasingly use AI-assisted writing to create convincing malicious emails.

Current State

This repository currently contains a notebook-based prototype for phishing email classification.

It includes:

dataset loading and merging
text cleaning and preprocessing
four-class label engineering
exploratory data analysis
machine learning setup for classification experiments

Future versions will include finalized model benchmarking and deployment-ready components.

Repository Structure
ai-phishing-detector/
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── ai_phishing_detector.ipynb
├── ai_phishing_dataset.csv
└── llm-assisted-human-enron-style.csv
Workflow Architecture
Technologies Used
Python
Jupyter Notebook
pandas
NumPy
scikit-learn
XGBoost
imbalanced-learn
NLTK
TextBlob
BeautifulSoup
matplotlib
seaborn
Installation

Clone the repository:

git clone https://github.com/DNdoma41/ai-phishing-detection/blob/master/ai_phishing_detector.ipynb
cd ai-phishing-detector

Install dependencies:

pip install -r requirements.txt

Launch notebook:

jupyter notebook ai_phishing_detector.ipynb
Why This Project Matters

Phishing remains one of the most common cyberattack methods. As attackers increasingly use AI-generated language, detecting phishing emails requires more advanced analytical approaches.

This project demonstrates practical cybersecurity skills in:

phishing threat analysis
NLP preprocessing
machine learning classification
security-focused data analytics
Limitations
This is currently a research prototype, not a production deployment system.
Model benchmarking is still under development.
Performance depends on dataset quality and class balance.
Future Improvements

Planned next steps:

compare classifier performance metrics
save trained models
add ROC-AUC and confusion matrix dashboards
build a Streamlit web demo
package as deployable phishing detection API
Portfolio Value

This project demonstrates:

cybersecurity analytical thinking
phishing detection domain knowledge
machine learning application in cyber defense
practical NLP data processing skills
Author

David Ndoma
Cybersecurity | Data Analytics | Applied Machine Learning

License

MIT License
