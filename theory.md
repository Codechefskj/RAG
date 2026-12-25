# Retrieval-Augmented Generation (RAG)

## 1. Need of RAG

RAG is useful for solving three main problems:

1. **Private Data:** LLMs may not have access to our private or personal data.
2. **Not Recent Data:** LLMs may not have the latest information.
3. **Hallucination:** LLMs can sometimes generate incorrect or imaginary information.

## 2. Fine-Tuning

Fine-tuning is a method in which we take a pre-trained LLM and train it again using specific data for a particular domain.

**Example:** Training an existing LLM again using medical data to make it better at answering medical-related questions.

## 3. Context Learning

Context learning means providing examples or additional information inside the prompt and then asking the LLM a question.

The model uses the given examples and context to generate an answer.

## 4. RAG (Retrieval-Augmented Generation)

RAG is a way to make a language model smarter by providing extra information at the time we ask a question.

Instead of depending only on its trained knowledge, the LLM uses additional information provided through RAG.

### Basic Flow

    Query + Context
           |
           v
         Prompt
           |
           v
          LLM
           |
           v
        Response

RAG mainly has four steps:

1. **Indexing**
2. **Retrieval**
3. **Augmentation**
4. **Generation**

---

## 5. Indexing

**Indexing** is the process of creating a knowledge base so that information can be searched efficiently at query time.

It has four steps:

### 5.1 Document Ingestion

- We load the source knowledge or documents into the system.
- These documents become the source of information for our knowledge base.

### 5.2 Text Chunking

- It means breaking large documents into smaller pieces called chunks.
- Smaller chunks make it easier to search for relevant information.

**Types of chunking:**

- Semantic Chunking
- Recursive Chunking

### 5.3 Embedding Generation

- It converts unstructured documents into numerical representations called embeddings.
- These embeddings represent the semantic meaning of the text.
- They are converted into high-dimensional vectors.

### 5.4 Store in Vector Store

- We store the generated vectors in a vector database.
- Along with vectors, we also store:
  - Original chunk text
  - Metadata

### Indexing Flow

    Document
        |
        v
    Text Chunking
        |
        v
    Embedding Generation
        |
        v
    Vector Store
    (Vectors + Original Text + Metadata)

---

## 6. Retrieval

**Retrieval** means finding the most relevant pieces of information from the pre-built knowledge base.

It has four steps:

1. **Query Embedding:** Convert the user's query into an embedding vector.
2. **Semantic Search:** Search for relevant information using the query's meaning.
3. **Ranking:** Rank the retrieved results according to their relevance.
4. **Retrieved Text Chunks:** Use the selected text chunks as information for the next step.

---

## 7. Augmentation

In this step, we combine the user's query with the retrieved text chunks.

This creates an enriched prompt containing both:

- User's query
- Retrieved context

The enriched prompt is then given to the LLM.

---

## 8. Generation

After receiving the enriched prompt, the LLM generates the final response using the provided context.

---

## 9. Complete RAG Workflow

    INDEXING PHASE

        Documents
            |
            v
    Document Ingestion
            |
            v
       Text Chunking
            |
            v
    Embedding Generation
            |
            v
       Vector Store
            |
            |
            v
        QUERY PHASE

        User Query
            |
            v
     Query Embedding
            |
            v
      Semantic Search
            |
            v
          Ranking
            |
            v
       Augmentation
    (Query + Retrieved Context)
            |
            v
      LLM Generation
            |
            v
      Final Response