# Open-Source RAG PDF Assistant 📚

An end-to-end Retrieval-Augmented Generation (RAG) system that allows users to converse with multiple PDF documents. This version replaces closed-source embeddings with **Hugging Face's Open Source Embeddings**, ensuring cost-effectiveness and local processing capabilities for vectorization.

## 🚀 Tech Stack
* **Language:** Python
* **Frontend:** Streamlit
* **LLM:** Google Gemini Pro
* **Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2` (Open Source via Hugging Face)
* **Vector Database:** FAISS (Facebook AI Similarity Search)
* **Framework:** LangChain

## 🧠 Why Open Source Embeddings?
Migrating to `all-MiniLM-L6-v2` from closed-source APIs provides:
1. **Zero Cost:** No API charges for generating text vectors.
2. **Privacy & Speed:** Text chunk embedding happens locally rather than sending sensitive PDF data to external servers.

## ⚙️ Installation & Local Setup
Follow these steps to run the project on your local machine:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/your-username/RAG-OpenSource-Embeddings.git](https://github.com/your-username/RAG-OpenSource-Embeddings.git)
   cd RAG-OpenSource-Embeddings
