# PDF Q&A Chatbot (RAG Pipeline)

A Retrieval-Augmented Generation (RAG) application that enables users to upload PDF documents and ask context-aware natural language questions with grounded answers.

## Features
- Automated PDF text extraction and semantic document chunking
- Vector embedding indexing and similarity retrieval for accurate context lookup
- Interactive question-answering interface powered by LLMs

## Tech Stack
- **Language:** Python
- **Frameworks / Tools:** LlamaIndex, LangChain, Ollama, Gemini API
- **Techniques:** Retrieval-Augmented Generation (RAG), Vector Embeddings

## How to Run
1. Install required dependencies:
   ```bash
   pip install llama-index langchain streamlit pypdf
