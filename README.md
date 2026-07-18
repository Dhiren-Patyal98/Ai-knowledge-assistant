# AI Knowledge Assistant

An AI-powered Knowledge Assistant built using Spring Boot, Spring AI, PostgreSQL pgvector, Ollama, and Apache Tika.

## Overview

This application allows users to:

- Register and login using JWT Authentication
- Upload PDF and text documents
- Extract document content using Apache Tika
- Split documents into semantic chunks
- Generate embeddings using Ollama (nomic-embed-text)
- Store embeddings inside PostgreSQL using pgvector
- Perform semantic similarity search over uploaded documents

This project is being developed as a Retrieval-Augmented Generation (RAG) application.

---

## Tech Stack

### Backend
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA
- Spring AI

### Database
- PostgreSQL
- pgvector

### AI
- Ollama
- nomic-embed-text

### Document Processing
- Apache Tika

### Authentication
- JWT

### Build Tool
- Maven

---

## Features

- User Registration
- User Login
- JWT Authentication
- Secure APIs
- Document Upload
- PDF Parsing
- Text Chunking
- Embedding Generation
- Vector Storage
- Semantic Search

---

## Current Architecture

User

↓

Upload Document

↓

Apache Tika

↓

Chunking

↓

Ollama Embedding Model

↓

PostgreSQL + pgvector

↓

Semantic Search

---

## Future Enhancements

- Retrieval Augmented Generation (RAG)
- LLM-based Answer Generation
- Conversation Memory
- Streaming Responses
- Multiple Document Collections
- Admin Dashboard

---

## Project Status

Current Progress:

- Authentication Complete
- Document Upload Complete
- Text Extraction Complete
- Chunking Complete
- Embedding Generation Complete
- Vector Storage Complete
- Semantic Search Complete
- Answer Generation (In Progress)

---

## Author

**Dhiren Patyal**