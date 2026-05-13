# 🚀 Smart Resume Analyzer (BERT Powered)

An AI-powered Resume Analyzer that compares a candidate's resume with a job description and provides:

- ✅ Extracted skills from the resume and job description
- 🎯 Resume-to-job matching score
- 📊 Visual analytics and charts
- 💼 Predicted job role with confidence score
- 📝 Personalized improvement suggestions

This project uses **Natural Language Processing (NLP)** and **Sentence-BERT (SBERT)** to perform semantic similarity and skill extraction.

---

## 📌 Project Overview

Recruiters often receive hundreds of resumes for a single job opening. Manually reviewing each resume is time-consuming and inefficient.

The **Smart Resume Analyzer** automates this process by:

1. Extracting text from PDF resumes
2. Cleaning and normalizing the text
3. Detecting technical skills using a custom skill database
4. Matching resume skills with job description requirements
5. Computing semantic similarity using BERT embeddings
6. Predicting the most suitable job role
7. Generating charts and suggestions

---

## ✨ Features

### 📄 Resume Parsing
- Upload resumes in PDF format
- Extract text using `pdfplumber`

### 🧠 Semantic Skill Extraction
- Detects technical skills even when abbreviations are used
- Example:
  - `ML` → `Machine Learning`
  - `NLP` → `Natural Language Processing`
  - `JS` → `JavaScript`

### 🤖 BERT-Based Similarity
- Uses `all-MiniLM-L6-v2` from `sentence-transformers`
- Calculates contextual similarity between resume and job description

### 💼 Role Prediction
Predicts roles such as:
- Data Scientist
- Data Analyst
- Machine Learning Engineer
- AI Engineer
- Frontend Developer
- Backend Developer
- Full Stack Developer
- Software Engineer
- Cloud Engineer

### 📊 Visualization Dashboard
Automatically generates:
- Pie Chart: Matched vs Missing Skills
- Bar Chart: Similarity, Skill Score, Final Score
- Bar Chart: Resume Skills vs JD Skills Count

### 📝 Suggestions
Provides missing skills that should be added to improve job fit.

### 🌐 Interactive Web Interface
Built with **Gradio** for easy use in a browser.

---

## 🛠️ Technologies Used

| Category | Technologies |
|--------|--------|
| Programming Language | Python |
| NLP | Sentence-BERT (SBERT) |
| Machine Learning | Scikit-learn |
| PDF Processing | pdfplumber |
| Visualization | Matplotlib |
| Web Interface | Gradio |
| Data Storage | JSON, TXT |

---

## 📂 Project Structure

```text
Smart-Resume-Analyzer/
│── NLP_Project.ipynb          # Main Jupyter Notebook
│── skills.txt                # Master list of technical skills
│── mapping.json              # Abbreviation to full-skill mapping
│── parent.json               # Parent-child skill relationships
│── role_mapping.json         # Skills required for different job roles
│── pie_chart.png             # Generated skill match chart
│── score_chart.png           # Generated score comparison chart
│── skill_chart.png           # Generated skill count chart
│── README.md                 # Project documentation
```

---

## 📘 Dataset / Knowledge Base Files

### `skills.txt`
Contains categorized technical skills including:
- Programming Languages
- Web Development
- Databases
- Data Science & AI
- Cloud Platforms
- DevOps Tools
- Security
- Testing

### `mapping.json`
Maps abbreviations and aliases to standard terms.

Example:
```json
{
  "ml": "machine learning",
  "nlp": "natural language processing",
  "js": "javascript"
}
```

### `parent.json`
Defines broader categories and their child skills.

Example:
```json
{
  "machine learning": ["sklearn", "scikit learn", "regression"]
}
```

### `role_mapping.json`
Maps job roles to required skills.

Example:
```json
{
  "data scientist": ["python", "machine learning", "statistics", "pandas"]
}
```

---

