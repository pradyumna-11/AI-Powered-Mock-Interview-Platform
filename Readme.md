# 🎤 AI Mock Interview Platform

An AI-powered full-stack mock interview platform that simulates realistic technical interviews using voice interactions, resume analysis, live coding challenges, and AI-generated feedback. The platform helps users prepare for software engineering interviews by generating personalized questions from their resume, conducting interactive voice interviews, evaluating coding solutions, and providing detailed performance reports.

---

# 🚀 Features

## 📄 Resume-Based Interview Generation

* Upload PDF resumes.
* AI extracts and analyzes resume content.
* Generates personalized interview questions based on skills, experience, and projects.

---

## 🎙️ AI Voice Interview

Conduct realistic interviews with an AI interviewer.

Features include:

* AI-generated interview questions
* Text-to-Speech using Murf AI
* Speech-to-Text using AssemblyAI
* Context-aware follow-up questions
* Natural interview flow

---

## 💻 Live Coding Environment

* Built-in Monaco Code Editor
* Coding challenges during interviews
* Multiple programming language support
* AI-based code evaluation
* Real-time answer submission

---

## 📊 AI Performance Feedback

Receive detailed interview analysis including:

* Overall Interview Score
* Technical Knowledge
* Communication Skills
* Problem Solving
* Coding Performance
* Confidence Assessment
* Strengths & Weaknesses
* Improvement Suggestions

---

## 📚 Interview History

Users can:

* View previous interviews
* Track interview scores
* Review AI feedback
* Monitor improvement over time
* Access interview reports anytime

---

## 👨‍💻 Multi-Role Interview Support

Generate interviews for various domains:

* Frontend Developer
* Backend Developer
* Full Stack Developer
* Software Engineer
* Data Analyst
* DevOps Engineer
* Machine Learning Engineer
* Cloud Engineer

---

# 🛠 Tech Stack

## Frontend

* React.js
* JavaScript
* HTML5
* CSS3
* Axios
* React Router
* Monaco Editor

## Backend

* Node.js
* Express.js

## Database

* MongoDB Atlas

## Authentication

* JWT
* BcryptJS

## Artificial Intelligence

* Google Gemini API
* Murf AI (Text-to-Speech)
* AssemblyAI (Speech-to-Text)
* Prompt Engineering

---

# 📂 Project Structure

```text
AI-Mock-Interview/
│
├── client/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   └── assets/
│
├── server/
│   ├── controllers/
│   ├── routes/
│   ├── middleware/
│   ├── models/
│   ├── services/
│   ├── utils/
│   ├── config/
│   └── uploads/
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/pradyumna-11/AI-Powered-Mock-Interview-Platform.git
```

```bash
cd ai-mock-interview
```

---

## Install Frontend

```bash
cd client
npm install
```

---

## Install Backend

```bash
cd server
npm install
```

---

# 🔑 Environment Variables

Create a `.env` file inside the **server** directory.

```env
# Server Configuration
PORT=8000
NODE_ENV=development

# Database
MONGODB_URI=your_mongodb_connection_string

# Authentication
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=7d

# Google Gemini
GEMINI_API_KEY=your_google_gemini_api_key

# Murf AI
MURF_API_KEY=your_murf_api_key

# AssemblyAI
ASSEMBLYAI_API_KEY=your_assemblyai_api_key

# Frontend URL
CLIENT_URL=http://localhost:5173
```

### Environment Variables Description

| Variable             | Description                                       |
| -------------------- | ------------------------------------------------- |
| `PORT`               | Backend server port                               |
| `NODE_ENV`           | Application environment                           |
| `MONGODB_URI`        | MongoDB Atlas connection string                   |
| `JWT_SECRET`         | Secret key for JWT authentication                 |
| `JWT_EXPIRES_IN`     | JWT token expiration (e.g., `7d`)                 |
| `GEMINI_API_KEY`     | Google Gemini API key for AI interview generation |
| `MURF_API_KEY`       | Murf AI API key for text-to-speech                |
| `ASSEMBLYAI_API_KEY` | AssemblyAI API key for speech-to-text             |
| `CLIENT_URL`         | Frontend URL for CORS configuration               |

---

# ▶️ Running the Project

### Start Backend

```bash
npm run dev
```

### Start Frontend

```bash
npm run dev
```

---

# 📌 Core Functionalities

* Resume Upload & PDF Parsing
* AI Question Generation
* Voice-Based Mock Interviews
* Speech-to-Text Transcription
* Text-to-Speech Responses
* Live Coding Challenges
* AI Code Evaluation
* Personalized Interview Feedback
* Interview History & Analytics
* JWT Authentication
* RESTful APIs
* Responsive User Interface

---

# 🤖 AI Workflow

1. User uploads a resume.
2. Google Gemini analyzes the resume.
3. Personalized interview questions are generated.
4. Murf AI converts questions into speech.
5. User answers verbally.
6. AssemblyAI transcribes responses.
7. Gemini evaluates communication, technical answers, and coding performance.
8. AI generates a comprehensive interview report with scores and improvement suggestions.

---

# 📈 Future Enhancements

* Video Interview Support
* AI Avatar Interviewer
* Multi-language Interviews
* Company-Specific Interview Sets
* Behavioral Interview Mode
* System Design Interviews
* DSA Whiteboard Mode
* Leaderboards
* Recruiter Dashboard
* Interview Sharing

---

# 📚 Learning Outcomes

* Full Stack MERN Development
* REST API Development
* JWT Authentication
* MongoDB Atlas Integration
* PDF Parsing
* Google Gemini API Integration
* AI Prompt Engineering
* Speech-to-Text Processing
* Text-to-Speech Integration
* AI-Based Interview Evaluation
* Monaco Editor Integration
* Responsive React Development

---

# 👨‍💻 Author

**Pradyumna Sikhakolli**

If you found this project helpful, consider giving it a ⭐ on GitHub.
