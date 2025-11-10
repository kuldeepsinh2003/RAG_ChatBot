# 🤖 Chatbot using RAG (Retrieval Augmented Generation)

This project is a **Streamlit-based RAG (Retrieval Augmented Generation) Chatbot** that allows users to upload their own **PDF documents** and interact with them conversationally.  
Instead of relying only on a language model, the chatbot **retrieves relevant information directly from your document**, ensuring more **accurate, context-specific, and trustworthy** responses.

---

## 🧠 How It Works

The system operates in four key steps:

1. **📄 PDF Loading:**  
   Your uploaded document is read and processed.

2. **🧩 Chunking & Embeddings:**  
   The document is split into meaningful text chunks and converted into vector embeddings using **HuggingFace BGE**.

3. **🔍 Vector Search with FAISS:**  
   The embeddings are stored in a **FAISS vector database** for fast and relevant similarity search.

4. **💬 Conversational QA:**  
   The chatbot uses **Llama 3.3** (via **Groq API**) and a **conversation memory buffer**, so the chat feels natural, coherent, and context-aware.

---

## 🎯 Ideal Use Cases

- 📚 Study or Research Assistant  
- 🏢 Company Knowledge Base Chatbot  
- 📘 PDFs like Policies, Reports, Notes, Books, or Manuals  
- ⚙️ Any scenario where you need **accurate answers from your own document**

---

## 📌 Features

✅ Retrieves **accurate information** from your documents  
✅ Uses **Embeddings** to understand semantic context  
✅ **Lightweight** and easy to run locally  
✅ `.env` file used to keep **API Keys secure**  
✅ Supports **multi-turn conversations** with memory retention  


