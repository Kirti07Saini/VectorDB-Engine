 # 🚀 VectorDB Engine — AI Semantic Search & RAG System

A C++ based Vector Database Engine that performs semantic search using vector embeddings, similarity algorithms, and a local AI-powered RAG pipeline.

This project demonstrates the working of modern AI search systems by combining vector indexing, nearest neighbor search, and Large Language Models.

---

## ✨ Features

- 🔎 Semantic Search using vector embeddings
- ⚡ Fast similarity search algorithms:
  - HNSW
  - KD-Tree
  - Brute Force Search

- 🤖 Local LLM integration using Ollama
- 🧠 Retrieval Augmented Generation (RAG)
- 📊 Vector space visualization
- 🌐 Interactive web interface
- ⚙️ C++ backend with REST API

---

## 🏗️ How It Works

```
User Query
     |
     ↓
Text Embedding
     |
     ↓
Vector Database
     |
     ↓
Similarity Search
(HNSW / KD-Tree)
     |
     ↓
Relevant Context Retrieval
     |
     ↓
AI Generated Response
```

---

## 🛠️ Tech Stack

**Backend**
- C++
- C++17
- HTTP Server

**AI / ML**
- Vector Embeddings
- Semantic Search
- RAG Pipeline
- Ollama LLM

**Frontend**
- HTML
- CSS
- JavaScript

---

## 📂 Project Structure

```
VectorDB-Engine
│
├── main.cpp
├── httplib.h
├── index.html
└── README.md
```

---

## ⚙️ Installation & Setup

### Clone Repository

```bash
git clone <your-repo-link>
cd VectorDB-Engine
```

---

## Install Ollama

Download Ollama from:

https://ollama.com/

Install required models:

```bash
ollama pull nomic-embed-text
ollama pull llama3.2:1b
```

---

## Run Ollama Server

```bash
ollama serve
```

---

## Compile Project

Windows:

```bash
g++ -std=c++17 -O2 main.cpp -o db -lws2_32
```

---

## Start Vector Database

```bash
./db
```

Open browser:

```
http://localhost:8080
```

---

## 📸 Application Features

The dashboard provides:

- Vector search interface
- Algorithm comparison
- Semantic visualization
- AI powered answers
- Real-time search results

---

## 🚀 Future Enhancements

- PDF document upload
- Persistent vector storage
- Cloud deployment
- Authentication system
- Advanced embedding models

---

## 👩‍💻 Author

Kirti Saini  
B.Tech CSE (AI & ML)

---

## ⭐ Key Learning Areas

- Vector Databases
- Similarity Search
- Approximate Nearest Neighbor Algorithms
- Embeddings
- Retrieval Augmented Generation (RAG)
- Local LLM Integration
