# DocMind AI 📄🤖

**An AI-Powered Document Management and Question-Answering Assistant using Retrieval-Augmented Generation (RAG).**

DocMind AI is a full-stack application that allows users to upload documents, manage their files, and ask questions about their document content using AI. It uses semantic search and Retrieval-Augmented Generation (RAG) to generate context-aware answers based on uploaded documents.

## 🌐 Live Demo

- **Live Application:** [DocMind AI](https://docmind-ai-docmind-frontend.vercel.app/)
- **Backend API:** [DocMind Backend](https://docmind-backend-kby6.onrender.com)
- **GitHub Repository:** [DocMind AI](https://github.com/Adityapuri18/Docmind-AI)

## 🚀 Features

- User registration and authentication.
- Secure JWT-based authentication.
- Document uploading and management.
- Support for PDF, TXT, and DOCX documents.
- Automatic document text extraction and chunking.
- AI-powered document question answering.
- Retrieval-Augmented Generation (RAG).
- Semantic search using vector embeddings.
- Vector storage using PostgreSQL and pgvector.
- Context-aware AI-generated responses.
- Streaming AI responses.
- User-specific document management.

## 🛠️ Tech Stack

### Backend
- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- REST APIs
- JWT Authentication

### Frontend
- React
- Vite
- JavaScript
- HTML
- CSS

### Database & AI
- PostgreSQL
- pgvector
- Google Gemini API
- Docker

### Tools & Deployment
- Git & GitHub
- Maven
- IntelliJ IDEA
- Render (Backend Deployment)
- Vercel (Frontend Deployment)

## 🏗️ System Architecture

```text
                  USER
                   |
                   v
           React + Vite Frontend
                 (Vercel)
                   |
                   | REST APIs + JWT
                   |
                   v
           Spring Boot Backend
                 (Render)
                   |
          +--------+--------+
          |                 |
          v                 v
     PostgreSQL         Gemini API
      + pgvector       (AI Models)
          |                 |
          +--------+--------+
                   |
                   v
             RAG Pipeline
                   |
                   v
          Context-Aware Answers
                   |
                   v
              Frontend
```

## 🧠 How RAG Works

DocMind AI uses Retrieval-Augmented Generation (RAG) to answer questions based on uploaded documents.

1. **Document Upload:** Users upload supported documents through the application.
2. **Text Extraction:** The backend extracts text from uploaded documents.
3. **Text Chunking:** Extracted content is divided into smaller chunks.
4. **Embedding Generation:** Gemini generates vector embeddings for the document chunks.
5. **Vector Storage:** Embeddings and associated content are stored in PostgreSQL using pgvector.
6. **Semantic Search:** When a user asks a question, relevant document chunks are retrieved using vector similarity.
7. **AI Response Generation:** Retrieved context is passed to Gemini to generate a relevant answer.
8. **Response Streaming:** The generated answer is streamed back to the frontend.

## 📸 Screenshots

### Login Page
![Login Page](screenshots/Login.png)

### Dashboard
![Dashboard](screenshots/Home-DocMind.png)

### Document Upload
![Document Upload](screenshots/Upload.png)

### AI-Generated Response
![AI Response](screenshots/Retrive-Info.png)

### Document AI Chat
![AI Chat](screenshots/Doc-Chat.png)

## ⚙️ Getting Started

Follow these steps to run DocMind AI locally.

### Prerequisites

- Java 17 or later
- Node.js and npm
- Maven
- Docker Desktop
- Google Gemini API Key

### 1. Clone the Repository

```bash
git clone https://github.com/Adityapuri18/Docmind-AI.git
cd Docmind-AI
```

### 2. Start PostgreSQL with pgvector

Start the PostgreSQL and pgvector Docker container and configure the database connection.

### 3. Configure Environment Variables

Configure the required application properties, database credentials, JWT secret, and Gemini API key.

**Important:** Never commit API keys, passwords, JWT secrets, or other sensitive credentials to GitHub.

### 4. Run the Backend

Open the backend project in IntelliJ IDEA and run the Spring Boot application.

Alternatively, use Maven:

```bash
mvn spring-boot:run
```

### 5. Run the Frontend

Navigate to the frontend directory:

```bash
cd frontend/docmind-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will be available at the local development URL displayed by Vite.

## 🔮 Future Improvements

- Improve document processing performance.
- Add support for more document formats.
- Enhance chat history management.
- Improve the user interface and experience.
- Add more advanced document search capabilities.

## 👨‍💻 Author

**Aditya Puri**

- GitHub: [Adityapuri18](https://github.com/Adityapuri18)
- Project: [DocMind AI](https://github.com/Adityapuri18/Docmind-AI)

---

⭐ If you find this project interesting, consider giving it a star!