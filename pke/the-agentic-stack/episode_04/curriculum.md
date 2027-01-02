# Episode 4 Curriculum: "Retrieval-Augmented Generation (RAG)"

## Prerequisites
- Completion of Episodes 1-3: LLM fundamentals, prompt engineering, and function calling
- Understanding of JSON data structures and API interactions
- Basic familiarity with databases and search concepts
- Experience with text processing and file handling
- Understanding of the tool-use layer from Episode 3

## Learning Objectives

### Remember (Knowledge)
- **Define** RAG as a technique to ground LLM responses in external knowledge without retraining
- **List** the seven steps of the RAG pipeline: ingest, chunk, embed, index, retrieve, augment, generate
- **Identify** the difference between dense vectors (embeddings) and sparse vectors (keywords)
- **Recall** that embedding models convert text into numerical vectors that capture semantic meaning

### Understand (Comprehension)
- **Explain** why RAG solves the knowledge cutoff and hallucination problems inherent in base LLMs
- **Describe** how chunking strategies affect retrieval quality and generation accuracy
- **Summarize** the trade-offs between vector search (semantic) and keyword search (lexical)
- **Paraphrase** why RAG is preferred over fine-tuning for frequently changing factual knowledge

### Apply (Application)
- **Implement** a basic RAG pipeline using open-source tools (embeddings + vector store + retrieval)
- **Configure** chunking parameters (size, overlap, strategy) based on document characteristics
- **Execute** hybrid search combining semantic similarity with keyword matching
- **Use** evaluation metrics (precision, recall, faithfulness) to measure RAG system performance

### Analyze (Analysis)
- **Compare** fixed-size vs semantic chunking strategies for different document types
- **Evaluate** when to choose vector databases vs traditional search engines for retrieval
- **Differentiate** between RAG and fine-tuning based on use case requirements
- **Examine** how retrieval quality impacts final generation accuracy

### Evaluate (Evaluation)
- **Assess** RAG system performance using precision, recall, and faithfulness metrics
- **Justify** embedding model selection based on domain, language, and performance requirements
- **Critique** chunking strategies that break semantic coherence or lose important context

### Create (Synthesis)
- **Design** a RAG architecture that balances retrieval speed with answer quality
- **Construct** evaluation frameworks to measure both retrieval and generation quality
- **Develop** chunking strategies optimized for specific document types (code, legal, technical)

## Episode Arc (20-25 minutes)

### Part 1: Hook - The Knowledge Problem (3-4 minutes)
**"Your LLM doesn't know your data"**
- Open with a concrete scenario: asking GPT-4 about your company's internal policies
- Demonstrate the knowledge cutoff problem with a real example
- Introduce RAG as the "knowledge layer" that sits between your data and the LLM
- Position RAG in the agentic stack: builds on tool use (Episode 3) to access external knowledge

### Part 2: Foundation - RAG Pipeline Overview (5-6 minutes)
**"Seven steps from documents to answers"**
- Walk through the complete RAG pipeline with a concrete example
- **Ingest**: Load documents (PDFs, web pages, databases)
- **Chunk**: Break documents into searchable pieces
- **Embed**: Convert chunks to numerical vectors using embedding models
- **Index**: Store vectors in a searchable database
- **Retrieve**: Find relevant chunks for a user query
- **Augment**: Add retrieved context to the LLM prompt
- **Generate**: Produce grounded, factual responses
- Connect to Episode 3: retrieval as a specialized "tool" the LLM can use

### Part 3: Deep Dive - Chunking and Retrieval Strategies (8-10 minutes)
**"The art and science of breaking up text"**

**Chunking Strategies:**
```python
# Fixed-size chunking (simple but crude)
def fixed_chunk(text, chunk_size=512, overlap=50):
    chunks = []
    for i in range(0, len(text), chunk_size - overlap):
        chunks.append(text[i:i + chunk_size])
    return chunks

# Semantic chunking (preserves meaning)
def semantic_chunk(text, model="sentence-transformers/all-MiniLM-L6-v2"):
    # Split by sentences, group by semantic similarity
    # More complex but preserves context
```

**Embedding Models and Vector Stores:**
- OpenAI's text-embedding-ada-002 vs open-source alternatives (sentence-transformers)
- Vector databases: Chroma (local), Pinecone (managed), pgvector (PostgreSQL extension)
- Build vs Buy decision framework for vector storage

**Retrieval Quality:**
- Precision vs recall trade-offs
- Hybrid search: combining semantic (vector) + lexical (keyword) search
- Re-ranking retrieved results for better relevance

### Part 4: Application - RAG vs Fine-Tuning Decision Framework (4-5 minutes)
**"When to retrieve vs when to retrain"**

```
Decision Tree:
├── Need new FACTS? → RAG
├── Need new BEHAVIOR? → Fine-tuning  
├── Data changes frequently? → RAG
├── Latency critical? → Fine-tuning
└── Need both facts + behavior? → Hybrid approach
```

