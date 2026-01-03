# 🤖 Automated Resume Screening Solution

A web application using AI technology capable of analyzing, ranking, and categorizing resumes based on a prescribed job description.

This facilitates shortlisting of suitable candidates by recruiters.

---

## 📌 Project Overview

Screening resumes manually is very time-consuming and prone to errors.  
This project adopts the use of **Machine Learning and Natural Language Processing (NLP)** to:

- Resume analysis  
- Align skills with job requirements  
- Compute a fit statistic  
- Rank candidates automatically  

A user-friendly web interface is provided in the application to upload multiple resumes and see the ranked results.

---

## ✨ Features

- Uploading **multiple resumes** (PDF or TXT)  
- Enter the **job description**  
- Resume **categorization with Machine Learning capabilities**  
- Skill extraction from resumes  
- Experience and project detection  
- **Calculation of fit score**  
- **Ranking according to relevance**  
- Clean and **responsive web UI**

---

## 🛠️ Technologies Used

### Frontend
- HTML5  
- CSS3  
- JavaScript  

### Backend
- Python  
- Flask  

### Machine Learning & NLP
- TF-IDF Vectorizer  
- Scikit-learn  
- Trained classification model  
- Regular Expressions (Regex)  

### Libraries
- PyPDF2 (PDF text extraction)  
- NumPy  
- Pandas  
- Pickle  

---
## 📂 Project Structure

The project was developed and executed locally on a laptop using **Visual Studio Code**.  
A separate folder was created to organize all project-related files in a structured manner.

### Step 1: Create Project Folder
A separate folder was created to store the complete project:

### Step 2: Backend File
- `app.py`  
  This is the main backend file.
  - Built using **Flask**
  - Handles resume uploads
  - Extracts text from resumes
  - Applies machine learning model
  - Calculates fit score
  - Ranks resumes and returns results

### Step 3: Machine Learning Files
- `resume.ipynb`  
  Used for:
  - Data preprocessing
  - Feature extraction
  - Training the resume classification model

- `resume_classifier_model.pkl`  
  Stores the trained machine learning model.

- `tfidf_vectorizer.pkl`  
  Stores the TF-IDF vectorizer used to convert resume text into numerical features.

### Step 4: Frontend Files
- `index.html`  
  Provides the user interface:
  - Job description input
  - Resume upload section
  - Display of ranked results

- `index-checkpoint.html`  
  Backup version of the frontend file.

### Step 5: Project Documentation
- `README.md`  
  Contains the complete project explanation, features, technologies used, and execution steps.

### Final Folder Structure

Final Folder Structure (Flowchart)

        +----------------------------------+
        | AutomatedResumeScreeningProject |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | app.py                           |
        | Flask Backend Application        |
        | - Resume upload                  |
        | - ML model execution             |
        | - Fit score & ranking            |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | resume.ipynb                     |
        | Model training                  |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | resume_classifier_model.pkl      |
        | Trained ML model                |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | tfidf_vectorizer.pkl             |
        | Text feature extraction          |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | index.html                       |
        | Frontend UI                     |
        | - Job description input          |
        | - Resume upload                  |
        | - Ranked results                 |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | index-checkpoint.html            |
        | Frontend backup                 |
        +----------------------------------+
                       |
                       v
        +----------------------------------+
        | README.md                        |
        | Project documentation            |
        +----------------------------------+

