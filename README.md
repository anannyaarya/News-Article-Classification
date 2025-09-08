# News-Article-Classification
## Project Overview
This project classifies news articles as **Fake** or **Real** using Natural Language Processing (NLP).  
It uses text preprocessing with **NLTK**, feature extraction via **TF-IDF**, and classification with **Logistic Regression / Naive Bayes**.  

A simple **Streamlit web app** is provided for live demo.

---

## Project Structure
├── app.py # Streamlit web app
├── FakeRealNews_NLP_Project.ipynb # Jupyter Notebook (training + evaluation)
├── requirements.txt # Python dependencies
├── Project_Report.md # Detailed project report
├── README.md # Documentation


---
## Google Drive Link
https://drive.google.com/drive/folders/1rsq_Nk3iGRjV_JOZQLo39bS_-YP0ihE9?usp=drive_link

##  Trained Model
The trained model and TF-IDF vectorizer are also hosted externally.  

After download, place:
- `model_logreg.pkl`  
- `tfidf.pkl`  

inside the project root folder.

---

## Demo Video
A recorded demo of the project is available in the google drive link  
---

## Installation & Usage
1. Clone this repo:
   git clone https://github.com/anannyaarya/News-Article-Classification.git
   cd News-Article-Classification
2. Install dependencies:
   pip install -r requirements.txt
3. Run the Streamlit web app:
   streamlit run app.py
4. Open http://localhost:8501 in your browser.

## Evaluation

Model performance was measured with:

Accuracy

Precision, Recall, F1 Score

Confusion Matrix

Results are included in the Jupyter notebook and project report.

## Tools & Libraries

1. Python
2. Pandas, Numpy
3. NLTK
4. Scikit-learn
5. Streamlit

## Deliverables

1. Jupyter Notebook (.ipynb)
2. Trained model (.pkl)
3. Streamlit web app (app.py)
4. Project Report (.md)
5. Demo Video Live prediction interface
