# AI Knowledge Assistant

An AI-powered Knowledge Assistant built using Spring Boot, Spring AI, PostgreSQL (pgvector), Ollama, Apache Tika, and JWT Authentication.

## Overview

AI Knowledge Assistant is a Retrieval-Augmented Generation (RAG) application that allows users to upload documents and ask questions based only on the uploaded content.

The application extracts text from documents, converts them into semantic embeddings, stores them in PostgreSQL using pgvector, retrieves the most relevant document chunks for a user's query, and generates AI-powered answers using a Large Language Model (LLM).

---

## Features

- User Registration & Login
- JWT Authentication
- Secure REST APIs
- PDF & Text File Upload
- Apache Tika Document Parsing
- Intelligent Text Chunking
- Vector Embedding Generation
- PostgreSQL + pgvector Storage
- Semantic Similarity Search
- Retrieval-Augmented Generation (RAG)
- AI-powered Question Answering
- Multi-document Knowledge Search

---

## Tech Stack

### Backend
- Java 21
- Spring Boot 3
- Spring Security
- Spring Data JPA
- Spring AI
- Maven

### Database
- PostgreSQL
- pgvector

### AI & Machine Learning
- Ollama
- llama3.2
- nomic-embed-text

### Document Processing
- Apache Tika

### Authentication
- JWT

---

## Architecture

```text
                    User
                      │
                      ▼
             Upload PDF / TXT
                      │
                      ▼
               Apache Tika Parser
                      │
                      ▼
                 Text Chunking
                      │
                      ▼
         nomic-embed-text (Ollama)
                      │
                      ▼
         PostgreSQL + pgvector
                      │
                      ▼
            Semantic Similarity Search
                      │
                      ▼
            Retrieved Context Chunks
                      │
                      ▼
              Prompt Construction
                      │
                      ▼
           llama3.2 (Ollama LLM)
                      │
                      ▼
                 AI Generated Answer
```

---

## Project Workflow

1. User uploads a PDF or text document.
2. Apache Tika extracts the document content.
3. The text is divided into semantic chunks.
4. Embeddings are generated using **nomic-embed-text**.
5. Embeddings are stored in PostgreSQL with **pgvector**.
6. User asks a question.
7. The question embedding is generated.
8. The most relevant document chunks are retrieved using vector similarity search.
9. Retrieved context is combined with the user's question.
10. The prompt is sent to **llama3.2**.
11. The AI generates an answer grounded in the uploaded documents.

---

## Current Status

✅ Authentication

✅ File Upload

✅ Document Parsing

✅ Text Chunking

✅ Embedding Generation

✅ Vector Storage

✅ Semantic Search

✅ Retrieval Pipeline

✅ AI Answer Generation (RAG)

---

## Future Enhancements

- Conversation Memory
- Chat History
- Source Citations
- Hybrid Search (Keyword + Vector)
- Document Collections
- Streaming Responses
- Multiple LLM Providers (Gemini, OpenAI, Groq)
- Cloud Deployment

---

## Author

**Dhiren Patyal**