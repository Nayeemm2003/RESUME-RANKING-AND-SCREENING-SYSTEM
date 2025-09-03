# Resume Screening & Ranking System

An **AI-powered resume screening and ranking system** built with **Python, Streamlit, SpaCy, and Scikit-learn**.  
It analyzes resumes, extracts key information, and ranks candidates based on job description requirements, helping recruiters shortlist candidates faster and more accurately.

## **Features**
- Parse resumes in PDF/DOCX format.
- Extract candidate details (skills, experience, education, etc.) using **SpaCy NLP**.
- Rank candidates based on a given job description.
- Web interface built with **Streamlit** for easy interaction.
- Export ranked results as **CSV** for recruiters.

---

## **Tech Stack**
- **Language:** Python 3.10+
- **Frameworks & Libraries:**  
  - [Streamlit](https://streamlit.io/) – Web UI  
  - [SpaCy](https://spacy.io/) – NLP for resume parsing  
  - [scikit-learn](https://scikit-learn.org/) – Ranking & scoring  
  - [pandas](https://pandas.pydata.org/) – Data handling  
  - [PyPDF2/docx2txt] – Resume file parsing
- **Database (Optional):** SQLite/MySQL for storing processed resumes
- **Deployment:** Streamlit Cloud / Docker

---

## **Project Structure**
resume-ranking-system/
├── app.py # Main Streamlit app
├── utils/
│ ├── parser.py # Resume parsing logic
│ ├── ranker.py # Candidate ranking logic
│ └── job_parser.py # Job description parsing
├── data/
│ ├── sample_resumes/ # Sample resume files
│ └── job_descriptions/ # Sample job descriptions
├── requirements.txt # Dependencies
└── README.md # Documentation
