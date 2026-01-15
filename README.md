# RAG App with Ollama, Semantic Kernel & Qdrant

A sample **Retrieval-Augmented Generation (RAG)** application built with **.NET**, **Microsoft Semantic Kernel**, **Ollama (local LLM)**, and **Qdrant**.

This project demonstrates how to build an end-to-end AI-powered chat application that answers questions using **domain-specific data** retrieved via **semantic search**.



## ✨ Features

- Retrieval-Augmented Generation (RAG) using vector embeddings  
- Microsoft Semantic Kernel for prompt orchestration and plugins  
- Local LLM inference using Ollama (no external APIs required)  
- Qdrant vector database for semantic similarity search  
- Custom Semantic Kernel plugin for movie-related domain logic  
- Console-based interactive chat with reference tracking  



## 🧠 Architecture Overview

User Query
↓
Semantic Kernel
↓
Embedding Generation
↓
Qdrant Vector Search
↓
Relevant Context Retrieval
↓
LLM (Ollama)
↓
Final Answer + References




## 🛠️ Tech Stack

- .NET / C#  
- Microsoft Semantic Kernel  
- Ollama (Local LLM runtime)  
- Qdrant (Vector Database)  
- Console Application  



## 📦 Prerequisites

Ensure the following are installed:

- .NET 7 or later  
- Docker  
- Ollama  
- An Ollama model (e.g. `llama3`, `mistral`)  


## 🚀 Setup & Run

### 1️⃣ Start Qdrant

```bash
docker run -p 6333:6333 qdrant/qdrant
```

### 2️⃣ Start Ollama and Pull a Model

ollama serve
ollama pull llama3

### 3️⃣ Configure Endpoints

Update configuration if required:

Ollama: http://localhost:11434

Qdrant: http://localhost:6333

### 4️⃣ Run the Application

```bash
dotnet run

```

## Contact

Impressed :) reach me out at @pritambarua99@gmail.com
