# RAG Quick Reference

## RAG Pipeline
1. **Ingest:** Load documents (PDFs, web pages).
2. **Chunk:** Break into pieces (512-1024 tokens).
3. **Embed:** Convert to vectors (use sentence-transformers).
4. **Index:** Store in vector database (Chroma, Pinecone).
5. **Retrieve:** Find relevant chunks.
6. **Augment:** Add context to LLM prompt.
7. **Generate:** Produce answers.

## Chunking Strategies
- **Fixed-size:** Simple, may break context.
- **Semantic:** Preserves meaning, more complex.
- **Structure-aware:** Respects document format.

## Embedding Models
- **OpenAI:** text-embedding-ada-002
- **Open-source:** sentence-transformers

## Vector Databases
- **Local:** Chroma
- **Managed:** Pinecone

## Search Techniques
- **Semantic Search:** Meaning-based retrieval.
- **Hybrid Search:** Combines semantic and keyword search.

## Evaluation Metrics
- **Precision:** Relevant chunks retrieved.
- **Recall:** All relevant chunks found.
- **Faithfulness:** Answers use retrieved context.

## Build vs. Buy
- **Prototype:** Chroma for local development.
- **Production:** Pinecone for scalability.

## Common Pitfalls
- Poor chunking breaks context.
- Irrelevant retrieval due to weak embeddings.
- Context overflow in LLM.

## Example Code Snippet
```python
# Simple RAG pipeline
from sentence_transformers import SentenceTransformer
import chromadb

model = SentenceTransformer('all-MiniLM-L6-v2')
client = chromadb.Client()
collection = client.create_collection("docs")

def retrieve(query, top_k=3):
    query_embedding = model.encode([query])
    results = collection.query(query_embeddings=query_embedding, n_results=top_k)
    return results['documents'][0]
```

## Resources
- [LangChain RAG Tutorial](https://python.langchain.com/docs/use_cases/question_answering/)
- [Chroma Documentation](https://docs.trychroma.com/)
- [Sentence Transformers](https://www.sbert.net/)
- [OpenAI Embeddings Guide](https://platform.openai.com/docs/guides/embeddings)
- [RAGAS Framework](https://docs.ragas.io/)