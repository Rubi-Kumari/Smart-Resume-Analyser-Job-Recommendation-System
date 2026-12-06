# Smart Resume Analyser & Job Recommendation System

An explainable decision-support web application built with Python and Pandas to parse unstructured PDF resumes, evaluate candidate readiness using a 14-criteria Weighted Additive Scoring (WAS) model, classify profiles across 5 technical domains, and provide recruiters with interactive filtering analytics.

## Overview

Traditional automated screening tools often reject applicants without explanation while requiring recruiters to manually review large batches of unstructured PDFs. This system automates structured resume extraction—reducing manual screening time by approximately 60%—while delivering transparent, criteria-level scoring feedback to applicants and data-driven filtering dashboards to hiring teams.

## Core Pipeline

1. **Structured PDF Extraction:** Parses raw uploaded PDF documents in Python to extract technical skills, academic credentials, certifications, and project experience into structured fields.
2. **14-Criteria Weighted Additive Scoring (WAS):** Evaluates resume quality across 14 weighted indicators (core sections, skill relevance, external links, and structure) to compute an interpretable composite score out of 100.
3. **5-Domain Role Classification & Skill-Gap Analysis:** Maps candidate profiles into Data Science, Web Development, Android Development, iOS Development, or UI/UX Design, identifies missing criteria, and recommends targeted learning resources.
4. **Recruiter & Admin Analytics Dashboard:** Provides interactive visualizations, domain distributions, and filtering controls to streamline candidate shortlisting.

## Technology Stack

* **Language:** Python
* **Data Processing & Scoring:** Pandas, Weighted Additive Scoring (WAS)
* **Interface & Visualization:** Streamlit / Web UI, Interactive Charts

## Local Setup

```bash
git clone https://github.com
cd Resume-Analyzer
pip install -r requirements.txt
streamlit run app.py
```

## Author

**Rubi Kumari**  
B.Tech in Computer Science & Engineering (2022–2026), Silicon Institute of Technology  

* **Portfolio:** https://github.io
* **GitHub:** https://github.com
* **Email:** kumari2002rubi3012@gmail.com
