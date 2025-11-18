# Architecture

This document describes the architecture and design of the RAG Process Visualizer.

## Technology Stack

### Frontend
- **Next.js 14**: React framework with App Router
- **React 18**: UI library
- **TypeScript**: Type-safe development
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Animation library
- **Lucide React**: Icon library

### Backend
- **Next.js API Routes**: Serverless API endpoints
- **TypeScript**: Type-safe API development

## Project Structure

```
RAG_Visualizer/
├── app/
│   ├── api/              # API routes
│   │   ├── chunk/        # Document chunking endpoint
│   │   ├── embed/        # Embedding generation endpoint
│   │   ├── query/        # Query processing endpoint
│   │   ├── generate/    # Response generation endpoint
│   │   └── vectordb/     # Vector DB storage endpoint
│   ├── page.tsx          # Main application page
│   ├── layout.tsx        # Root layout
│   └── globals.css       # Global styles
├── components/           # React components
│   ├── DocumentInput.tsx
│   ├── ChunkingStage.tsx
│   ├── EmbeddingStage.tsx
│   ├── VectorDBStage.tsx
│   ├── QueryStage.tsx
│   ├── RetrievalStage.tsx
│   ├── GenerationStage.tsx
│   ├── PipelineTracker.tsx
│   └── FlowConnector.tsx
├── package.json
├── tsconfig.json
└── tailwind.config.js
```

## Component Architecture

### Main Page (`app/page.tsx`)

The main page orchestrates the entire pipeline:
- Manages global state for all stages
- Handles data flow between components
- Controls active stage highlighting
- Manages pipeline progression

### Stage Components

Each stage is a self-contained component:

1. **DocumentInput**: Handles document input and chunk size configuration
2. **ChunkingStage**: Displays chunked documents
3. **EmbeddingStage**: Shows embedding generation with manual trigger
4. **VectorDBStage**: Manages vector database storage
5. **QueryStage**: Handles user queries
6. **RetrievalStage**: Displays retrieval results
7. **GenerationStage**: Shows final generated response

### Supporting Components

- **PipelineTracker**: Visual progress indicator
- **FlowConnector**: Animated connectors between stages

## Data Flow

```
Document Input
    ↓
Chunking (API: /api/chunk)
    ↓
Embedding Generation (API: /api/embed) [Manual]
    ↓
Vector DB Storage (API: /api/vectordb) [Manual]
    ↓
Query Processing (API: /api/query)
    ↓
Retrieval (Results from /api/query)
    ↓
Generation (API: /api/generate)
    ↓
Final Response
```

## API Architecture

### Chunking API (`/api/chunk`)

**Input:**
```json
{
  "text": "document text...",
  "chunkSize": 200
}
```

**Output:**
```json
{
  "chunks": [
    {
      "id": "chunk-0",
      "text": "chunk text...",
      "index": 0
    }
  ]
}
```

**Algorithm:**
- Splits text by sentence boundaries
- Groups sentences into chunks respecting size limit
- Preserves sentence integrity

### Embedding API (`/api/embed`)

**Input:**
```json
{
  "chunks": [...]
}
```

**Output:**
```json
{
  "embeddings": [
    {
      "chunkId": "chunk-0",
      "vector": [0.123, -0.456, ...],
      "dimension": 384
    }
  ]
}
```

**Note:** Currently uses simulated embeddings. In production, this would call OpenAI, Cohere, or similar APIs.

### Query API (`/api/query`)

**Input:**
```json
{
  "query": "user query",
  "embeddings": [...],
  "chunks": [...]
}
```

**Output:**
```json
{
  "query": "user query",
  "relevantChunks": [...],
  "scores": [0.95, 0.87, 0.82]
}
```

**Algorithm:**
- Generates query embedding
- Calculates cosine similarity with all chunk embeddings
- Returns top 3 most relevant chunks

### Generation API (`/api/generate`)

**Input:**
```json
{
  "query": "user query",
  "context": ["chunk 1", "chunk 2", ...]
}
```

**Output:**
```json
{
  "prompt": "user query",
  "response": "generated answer...",
  "context": [...]
}
```

**Note:** Currently uses template-based generation. In production, this would call GPT-4, Claude, or similar LLMs.

### Vector DB API (`/api/vectordb`)

**Input:**
```json
{
  "embeddings": [...]
}
```

**Output:**
```json
{
  "success": true,
  "stored": 5,
  "message": "Successfully stored 5 vectors"
}
```

## State Management

The application uses React's `useState` for state management:

- **documents**: Array of input documents
- **chunks**: Array of document chunks
- **chunkSize**: Current chunk size configuration
- **embeddings**: Array of generated embeddings
- **isStoredInVectorDB**: Boolean flag for storage status
- **queryResult**: Retrieved chunks and scores
- **generationResult**: Final generated response
- **activeStage**: Currently processing stage

## Styling Architecture

### Tailwind CSS

- Utility-first approach
- Custom color palette for each stage
- Responsive design with mobile-first approach
- Custom animations via Tailwind classes

### Component Styling

Each stage has a distinct color theme:
- Document: Blue
- Chunking: Yellow
- Embedding: Purple
- Vector DB: Teal
- Query: Green
- Retrieval: Orange
- Generation: Indigo

## Performance Considerations

### Client-Side
- Lazy loading of components
- Optimized re-renders with React hooks
- Efficient state updates

### Server-Side
- API routes are serverless functions
- Simulated delays for realistic UX
- Efficient chunking algorithm

## Future Enhancements

Potential improvements:
- Real embedding API integration
- Real LLM integration
- Vector database integration (Pinecone, Weaviate)
- Batch processing
- Export/import functionality
- Advanced chunking strategies
- Multiple embedding models
- Query history

## Security Considerations

Current implementation:
- No authentication required (demo)
- No sensitive data storage
- Client-side processing for demo

For production:
- Add authentication
- Secure API keys
- Rate limiting
- Input validation
- Sanitization

