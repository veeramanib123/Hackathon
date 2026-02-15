# BharatDoc AI – Requirements Document

## 1. Project Title
BharatDoc AI – Multilingual Government & Legal Document Explainer

---

## 2. Problem Statement

In India, a large percentage of citizens struggle to understand government schemes, loan agreements, insurance documents, and legal notices due to:

- Complex legal terminology
- English/Hindi language dominance
- Low literacy levels in rural regions
- Lack of access to legal guidance

This leads to:
- Financial exploitation
- Misinterpretation of policies
- Loss of government benefits
- Increased dependency on intermediaries

There is a need for an AI-powered system that simplifies and translates documents into regional languages in an understandable format.

---

## 3. Project Objective

To build an AI-powered multilingual document explainer that:

- Extracts text from uploaded documents (PDF/Image)
- Detects the document language
- Translates content into regional Indian languages
- Simplifies complex legal language
- Generates audio explanations
- Provides an AI-powered question-answer system

---

## 4. Scope of the Project

### In Scope
- OCR-based text extraction
- Regional language translation
- AI-based summarization
- Legal jargon simplification
- Voice-based explanation
- Chat-based Q&A on uploaded document
- Secure cloud-based storage

### Out of Scope (Hackathon Limitation)
- Legal liability validation
- Integration with official government portals
- Court-grade legal verification

---

## 5. Stakeholders

- Rural Citizens
- Farmers
- Senior Citizens
- Students
- Small Business Owners
- Government Support Centers

---

## 6. Functional Requirements

### 6.1 Document Upload
- User shall be able to upload:
  - PDF files
  - Image files (JPG, PNG)
- Maximum file size: 10MB

### 6.2 Text Extraction
- System shall extract text using OCR
- System shall handle scanned documents

### 6.3 Language Detection
- System shall detect original document language

### 6.4 Translation
- User shall select preferred regional language
- System shall translate entire document

### 6.5 Simplification
- System shall:
  - Summarize document
  - Highlight key clauses
  - Simplify complex legal terms

### 6.6 Voice Output
- System shall generate audio explanation
- User shall be able to play/pause audio

### 6.7 AI Chatbot
- User shall ask questions related to document
- System shall answer based only on uploaded content

### 6.8 Data Storage
- Uploaded documents stored securely
- User session stored in database

---

## 7. Non-Functional Requirements

### 7.1 Performance
- Response time < 10 seconds for standard documents

### 7.2 Security
- Encrypted document storage
- Secure API endpoints
- IAM role-based access

### 7.3 Scalability
- Serverless architecture
- Auto-scaling backend

### 7.4 Usability
- Simple UI for low-literacy users
- Regional language interface
- Voice-first support

### 7.5 Availability
- 99% uptime during active usage

---

## 8. Technical Requirements

- Cloud Platform: AWS
- Backend: Serverless (Lambda)
- AI Services: AWS Managed AI
- Database: NoSQL
- Frontend: Web Application

---

## 9. Assumptions

- Users have internet access
- AWS services available during hackathon
- Documents are not malicious

---

## 10. Future Enhancements

- Fraud clause detection
- Offline mode for rural areas
- Mobile app version
- Integration with DigiLocker
- Voice-only interaction mode
