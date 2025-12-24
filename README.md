**📄 AI Resume Analyzer & CSV Generator**
**LLM-Powered Resume Understanding System**

AI Resume Analyzer is an intelligent application designed to automatically analyze bulk resumes and convert unstructured resume content into structured, machine-readable CSV data.

The system leverages LangChain, LLMs, and schema-enforced output parsing to ensure consistent, reliable resume extraction suitable for HR analytics and recruitment workflows.

🎯 Problem Statement

Recruiters and HR teams often face challenges such as:

Handling large volumes of resumes received as ZIP files

Dealing with inconsistent resume formats (PDF, DOCX, layouts)

Manual extraction of skills, experience, and links

Lack of structured data for filtering and analysis

Traditional manual processes are time-consuming, error-prone, and not scalable.

💡 Solution Overview

This project provides an end-to-end AI-driven pipeline that:

Accepts a ZIP file containing multiple resumes

Automatically reads and parses each resume

Extracts structured candidate information using LLMs

Enforces a fixed schema for consistent output

Aggregates all results into a downloadable CSV file

The entire workflow is exposed through a Streamlit web interface.

⚙️ System Workflow

User uploads a ZIP file containing resumes

Resumes are extracted and read (PDF / DOCX)

Unstructured text is sent to an LLM via LangChain

Output is validated using a schema-based parser

All resume data is aggregated

A CSV file is generated and made available for download

✨ Key Features

📦 Bulk Resume Processing
Handles multiple resumes from ZIP archives

🧠 LLM-Based Information Extraction
Extracts skills, experience, summaries, and links

📐 Schema-Enforced Output
Ensures consistent and structured resume data

📊 CSV Generation
Enables easy filtering, sorting, and analysis

🖥️ Streamlit Interface
Simple and intuitive UI for HR users

🏗️ Architecture
``` bash
User
 ↓
Streamlit UI
 ↓
ZIP Upload
 ↓
Resume Text Extraction
 ↓
LangChain Prompt Pipeline
 ↓
LLM Processing
 ↓
Structured Output Parser
 ↓
CSV Aggregation
 ↓
Download CSV
```
**🛠️ Technology Stack**

``` bash
Frontend: Streamlit

LLM Orchestration: LangChain

Language Models: LLM (configurable)

Schema Enforcement: TypedDict / Structured Output Parsers

Backend Language: Python

Output Format: CSV
```
🚀 Getting Started
Clone the Repository

``` bash
git clone https://github.com/<your-username>/ai-resume-analyzer.git
cd ai-resume-analyzer
```
Install Dependencies

``` bash
pip install -r resume/files/req.txt
```
Configure Environment Variables

Create a .env file inside resume/files/:

``` bash
API_KEY=your_llm_api_key
```

Run the Application

``` bash
streamlit run resume/files/main.py
```
**📊 Output Format (CSV)**

Each row in the CSV represents one resume with structured fields such as:

Candidate name

Skills

Experience summary

Education

Contact details

Links (GitHub, LinkedIn, etc.)

This format enables easy integration with HR analytics tools.
**
🎓 Learning Outcomes**

Building LLM pipelines for document understanding

Enforcing structured outputs from AI models

Automating real-world HR workflows

Working with ZIP, PDF, and DOCX inputs

Developing production-ready Streamlit apps

**🏁 Conclusion**

AI Resume Analyzer demonstrates how LLMs can be applied to automate repetitive HR tasks while maintaining consistency and scalability. The project bridges the gap between unstructured resume data and structured analytics-ready outputs.
