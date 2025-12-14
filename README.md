# Local RAG Vector Search System

A local Retrieval-Augmented Generation (RAG) system for semantic document search and question answering. Built as a Machine Learning final project.

## Overview

This system allows you to:
- 📤 Upload local documents (PDF, TXT, Markdown, DOCX)
- 🔍 Search documents using natural language queries
- 🤖 Get AI-generated answers grounded in your documents
- 💾 Store everything locally (no cloud dependencies)

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (React)                      │
│  File Upload │ File Management │ Query Interface │ Results  │
└────────────────────────┬────────────────────────────────────┘
                         │ HTTP/REST API
┌────────────────────────┴────────────────────────────────────┐
│                    Backend (FastAPI)                         │
│                                                               │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │File Upload  │───▶│Text Chunking │───▶│  Embedding   │  │
│  └─────────────┘    └──────────────┘    │(MiniLM-L6-v2)│  │
│                                          └───────┬──────┘  │
│                                                  │          │
│                                          ┌───────▼──────┐  │
│                                          │ FAISS Vector │  │
│                                          │    Store     │  │
│                                          └───────┬──────┘  │
│  ┌─────────────┐    ┌──────────────┐          │          │
│  │   Query     │───▶│Embed Query   │──────────┘          │
│  └─────────────┘    └──────────────┘                      │
│        │                                                    │
│        ▼                                                    │
│  ┌─────────────┐    ┌──────────────┐    ┌──────────────┐  │
│  │Retrieve Top │───▶│Build Prompt  │───▶│LLM (Ollama)  │  │
│  │   Chunks    │    │with Context  │    │   Generate   │  │
│  └─────────────┘    └──────────────┘    └──────────────┘  │
└─────────────────────────────────────────────────────────────┘
                         │
                         ▼
                   ┌──────────┐
                   │  Answer  │
                   └──────────┘
```

## What is RAG?

**Retrieval-Augmented Generation** combines:

1. **Retrieval**: Finding relevant information from a knowledge base
2. **Augmentation**: Adding that information to the LLM prompt as context
3. **Generation**: LLM generates answer using the retrieved context

### Why RAG?

- ✅ **Grounded answers**: Responses based on actual documents, not hallucinations
- ✅ **Custom knowledge**: Answer questions about your specific data
- ✅ **Source attribution**: See which documents were used
- ✅ **Up-to-date**: Add new documents without retraining the model

## How It Works

### 1. Document Indexing

```
Document → Text Extraction → Chunking → Embedding → Vector Storage
```

**Chunking Strategy:**
- **Size**: 500 tokens (~375 words)
  - Large enough for context
  - Small enough for precise retrieval
- **Overlap**: 100 tokens (~75 words)
  - Prevents information loss at boundaries
  - Improves recall

**Why Chunking?**
- LLMs have context limits (e.g., 4K tokens)
- Smaller chunks = more precise retrieval
- Overlap ensures continuity

### 2. Embedding

Converts text to dense vector representations using **sentence-transformers**.

**Model**: `all-MiniLM-L6-v2`
- 384-dimensional embeddings
- Fast on CPU (~400 sentences/sec)
- Trained on 1B+ sentence pairs
- Good general-purpose semantic similarity

**Why Vector Embeddings?**
- Captures semantic meaning, not just keywords
- Similar concepts cluster together in vector space
- Enables similarity search via distance metrics

### 3. Vector Similarity Search

Uses **FAISS** (Facebook AI Similarity Search) for efficient k-NN search.

**How it works:**
1. Query is embedded to same vector space as documents
2. Find k nearest neighbors using L2 distance
3. Return top-k most similar chunks

**Why L2 Distance?**
- Since vectors are normalized, L2 distance ≈ cosine similarity
- Faster computation than cosine
- Distance ranges from 0 (identical) to 2 (opposite)

### 4. Prompt Construction

Retrieved chunks are formatted into a prompt:

```
System: You are a helpful assistant...

Context:
[Source 1: document.pdf, chunk 3]
<chunk text>

[Source 2: document.pdf, chunk 7]
<chunk text>

Question: <user question>

