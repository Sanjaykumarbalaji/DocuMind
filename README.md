# DocuMind – Intelligent Document Intelligence Platform (RAG)

DocuMind is a Retrieval-Augmented Generation (RAG) platform that transforms static documents into a conversational knowledge engine.

## 🚀 Getting Started

### 1. Prerequisites
- Python 3.9+
- Node.js 18+
- OpenAI API Key

### 2. Setup
1. Clone the repository.
2. In the `backend` directory, create a `.env` file and add your OpenAI API key:
   ```env
   OPENAI_API_KEY=sk-your-key-here
   ```
3. Install backend dependencies:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```
4. Install frontend dependencies:
   ```bash
   cd frontend
   npm install
   ```

### 3. Run the App
Run the provided PowerShell script:
```powershell
./start-app.ps1
```

## ✨ Features
- **Document Ingestion**: Upload PDF and TXT files.
- **Semantic Search**: Powered by FAISS and OpenAI Embeddings.
- **Conversational AI**: Chat with your documents using GPT-4.
- **Source Citations**: AI responses include references to specific document sections.
- **Premium UI**: Glassmorphism design with Framer Motion animations.

## 🛠️ Tech Stack
- **Frontend**: Next.js, Tailwind CSS, Lucide, Framer Motion.
- **Backend**: FastAPI, LangChain, FAISS.
- **Intelligence**: OpenAI GPT-4o.
