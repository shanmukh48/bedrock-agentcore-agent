# Vector Store Process Flow

A vector store is a searchable shelf for meaning. It stores document pieces as vectors—lists of numbers created by an embedding model—so similar meanings can be found quickly.

## 1. Store knowledge: indexing

```mermaid
flowchart LR
    A[Documents<br/>PDFs, policies, web pages] --> B[Chunking<br/>Split into small pieces]
    B --> C[Embedding model<br/>Convert meaning into numbers]
    C --> D[(Vector store<br/>Vector + original text + metadata)]
```

## 2. Answer a question: retrieval and generation

```mermaid
flowchart LR
    A[User question] --> B[Question embedding<br/>Same model creates a vector]
    B --> C[(Vector store<br/>Similarity search)]
    C --> D[Top matching chunks<br/>Relevant document pieces]
    D --> E[LLM<br/>Reads question + chunks]
    E --> F[Answer]
```

## Simple memory

- **Embedding model:** meaning-to-numbers converter.
- **Vector store:** searchable meaning shelf.
- **LLM:** reader and answer writer.

The vector store does not generate the answer. It finds the right document pieces, and the LLM uses those pieces to answer.