Answer based on context:
```

### 5. Answer Generation

**Ollama** runs local LLM (e.g., LLaMA 3.2, Mistral)
- Generates answer based on context
- No API costs
- Privacy-preserving (all local)

## Tech Stack

### Backend
- **FastAPI**: Modern Python web framework
- **sentence-transformers**: Local embeddings
- **FAISS**: Vector similarity search
- **Ollama**: Local LLM inference
- **PyPDF2**: PDF text extraction

### Frontend
- **React 18**: UI library
- **Vite**: Fast build tool
- **TypeScript**: Type safety
- **Tailwind CSS**: Utility-first styling
- **Axios**: HTTP client

## Project Structure

```
rag-local/
├── backend/                    # Python FastAPI backend
│   ├── app/
│   │   ├── main.py            # FastAPI app entry point
│   │   ├── api/               # API endpoints
│   │   │   ├── upload.py      # File upload
│   │   │   └── query.py       # Query & file list
│   │   ├── rag/               # RAG pipeline
│   │   │   ├── embedder.py    # Sentence transformers
│   │   │   ├── chunker.py     # Text chunking
│   │   │   ├── vector_store.py # FAISS wrapper
│   │   │   └── rag_pipeline.py # Complete RAG flow
│   │   ├── models/            # Pydantic models
│   │   └── utils/             # File processing
│   ├── requirements.txt
│   └── README.md
├── frontend/                   # React frontend
│   ├── src/
│   │   ├── components/        # React components
│   │   │   ├── FileUpload.tsx
│   │   │   ├── FileList.tsx
│   │   │   └── QueryInterface.tsx
│   │   ├── api/               # API client
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── package.json
│   └── README.md
├── data/
│   ├── uploads/               # Uploaded files
│   └── vectordb/              # FAISS index
└── README.md
```

## Setup & Installation

### Prerequisites

- **Python 3.9+**
- **Node.js 18+**
- **Ollama** (for local LLM)

### 1. Clone/Setup Project

```bash
cd "/Users/shivamagrawal/Desktop/ML/final project/rag-local"
```

### 2. Backend Setup

```bash
cd backend

# Create virtual environment
python3 -m venv venv
source venv/bin/activate  # On macOS/Linux

# Install dependencies
pip install -r requirements.txt

# Run backend
python -m app.main
```

Backend runs on `http://localhost:8000`

### 3. Frontend Setup

```bash
cd frontend

# Install dependencies
npm install

# Run development server
npm run dev
```

Frontend runs on `http://localhost:5173`

### 4. Install & Configure Ollama

```bash
# Install Ollama (macOS)
brew install ollama

# Start Ollama service
ollama serve

# Pull a model (in another terminal)
ollama pull llama3.2
```

**Alternative models:**
- `ollama pull mistral` (faster)
- `ollama pull llama3.1` (larger, better quality)

## Usage

### 1. Upload Documents

1. Open `http://localhost:5173`
2. Click "Choose File" or drag & drop
3. Select PDF, TXT, MD, or DOCX file
4. Wait for indexing to complete

### 2. Select Active Files

- Click files in the list to toggle selection
- Only selected files will be searched
- Useful for focusing on specific documents

### 3. Ask Questions

1. Enter your question in the text box
2. Click "Search"
3. View the AI-generated answer
4. Expand "Sources" to see retrieved chunks

### Example Queries

- "What are the main findings?"
- "Summarize the methodology section"
- "What recommendations are made?"
- "Compare the results from sections 3 and 4"

## Design Decisions

### Why Local Embeddings?

**Chosen**: `sentence-transformers` with `all-MiniLM-L6-v2`

**Alternatives considered:**
- OpenAI embeddings (requires API, costs money, privacy concerns)
- `all-mpnet-base-v2` (higher quality but 2x slower)

**Rationale:**
- No API costs
- Privacy-preserving
- Fast enough for local use
- Good quality for general-purpose retrieval

### Why FAISS?

**Chosen**: FAISS `IndexFlatL2`

**Alternatives considered:**
- ChromaDB (more features but overkill for this scale)
- Qdrant (requires separate service)
- Pinecone (cloud-based, not local)

**Rationale:**
- Battle-tested by Meta
- Efficient even for 100K+ vectors
- Simple flat index for exact search
- Persistent storage
- No external dependencies

### Why Chunking?

**Chosen**: 500 tokens with 100 token overlap

