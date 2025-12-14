# Quick Start Guide

## Prerequisites Check

Before starting, ensure you have:

- [ ] Python 3.9 or higher: `python3 --version`
- [ ] Node.js 18 or higher: `node --version`
- [ ] pip: `pip --version`
- [ ] npm: `npm --version`

## Fast Setup (5 minutes)

### 1. Run Setup Script

```bash
cd "/Users/shivamagrawal/Desktop/ML/final project/rag-local"
./setup.sh
```

This will:
- Create Python virtual environment
- Install backend dependencies
- Install frontend dependencies
- Check for Ollama

### 2. Install Ollama (if not installed)

```bash
# macOS
brew install ollama

# Or download from https://ollama.ai
```

### 3. Start Ollama Service

```bash
# Terminal 1
ollama serve
```

### 4. Pull LLM Model

```bash
# Terminal 2 (while ollama serve is running)
ollama pull llama3.2

# Alternative smaller/faster models:
# ollama pull mistral
# ollama pull phi3
```

### 5. Start Backend

```bash
# Terminal 2 (or new terminal)
cd backend
source venv/bin/activate
python -m app.main
```

You should see:
```
Loading embedding model: all-MiniLM-L6-v2...
Model loaded. Embedding dimension: 384
...
RAG system initialized successfully!
```

Backend runs on: `http://localhost:8000`

### 6. Start Frontend

```bash
# Terminal 3
cd frontend
npm run dev
```

Frontend runs on: `http://localhost:5173`

### 7. Open Browser

Navigate to: `http://localhost:5173`

## First Test

### Upload Sample Document

1. Click "Choose File" in the upload section
2. Select `sample_document.md` from the project root
3. Wait for "✓ Uploaded sample_document.md (X chunks created)"

### Ask Questions

Try these queries:

- "What is machine learning?"
- "What are the three types of machine learning?"
- "What is overfitting?"
- "What are some popular Python libraries for ML?"
- "What evaluation metrics are used for classification?"

### View Results

- See the AI-generated answer
- Click "▶ Sources" to view retrieved chunks
- Check similarity scores

## Troubleshooting

### Backend Issues

**Import errors:**
```bash
cd backend
source venv/bin/activate
pip install -r requirements.txt
```

**Port 8000 already in use:**
```bash
lsof -ti:8000 | xargs kill -9
```

### Frontend Issues

**Module not found:**
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install
```

**Port 5173 already in use:**
```bash
lsof -ti:5173 | xargs kill -9
```

### Ollama Issues

**Ollama not responding:**
```bash
# Check if running
curl http://localhost:11434/api/tags

# If not, start it
ollama serve
```

**Model not found:**
```bash
ollama list
ollama pull llama3.2
```

### LLM Fallback

If Ollama isn't working, the system will still:
- Index documents
- Search and retrieve relevant chunks
- Display retrieved context (just won't generate AI answer)

## Manual Setup (if script fails)

### Backend

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
python -m app.main
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Verify Installation

### Check Backend Health

```bash
curl http://localhost:8000/health
```

Expected response:
```json
{
  "status": "healthy",
  "components": {
    "embedder": "operational",
    "vector_store": "operational",
    "rag_pipeline": "operational"
  },
  "stats": {
    "indexed_files": 0,
    "total_chunks": 0,
    "embedding_dimension": 384
  }
}
```

### Check Frontend

Open `http://localhost:5173` in browser
- Should see "Local RAG System" header
- Upload section visible
- No errors in browser console (F12)

## Next Steps

1. **Upload your documents** (PDF, TXT, MD, DOCX)
2. **Index multiple files** for richer context
3. **Experiment with queries** to see retrieval quality
4. **Toggle file selection** to search specific documents
5. **View sources** to understand what context was retrieved

## Development Tips

### Backend Development

- Edit code in `backend/app/`
- Server auto-reloads on file changes (with `uvicorn --reload`)
- Check logs in terminal for debugging

### Frontend Development

- Edit code in `frontend/src/`
- Vite provides hot module replacement
- Changes appear instantly in browser

### Testing Embeddings

```python
from app.rag.embedder import LocalEmbedder

embedder = LocalEmbedder()
embedding = embedder.embed_text("test sentence")
print(f"Shape: {embedding.shape}")  # Should be (384,)
```

### Testing Vector Store

```python
from app.rag.vector_store import FAISSVectorStore
import numpy as np

store = FAISSVectorStore(embedding_dim=384)
test_vec = np.random.rand(1, 384).astype('float32')
store.add_vectors(test_vec, [{"text": "test", "filename": "test.txt"}])
print(f"Vectors in store: {store.index.ntotal}")
```

## Performance Optimization

### For Faster Embedding

Use smaller model (trade-off: lower quality):
```python
embedder = LocalEmbedder(model_name="all-MiniLM-L6-v2")  # Current
# vs
embedder = LocalEmbedder(model_name="paraphrase-MiniLM-L3-v2")  # Faster
```

### For Faster LLM

Use smaller/faster models:
```bash
ollama pull mistral    # Fast, good quality
ollama pull phi3       # Very fast, smaller
ollama pull tinyllama  # Fastest, lower quality
```

Edit `backend/app/rag/rag_pipeline.py`:
```python
answer = self._generate_answer(prompt, model="mistral")
```

## Project Structure Quick Reference

```
rag-local/
├── backend/app/
│   ├── main.py           # Start here for backend
│   ├── api/upload.py     # File upload endpoint
│   ├── api/query.py      # Query endpoint
│   └── rag/              # Core RAG logic
├── frontend/src/
│   ├── App.tsx           # Start here for frontend
│   ├── components/       # UI components
│   └── api/client.ts     # Backend API calls
├── data/
│   ├── uploads/          # Uploaded files stored here
│   └── vectordb/         # FAISS index persisted here
├── README.md             # Comprehensive guide
└── QUICKSTART.md         # This file
```

## Common Tasks

### Clear all indexed data

```bash
rm -rf data/uploads/*
rm -rf data/vectordb/*
```

Then restart backend.

### Check indexed files

```bash
curl http://localhost:8000/api/files
```

### Test query via API

```bash
curl -X POST http://localhost:8000/api/query \
  -H "Content-Type: application/json" \
  -d '{
    "question": "What is machine learning?",
    "top_k": 5
  }'
```

## Getting Help

1. Check terminal logs for errors
2. Review `README.md` for detailed documentation
3. Check `backend/README.md` for API details
4. Check `frontend/README.md` for UI details
5. Ensure all prerequisites are met
6. Try the troubleshooting steps above

## Success Checklist

- [x] Backend running on port 8000
- [x] Frontend running on port 5173
- [x] Ollama serving on port 11434
- [x] Sample document uploaded successfully
- [x] Query returns results with sources
- [x] No errors in browser console
- [x] No errors in terminal logs

If all checked, you're ready to go! 🚀