## ⚙️ Installation

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/yourusername/smart-resume-analyzer.git
cd smart-resume-analyzer
```

### 2️⃣ Create Virtual Environment (Optional)

```bash
python -m venv venv
```

Activate:

- Windows:
```bash
venv\Scripts\activate
```

- Linux/macOS:
```bash
source venv/bin/activate
```

### 3️⃣ Install Dependencies

```bash
pip install pdfplumber gradio matplotlib sentence-transformers scikit-learn
```

---

## ▶️ How to Run

### Jupyter Notebook
Open `NLP_Project.ipynb` and run all cells.

### Python Script (Optional)
If converted to a script:
```bash
python app.py
```

After execution, Gradio launches a local web server such as:
```text
http://127.0.0.1:7860
```

---

## 🖥️ How to Use

1. Launch the application.
2. Upload your resume in PDF format.
3. Paste the job description.
4. Click **Analyze Resume**.
5. View:
   - Extracted Resume Skills
   - Job Description Skills
   - Matching Skills
   - Missing Skills
   - Similarity Score
   - Skill Match Score
   - Final Score
   - Predicted Role
   - Confidence Percentage
   - Suggestions
   - Charts

---

## 🧠 Methodology

### 1. Text Extraction
Resume text is extracted from PDF pages using `pdfplumber`.

### 2. Text Cleaning
- Convert to lowercase
- Remove special characters
- Normalize terms (`node.js → nodejs`)

### 3. Skill Expansion
Abbreviations are expanded using `mapping.json`.

### 4. Semantic Skill Extraction
Each skill is embedded using SBERT and compared with resume text using cosine similarity.

Threshold used:
```python
if score > 0.5:
    found.add(skill)
```

### 5. Similarity Calculation
Computes semantic similarity between the full resume and job description.

### 6. Skill Match Score
```text
(Number of Common Skills / Number of JD Skills) × 100
```

### 7. Final Score
```text
Final Score = (0.7 × Skill Match Score) + (0.3 × Semantic Similarity)
```

### 8. Role Prediction
Scores the extracted skills against role-specific requirements and selects the highest scoring role.

---

## 📊 Output Metrics

| Metric | Description |
|------|------|
| Similarity Score | Semantic similarity between resume and job description |
| Skill Match Score | Percentage of required skills found |
| Final Score | Weighted combination of skill and semantic scores |
| Role Prediction | Best matching job role |
| Confidence | Confidence level of the predicted role |

---

## 📈 Generated Visualizations

### 🥧 Skill Match Distribution
Shows matched vs missing skills.

### 📊 Score Comparison
Compares:
- Similarity Score
- Skill Match Score
- Final Score

### 📉 Skill Count Comparison
Displays the number of skills in the resume and job description.

---

## 📝 Example Output

```text
Predicted Role: Data Scientist
Confidence: 86.5%
Final Score: 82.4%
Feedback: 🟢 Strong Match

Missing Skills:
• Tableau
• Power BI
• Statistics
```

---

## 🎯 Applications

- Resume screening for recruiters
- ATS (Applicant Tracking System) simulation
- Career guidance for students
- Skill gap analysis
- Job recommendation systems

---

## 🔮 Future Enhancements

- DOCX resume support
- Multiple resume comparison
- Job recommendation based on extracted skills
- PDF report generation
- Database integration
- Cloud deployment on urlAWShttps://aws.amazon.com, urlMicrosoft Azurehttps://azure.microsoft.com, or urlGoogle Cloudhttps://cloud.google.com
- Authentication system

---

## 👩‍💻 Author

**Rajashree Patel**  
B.Tech CSE (AI & ML) Student  
entity["organization","Odisha University of Technology and Research","Bhubaneswar, Odisha, India"]

---

## 📜 License

This project is developed for academic and educational purposes.

---

## 🙏 Acknowledgements

- urlSentence Transformershttps://www.sbert.net
- urlHugging Facehttps://huggingface.co
- urlGradiohttps://www.gradio.app
- urlScikit-learnhttps://scikit-learn.org
- urlMatplotlibhttps://matplotlib.org
- urlpdfplumberhttps://github.com/jsvine/pdfplumber

---

## ⭐ Support

If you found this project useful, consider giving it a star on GitHub.