**Rationale:**
- LLM context limits (can't fit entire docs)
- Smaller chunks = more precise retrieval
- Overlap prevents boundary information loss
- ~500 tokens captures complete paragraphs/ideas

**Trade-offs:**
- More chunks = more storage
- Overlap increases chunks by ~20%
- But significantly improves retrieval quality

### Why Ollama?

**Chosen**: Local LLM via Ollama

**Alternatives considered:**
- OpenAI API (costs, rate limits, privacy)
- HuggingFace transformers (harder to set up)

**Rationale:**
- Free (no API costs)
- Privacy (data stays local)
- Easy to use
- Good model selection
- Fast inference on M-series Macs

## Limitations & Future Work

### Current Limitations

1. **No re-ranking**: Single-stage retrieval only
   - Could add cross-encoder for better precision
   
2. **Fixed chunk size**: Not adaptive to document structure
   - Could implement semantic chunking
   
3. **No query expansion**: Single query embedding
   - Could use HyDE (Hypothetical Document Embeddings)
   
4. **Basic prompt template**: No few-shot examples
   - Could add dynamic few-shot selection
   
5. **No evaluation metrics**: Can't measure quality
   - Should add retrieval recall, answer relevance metrics

### Future Improvements

- [ ] **Hybrid search**: Combine vector + keyword (BM25)
- [ ] **Re-ranking**: Add cross-encoder second stage
- [ ] **Query expansion**: Generate multiple query variations
- [ ] **Streaming responses**: Show LLM output in real-time
- [ ] **Evaluation suite**: Test retrieval & generation quality
- [ ] **Multi-modal**: Support images, tables
- [ ] **Incremental updates**: Update vectors without full rebuild
- [ ] **User feedback**: Learn from thumbs up/down
- [ ] **Query history**: Save and replay past queries
- [ ] **Export Q&A**: Download question-answer pairs

## ML/AI Concepts Demonstrated

### 1. Semantic Search
- Vector embeddings capture meaning
- Similarity in vector space ≈ semantic similarity
- k-NN search for information retrieval

### 2. Transfer Learning
- Pre-trained sentence-transformers
- Fine-tuned on sentence similarity tasks
- Applied to new domain without retraining

### 3. Prompt Engineering
- Structured prompts with system/context/question
- Few-shot learning potential
- Context window management

### 4. RAG Pattern
- Separates knowledge (retrieval) from reasoning (LLM)
- Enables dynamic knowledge updates
- Reduces hallucinations

### 5. Chunking Strategies
- Text segmentation for retrieval
- Trade-offs: granularity vs context
- Overlap for boundary preservation

## Performance Considerations

### Embedding Speed
- ~400 sentences/sec on Apple M1
- Batch processing for multiple chunks
- Model loaded once at startup

### Search Speed
- O(n) for flat index (exact search)
- <100ms for 10K vectors
- Could use IVF for >100K vectors

### LLM Latency
- Depends on model size and hardware
- Typical: 2-10 seconds for response
- Faster models: Mistral, Phi-3
- Slower models: LLaMA 70B

### Storage
- FAISS index: ~4KB per vector (384 dims)
- 1,000 chunks ≈ 4MB index
- 10,000 chunks ≈ 40MB index

## Evaluation Approach

### Retrieval Quality
- **Recall@k**: What % of relevant chunks are in top-k?
- **MRR**: Mean Reciprocal Rank of first relevant chunk
- **NDCG**: Normalized Discounted Cumulative Gain

### Answer Quality
- **Faithfulness**: Answer grounded in context?
- **Relevance**: Answer addresses the question?
- **Completeness**: All important info included?

### Example Evaluation
Create test set of (question, expected_chunks) pairs:
```python
test_cases = [
    {
        "question": "What is the main conclusion?",
        "expected_chunks": [42, 43, 44],
        "document": "paper.pdf"
    }
]
```

Measure how often expected chunks appear in top-5.

## Credits

**ML Final Project 2024**

Built with:
- [FastAPI](https://fastapi.tiangolo.com/)
- [sentence-transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)
- [Ollama](https://ollama.ai/)
- [React](https://react.dev/)
- [Vite](https://vitejs.dev/)

## License

MIT License - Educational project

## Troubleshooting

### Backend won't start
- Ensure Python 3.9+ is installed
- Check virtual environment is activated
- Verify all dependencies installed: `pip list`

### Embedding model download fails
- Check internet connection
- Models downloaded to `~/.cache/torch/sentence_transformers/`
- Try manually: `from sentence_transformers import SentenceTransformer; SentenceTransformer('all-MiniLM-L6-v2')`

### LLM not responding
- Ensure Ollama is running: `ollama serve`
- Check model is installed: `ollama list`
- Pull model: `ollama pull llama3.2`
- Verify endpoint: `curl http://localhost:11434/api/generate`

### Frontend won't connect to backend
- Check backend is running on port 8000
- Check CORS settings in `backend/app/main.py`
- Verify API URL in `frontend/src/api/client.ts`

### File upload fails
- Check file format is supported
- Verify file isn't corrupted
- Check `data/uploads/` directory exists and is writable

### No search results
- Ensure files are indexed (check `GET /api/files`)
- Verify files are selected in UI
- Try more specific questions
- Check embeddings were created successfully
