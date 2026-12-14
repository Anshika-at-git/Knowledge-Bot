# Knowledge Bot

A Knowledge Bot built using Retrieval-Augmented Generation (RAG), LangChain, FAISS, HuggingFace Embeddings, and Groq LLM.

## Project Overview

This project allows users to ask technology-related questions and receive context-aware responses based on information retrieved from the official documentations.

## Technologies Used

- Python
- Streamlit
- LangChain
- FAISS
- HuggingFace Embeddings
- Groq API
- Retrieval-Augmented Generation (RAG)

## Project Workflow

1. Load information from a PDF document.
2. Extract and split the document into smaller text chunks.
3. Generate vector embeddings using HuggingFace.
4. Store embeddings in a FAISS vector database.
5. Retrieve relevant information based on user queries.
6. Pass the retrieved context to the Groq LLM.
7. Generate responses through a Streamlit chatbot interface.

## Installation

Clone the repository:

git clone YOUR_REPOSITORY_URL

Navigate to the project:

cd Knowledge-Bot

Create a virtual environment:

python -m venv .venv

Activate it:

.venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Configure your API keys in a `.env` file.

## Run the Application

streamlit run knowledgebot.py
