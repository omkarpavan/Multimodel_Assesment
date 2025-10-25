# 🌐 Multimodal Data Processing & RAG System using Gemini + ChromaDB

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Gemini](https://img.shields.io/badge/Google-Gemini%202.5%20Flash-FF6F00)
![Database](https://img.shields.io/badge/VectorDB-ChromaDB-8A2BE2)
![License](https://img.shields.io/badge/License-MIT-green)
![Platform](https://img.shields.io/badge/Platform-Colab%20%7C%20Local-lightgrey)

> 🧠 A smart AI pipeline that processes **text, PDFs, DOCX, PPTX, images, audio, and video** — extracts knowledge, stores embeddings in a **vector database (ChromaDB)**, and performs **Retrieval-Augmented Generation (RAG)** using **Google Gemini 2.5 Flash**.

---

## 🚀 Features

✅ **Multimodal File Support**  
- 📄 PDF  
- 📝 DOCX  
- 📊 PPTX  
- 🗒️ TXT / MD  
- 🖼️ Image (OCR)  
- 🎙️ Audio / Video (Transcription)

✅ **Knowledge Extraction**  
- Extracts and cleans text and formulas  
- Supports multimedia understanding through Gemini API  

✅ **Intelligent Storage**  
- Creates text embeddings using `text-embedding-004`  
- Stores them efficiently in **ChromaDB**  

✅ **RAG (Retrieval-Augmented Generation)**  
- Retrieves relevant document chunks  
- Generates context-aware responses via Gemini  

✅ **Complete Automation**  
- File upload → Extraction → Indexing → Q&A → Text export  

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| 💡 LLM | Google Gemini 2.5 Flash |
| 🧬 Embeddings | text-embedding-004 |
| 🗃️ Vector DB | ChromaDB |
| 🧾 Text Extraction | PyPDF2, python-docx, docxlatex, pytesseract |
| 🖼️ Multimedia | Gemini Multimodal API |
| 🧠 NLP Tools | LangChain Text Splitters |
| 💻 Environment | Google Colab / Local Python 3.10+ |

---

## ⚙️ Installation

### 🧩 1. Clone the Repository
```bash
git clone https://github.com/<your-username>/multimodal-gemini-chromadb.git
cd multimodal-gemini-chromadb


🧠 2. Install Dependencies
pip install -U google-genai google-generativeai pypdf chromadb tiktoken sentence-transformers pytesseract docxlatex langchain-text-splitters
pip install --upgrade "google-genai[grpc]"

🔑 3. Set Up API Key

Get your Gemini API key from Google AI Studio

from getpass import getpass
GEMINI_API_KEY = getpass("Enter your Gemini API key: ")


🧪 Usage
▶️ Step 1: Run the Application

Run the Python script:

python multimodal_rag.py

📤 Step 2: Upload Files

Supported file types:

.pdf, .docx, .pptx, .txt, .md, .png, .jpg, .mp3, .mp4, .mov, .webm, .wav

🔍 Step 3: Ask Questions

After files are processed and stored in ChromaDB, ask:

Enter your question: Summarize the uploaded document.
Enter your question: Who are the key people mentioned?
Enter your question: What is the main takeaway?

💾 Step 4: View Output

All extracted content is automatically saved as:

combined_extracted_text.txt


📁 File location:

In Colab: /content/combined_extracted_text.txt

In Local setup: current working directory

You can download it using:

from google.colab import files
files.download("combined_extracted_text.txt")