**Concrete Examples:**
- Customer support chatbot with product docs → RAG
- Code assistant that follows company style → Fine-tuning
- Legal document analysis with current regulations → RAG
- Creative writing in specific voice/tone → Fine-tuning

**Cost and Complexity Analysis:**
- RAG: Higher inference cost, lower training cost, real-time updates
- Fine-tuning: Higher training cost, lower inference cost, static knowledge

### Part 5: Synthesis - Building Production RAG Systems (3-4 minutes)
**"From prototype to production"**
- Evaluation metrics that matter: faithfulness, answer relevancy, retrieval precision
- Common failure modes: poor chunking, irrelevant retrieval, context overflow
- Monitoring and debugging RAG systems in production
- Preview Episode 5: How agents orchestrate multiple RAG queries and tools

## Key Concepts

1. **Retrieval-Augmented Generation (RAG)**: Technique that enhances LLM responses by retrieving relevant information from external knowledge sources
2. **Chunking**: Process of breaking documents into smaller, searchable segments while preserving semantic meaning
3. **Embedding Model**: Neural network that converts text into dense numerical vectors capturing semantic relationships
4. **Vector Database**: Specialized database optimized for storing and searching high-dimensional embedding vectors
5. **Semantic Search**: Information retrieval based on meaning and context rather than exact keyword matching
6. **Hybrid Search**: Combination of semantic (vector) and lexical (keyword) search for improved retrieval accuracy
7. **Faithfulness**: Metric measuring whether generated answers actually use and accurately reflect retrieved context
8. **Context Window**: Maximum amount of text (in tokens) an LLM can process in a single request, limiting RAG context size

## Stack Connection

RAG represents the **Knowledge Layer** in our agentic stack:

```
Episode 4: Knowledge Layer (RAG)
├── Retrieves relevant information from external sources
├── Grounds LLM responses in factual data
└── Builds on Episodes 1-3: LLM fundamentals + prompting + tool use

Previous Layers:
├── Episode 3: Action Layer (Function Calling)
├── Episode 2: Reasoning Layer (Prompt Engineering)  
└── Episode 1: Foundation Layer (LLM Fundamentals)
```

## Practical Examples

### Basic RAG Implementation
```python
# Simple RAG pipeline using open-source tools
from sentence_transformers import SentenceTransformer
import chromadb
import openai

# 1. Embed and index documents
model = SentenceTransformer('all-MiniLM-L6-v2')
client = chromadb.Client()
collection = client.create_collection("docs")

# 2. Retrieve relevant context
def retrieve(query, top_k=3):
    query_embedding = model.encode([query])
    results = collection.query(
        query_embeddings=query_embedding,
        n_results=top_k
    )
    return results['documents'][0]

# 3. Augment prompt with context
def rag_query(question):
    context = retrieve(question)
    prompt = f"""
    Context: {context}
    
    Question: {question}
    
    Answer based only on the provided context:
    """
    return openai.chat.completions.create(
        model="gpt-3.5-turbo",
        messages=[{"role": "user", "content": prompt}]
    )
```

### Chunking Strategy Comparison
```python
# Document-structure aware chunking for technical docs
def structure_aware_chunk(markdown_text):
    chunks = []
    current_section = ""
    
    for line in markdown_text.split('\n'):
        if line.startswith('#'):  # New section
            if current_section:
                chunks.append(current_section.strip())
            current_section = line + '\n'
        else:
            current_section += line + '\n'
    
    return chunks
```

## Free Resources

1. **LangChain RAG Tutorial**: [https://python.langchain.com/docs/use_cases/question_answering/](https://python.langchain.com/docs/use_cases/question_answering/) - Comprehensive guide to building RAG systems with open-source tools

2. **Chroma Vector Database Documentation**: [https://docs.trychroma.com/](https://docs.trychroma.com/) - Open-source vector database with Python integration and local deployment options

3. **Sentence Transformers Documentation**: [https://www.sbert.net/](https://www.sbert.net/) - Open-source embedding models for semantic search and similarity tasks

4. **OpenAI Embeddings Guide**: [https://platform.openai.com/docs/guides/embeddings](https://platform.openai.com/docs/guides/embeddings) - Official documentation for OpenAI's embedding models and best practices

5. **RAG Evaluation Framework (RAGAS)**: [https://docs.ragas.io/](https://docs.ragas.io/) - Open-source framework for evaluating RAG system performance with metrics like faithfulness and answer relevancy

## Success Metrics

By the end of this episode, listeners should be able to:
- Implement a basic RAG pipeline using free, open-source tools
- Choose appropriate chunking strategies based on document characteristics
- Evaluate RAG system performance using precision, recall, and faithfulness metrics
- Make informed Build vs Buy decisions for vector storage and embedding models
- Debug common RAG failures like poor retrieval or context overflow