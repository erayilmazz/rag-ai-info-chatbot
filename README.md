# rag-ai-info-chatbot
Project Objective
The primary goal of this project is to develop a RAG (Retrieval-Augmented Generation) based chatbot. This chatbot is designed to answer questions based on a specific knowledge base and is presented through a user-friendly web interface.

Live Demo & Usage
The chatbot is publicly accessible and can be tested via the Hugging Face Spaces link below.

Live Demo URL: https://huggingface.co/spaces/erayilmaz/rag-ai-info-chatbot

How to Use: Simply navigate to the URL and enter your questions about Artificial Intelligence into the chat interface. The bot will use its RAG capabilities to provide answers based on its knowledge base.

Data Set
The knowledge base for this chatbot is a custom-built document focusing on Artificial Intelligence. The dataset was created by compiling information about various AI concepts, methodologies, and related topics.

Solution Architecture
This project is built using a Retrieval-Augmented Generation (RAG) architecture.

RAG Pipeline Framework: LangChain (Used for document splitting, embeddings, and vector store integration)
Generation Model (LLM): Google Gemini API (specifically the gemini-2.0-flash model)
Embedding Model: sentence-transformers/all-mpnet-base-v2 (via langchain-huggingface)
Vector Database: ChromaDB (via langchain-chroma)
Web Interface: Gradio (via app.py)

