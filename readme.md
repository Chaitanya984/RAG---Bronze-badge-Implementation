# Retrieval-Augmented Generation (RAG) - Bronze Badge Implementation

This repository contains a Jupyter Notebook implementation of a *Retrieval-Augmented Generation (RAG)* pipeline.  
It demonstrates how to build a simple RAG system from scratch, starting with PDF ingestion and extending to information retrieval and question answering.

## 📌 Overview

RAG combines:
1.⁠ ⁠*Retrieval* – Extracting relevant information from external documents (e.g., PDFs).  
2.⁠ ⁠*Generation* – Using a Large Language Model (LLM) to generate contextual, accurate responses.  

This notebook showcases a *Bronze Badge level* implementation, focusing on the fundamentals:
•⁠  ⁠Reading and extracting text from PDFs.
•⁠  ⁠Splitting and cleaning text into chunks.
•⁠  ⁠Generating embeddings for document chunks.
•⁠  ⁠Storing and retrieving embeddings using a vector database.
•⁠  ⁠Querying documents and generating answers with an LLM.

## ⚙️ Requirements

The notebook installs dependencies where needed, but ensure you have the following:

•⁠  ⁠Python 3.8+
•⁠  ⁠Jupyter Notebook / Google Colab
•⁠  ⁠Libraries:
  - ⁠ PyPDF2 ⁠
  - ⁠ langchain ⁠
  - ⁠ faiss ⁠ or ⁠ chroma ⁠ (depending on implementation)
  - ⁠ transformers ⁠ or ⁠ openai ⁠ (for embeddings & LLM)
  - ⁠ tiktoken ⁠

You can install dependencies with:
```bash
pip install PyPDF2 langchain faiss-cpu transformers tiktoken