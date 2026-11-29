# 📄 PDF Question Answering System using RAG

## 📌 Project Overview

This project implements a **PDF Question Answering System** using Retrieval-Augmented Generation (RAG). It allows users to upload PDF documents and ask questions based on their content.

The system extracts text from PDFs, converts the extracted content into vector embeddings, retrieves relevant information using FAISS, and generates accurate answers using the Groq LLM API.

## 🎯 Objectives

- Extract text from PDF documents.
- Support scanned PDFs using Optical Character Recognition (OCR).
- Split extracted text into smaller chunks.
- Generate semantic embeddings.
- Store and search vector embeddings using FAISS.
- Retrieve relevant context for user questions.
- Generate context-based answers using an LLM.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Google Colab | Development environment |
| PyMuPDF | PDF text extraction |
| Tesseract OCR | Text extraction from scanned PDFs |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| NumPy | Numerical operations |
| Groq API | LLM response generation |
| OpenAI GPT-OSS-20B | Language model |

## ⚙️ Workflow

1. **PDF Upload:** Upload a PDF document.
2. **Text Extraction:** Extract text using PyMuPDF.
3. **OCR Processing:** Use Tesseract OCR when a page has no extractable text.
4. **Text Chunking:** Divide the extracted text into chunks of 500 characters with 100-character overlap.
5. **Embedding Generation:** Convert text chunks into vector embeddings using `all-MiniLM-L6-v2`.
6. **Vector Storage:** Store embeddings in a FAISS index.
7. **Context Retrieval:** Retrieve the top 3 relevant chunks based on the user's question.
8. **Answer Generation:** Use Groq API with GPT-OSS-20B to generate answers based only on the retrieved PDF context.

## 📦 Installation

Install the required libraries:

```bash
pip install pymupdf sentence-transformers faiss-cpu openai numpy groq pytesseract pillow
```

Tesseract OCR must also be installed in the execution environment.

## 🚀 How to Run

1. Open the notebook in Google Colab.
2. Execute the notebook cells in order.
3. Upload your PDF document.
4. Wait for text extraction and embedding generation.
5. Enter your Groq API key when prompted.
6. Ask questions about the uploaded PDF.
7. Type `exit` to end the session.

## 💡 Example

**Input:**
```text
Ask a question: What is the main topic of this PDF?
```

**Output:**
```text
The system retrieves relevant PDF content
and generates an answer using the LLM.
```

## 🔐 API Configuration

A Groq API key is required to generate answers.

Get your API key from:

https://console.groq.com/keys

The notebook uses `getpass()` to securely request the API key during execution.

**Note:** Never upload API keys or confidential credentials to GitHub.

## 🌟 Key Features

- PDF-based question answering.
- Scanned document support through OCR.
- Semantic search using vector embeddings.
- Efficient similarity search using FAISS.
- Context-based answer generation.
- Interactive question-answering interface.

## 📚 Learning Outcomes

- Understanding Retrieval-Augmented Generation (RAG).
- Working with PDF document processing.
- Understanding text embeddings and vector databases.
- Implementing semantic similarity search.
- Integrating LLM APIs into Python applications.

## 👨‍💻 Project Information

**Project:** PDF Question Answering System using RAG  
**Environment:** Google Colab  
**Language:** Python  
**Model:** GPT-OSS-20B  
**Embedding Model:** all-MiniLM-L6-v2

---

*This project demonstrates the practical implementation of a basic RAG pipeline for intelligent document question answering.*
