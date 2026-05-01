# Fourth Wing RAG Assistant

A Retrieval-Augmented Generation (RAG) project built with LangChain, OpenAI, PostgreSQL, and pgvector.

This project creates a question-answering assistant for the novel `Fourth-Wing.pdf`. The assistant retrieves relevant context from the PDF and uses an OpenAI chat model to generate grounded answers.

---

## Project Goal

The goal of this project is to build a book-based RAG assistant that can answer questions related to `Fourth-Wing.pdf`.

The system is designed to:

- Load a PDF novel
- Split the PDF into meaningful text chunks
- Convert chunks into embeddings
- Store embeddings in PostgreSQL using pgvector
- Retrieve relevant chunks based on user questions
- Use contextual compression to reduce irrelevant text
- Generate answers using an OpenAI chat model

---

## Project Structure

```text
first traditional RAG
├── data
│   └── text_files
│       └── Fourth-Wing.pdf
├── notebook
│   ├── 1-langchain-document-components.svg
│   └── document.ipynb
├── .env
├── .gitignore
├── .python-version
├── LICENSE
├── pyproject.toml
├── README.md
├── requirement.txt
└── uv.lock