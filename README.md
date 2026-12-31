# AI Info Chatbot

A small RAG chatbot that answers questions about AI and machine learning from a document I put together.

The document is split into chunks and stored in ChromaDB. For each question, the closest chunks are retrieved and passed to Gemini as context for the answer.

`chatbot.ipynb` has the whole pipeline step by step, from chunking to a Gradio chat window.

## Run it

Open the notebook in Google Colab, add your Gemini key to Colab secrets as `GEMINI_API_KEY`, and run the cells in order.

Built with LangChain, sentence-transformers, ChromaDB, Gemini and Gradio.
