<img width="1743" height="489" alt="Screenshot 2026-03-01 193137" src="https://github.com/user-attachments/assets/bee963f5-11cc-40b3-971d-e3d8f46b62c9" />

🤖 AI-Powered Applicant Tracking & Interview Automation
A fully automated, zero-touch recruitment pipeline built with n8n. This system ingests incoming resumes, uses AI to evaluate candidates against specific technical requirements, logs the data into a CRM, and autonomously handles interview scheduling or rejection emails based on the AI's grading.

🎯 The Business Problem
HR departments and technical leads spend countless hours manually opening PDF resumes, scanning for specific skills, updating tracking spreadsheets, and writing repetitive email responses. This manual bottleneck slows down the hiring process and delays getting top talent into the interview pipeline.

💡 The Solution
This automated workflow acts as a 24/7 AI Recruiter. It instantly:

Reads incoming applications and extracts PDF data.

Evaluates the candidate's exact technical fit using a high-speed LLM.

Logs the pipeline metrics into a centralized database.

Communicates with the candidate instantly, either routing them a personalized interview calendar link or sending a polite rejection.

🏗️ Architecture & Node Workflow
The system is orchestrated entirely in n8n, moving data through four distinct phases:

Phase 1: Ingestion & Analysis
Trigger: New Resume Received: Listens via the Gmail API for specific incoming emails and downloads attached PDF resumes.

Parse PDF Content: Converts the raw binary PDF file into structured plain text.

AI Screener: Grade Candidate: Uses the Information Extractor node powered by the Groq API (llama-3.3-70b-versatile). It acts as a strict technical recruiter, scoring the resume (0-100) based on targeted requirements (e.g., MERN stack, n8n, AI APIs) and generating a 1-sentence justification.

Phase 2: CRM Database Integration
Log Applicant to CRM: Uses Google Sheets OAuth2 to append a new row containing the candidate's email, the extracted text, the AI's numerical score, and the AI's reasoning.

Phase 3: Conditional Routing
Passed Screening? (Score >= 75): An IF node mathematically evaluates the AI's JSON output to branch the workflow.

Phase 4: Autonomous Outcomes
🟢 True Branch (Interview Invite):

AI: Draft Custom Invite: A secondary LLM dynamically writes a warm, personalized interview invitation, explicitly mentioning the candidate's strengths found in Phase 1.

Generate Interview Slot: Connects to the Google Calendar API to automatically generate an interview event.

Email Interview Link: Sends the custom AI email and calendar details back to the candidate.

🔴 False Branch (Rejection):

Email Polite Rejection: Automatically sends a standardized, professional rejection template via Gmail.

🛠️ Tech Stack
Workflow Engine: n8n

AI Inference: Groq API (llama-3.3-70b-versatile)

Integrations: Google Workspace APIs (Gmail, Sheets, Calendar)

Data Handling: Binary PDF Extraction, JSON Structured Output Parsing

🚀 Setup & Installation
Install n8n.

Import the workflow.json file from this repository into your workspace.

Set up your credentials:

Google Cloud Console: Enable Gmail, Google Sheets, and Google Calendar APIs, and generate an OAuth2 Client ID.

Groq: Generate a free inference API key at console.groq.com.

Update the Google Sheets node to point to your specific Applicant Tracking spreadsheet.

Activate the workflow!

🧠 Technical Highlights
Structured Output Parsing: To ensure the conditional IF node didn't fail, I configured the AI Information Extractor to strictly return a valid JSON object with typed properties (Number for score, String for reason), preventing the LLM from outputting conversational text that breaks mathematical logic.
