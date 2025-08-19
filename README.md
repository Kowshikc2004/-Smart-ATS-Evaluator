# ATS Resume Expert

## Overview

ATS Resume Expert is an AI-powered web application that evaluates resumes against job descriptions using **Google Gemini API**. It functions like an advanced **Applicant Tracking System (ATS)**, helping candidates optimize their resumes for specific job roles.

The app provides:

* Professional evaluation of resume vs job description
* Skill gap analysis with matched and missing keywords
* Improvement suggestions for better ATS optimization
* Resume-job match percentage with insights

Built with **Streamlit** for a simple, interactive interface.

---

## Features

* Upload your resume in PDF format.
* Paste the job description for the role you’re applying for.
* Get AI-powered insights:

  * Resume evaluation (strengths & weaknesses)
  * Skill improvement suggestions
  * Keyword match analysis (matched vs missing)
  * Resume-job match percentage

---

## Tech Stack

* **Python**
* **Streamlit** (UI)
* **Google Gemini API** (AI Resume Analysis)
* **pdf2image** & **PIL** (PDF processing)
* **dotenv** (environment variables)

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/ats-resume-expert.git
cd ats-resume-expert
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Set up environment variables

Create a `.env` file in the root directory and add your Google API key:

```
GOOGLE_API_KEY=your_api_key_here
```

### 4. Run the app

```bash
streamlit run app.py
```

---

## Project Structure

```
.
├── app.py              # Main Streamlit application
├── requirements.txt    # Dependencies
├── .env.example        # Example environment variables
└── README.md           # Project documentation
```

---

## Example Use Cases

* Students optimizing resumes for campus placements
* Job seekers tailoring resumes for specific roles
* Professionals improving ATS compatibility

---

## Contributing

Contributions are welcome! Feel free to fork this repository and submit pull requests.

---

## License

This project is licensed under the MIT License.
