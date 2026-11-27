# Chat myPDF — RAG Q&A Chatbot (LangChain, Ollama & FAISS)

A Retrieval-Augmented Generation (RAG) pipeline that allows users to chat with PDF documents and retrieve context-grounded answers using local LLMs and vector similarity search.

## Features
- PDF document loading and text extraction using **PyMuPDF**
- Semantic text chunking and dense vector embeddings via **Hugging Face**
- Fast local vector indexing and similarity search with **FAISS**
- Local LLM response generation powered by **Ollama** and **LangChain**

## Tech Stack
- **Language:** Python
- **Orchestration:** LangChain (`langchain-community`, `langchain-huggingface`, `langchain-ollama`)
- **Vector Store:** FAISS (`faiss-cpu`)
- **PDF Loader:** PyMuPDF (`pymupdf`)
- **LLM Runtime:** Ollama

## How to Run
1. Install dependencies:
   ```bash
   pip install -U langchain-community faiss-cpu langchain-huggingface pymupdf langchain-ollama
