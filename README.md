#  Retrieval-Augmented Generation (RAG) using LangChain, ChromaDB & Groq

A Retrieval-Augmented Generation (RAG) application built with **LangChain**, **Sentence Transformers**, **ChromaDB**, and **Groq LLM**. The system enables users to ask natural language questions about PDF documents by combining semantic search with a Large Language Model (LLM) to generate accurate, context-aware responses.



##  Project Overview

Large Language Models possess strong reasoning capabilities but lack access to private or domain-specific knowledge.

This project addresses that limitation by implementing a Retrieval-Augmented Generation (RAG) pipeline that:

- Loads PDF documents
- Splits them into semantic chunks
- Generates vector embeddings
- Stores embeddings in ChromaDB
- Retrieves the most relevant context using similarity search
- Uses the retrieved context to generate accurate answers with Groq's LLM



##  Features

-  Load multiple PDF documents automatically
-  Intelligent text chunking
-  Semantic similarity search
-  Sentence Transformer embeddings
-  Persistent vector database using ChromaDB
-  Answer generation using Groq LLM
-  Fast document retrieval
-  Modular and reusable implementation



#  Architecture



                 PDF Documents
                       │
                       ▼
                Document Loader
                       │
                       ▼
              Text Chunking
                       │
                       ▼
        Sentence Transformer Embeddings
                       │
                       ▼
                  ChromaDB
               (Vector Store)
                       │
          User Question
                       │
                       ▼
          Query Embedding Generation
                       │
                       ▼
          Semantic Similarity Search
                       │
                       ▼
          Retrieved Relevant Chunks
                       │
                       ▼
                 Groq LLM
                       │
                       ▼
                Final Response





# 🛠️ Technologies Used

- Python
- LangChain
- ChromaDB
- Sentence Transformers
- Hugging Face Embeddings
- PyMuPDF / PyPDF
- Groq API
- Jupyter Notebook

---

#  Project Structure



Retrieval-Augmented-Generation/
│
├── RAG.ipynb
├── README.md
├── requirements.txt
├── .gitignore
│
├── data/
│   ├── research1.pdf
│   ├── research2.pdf
│   └── vector_info/
│
└── images/
    └── architecture.png





#  Installation

Clone the repository

```bash
git clone https://github.com/sneha2006bhatia-tech/Retrieval-Augmented-Generation.git
```

Move into the project

```bash
cd Retrieval-Augmented-Generation
```

Install dependencies

```bash
pip install -r requirements.txt
```



#  Supported Documents

Currently supports:

- PDF documents
- Multiple PDFs in a single folder



#  How It Works

### Step 1

Load all PDF files.

### Step 2

Split documents into overlapping chunks.

### Step 3

Generate embeddings using Sentence Transformers.

### Step 4

Store embeddings in ChromaDB.

### Step 5

Convert the user's query into an embedding.

### Step 6

Retrieve the most relevant document chunks.

### Step 7

Pass the retrieved context along with the query to Groq LLM.

### Step 8

Generate a context-aware answer.



#  Example Query

```

Question:

What is Retrieval-Augmented Generation?

```

Output:

```

Retrieval-Augmented Generation (RAG) is a technique that enhances Large Language Models by retrieving relevant external information before generating a response...

```

---

#  Core Components

### Document Loader

- Loads PDF documents
- Supports multiple files

### Text Splitter

- Recursive Character Text Splitter
- Configurable chunk size and overlap

### Embedding Model

- all-MiniLM-L6-v2
- Sentence Transformers

### Vector Store

- ChromaDB Persistent Client
- Efficient semantic search

### Retriever

- Cosine similarity retrieval
- Configurable Top-K retrieval

### LLM

- Groq API
- Qwen 3 32B model



# 📈 Future Improvements

- Streamlit Web Interface
- Conversational Memory
- Hybrid Search (BM25 + Vector Search)
- Support DOCX, TXT, CSV
- Metadata Filtering
- Source Citation
- Multi-modal RAG
- FAISS Support
- Evaluation Metrics



#  Learning Outcomes

Through this project I learned:

- Retrieval-Augmented Generation
- Vector Databases
- Embedding Models
- Semantic Search
- LangChain
- Prompt Engineering
- ChromaDB
- Large Language Models
- Document Processing Pipelines



#  Note

Large datasets, vector databases, and API keys are intentionally excluded from this repository.

Create your own `.env` file containing:

```

GROQ_API_KEY=your_api_key

```

---

#  Author

**Sneha Bhatia**

GitHub:
https://github.com/sneha2006bhatia-tech




