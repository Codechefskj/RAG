# RAG Interview Questions and Answers

Simple, interview-friendly answers covering 40 RAG interview questions.

## 1. Basic RAG Interview Questions

### 1. What is Retrieval-Augmented Generation (RAG)?

RAG is a technique that provides external information to an LLM before it generates an answer. It helps the LLM give more accurate and updated answers.

**Example:** A chatbot answers questions using company documents.

### 2. Why is RAG needed in Large Language Models?

RAG is needed because:

1. LLMs may not have access to private data.
2. LLMs may have outdated information.
3. LLMs can generate incorrect answers (hallucinations).

RAG provides relevant information to help solve these problems.

### 3. Explain the RAG Architecture.

RAG has four main steps:

1. **Indexing:** Store documents in a searchable format.
2. **Retrieval:** Find relevant information from the database.
3. **Augmentation:** Combine the user's query with retrieved information.
4. **Generation:** The LLM generates the final answer using the context.

### 4. What is the Difference Between RAG and Fine-Tuning?

| RAG | Fine-Tuning |
|---|---|
| Provides external information to an LLM. | Trains an existing model again. |
| Does not change model weights. | Changes model weights. |
| Useful for updated information. | Useful for improving specific tasks or behaviour. |
| Usually easier to update. | Requires additional training. |

### 5. What are the Main Types of RAG?

1. **Naive RAG:** Basic RAG with simple retrieval and generation.
2. **Advanced RAG:** Uses techniques like query rewriting and reranking to improve results.
3. **Modular RAG:** Uses different independent modules that can be combined and customized.

---

## 2. Document Chunking Interview Questions

### 6. What is Chunking in RAG, and Why is it Important?

Chunking means breaking large documents into smaller pieces called chunks.

It is important because it makes searching easier, helps retrieve relevant information and reduces unnecessary context.

### 7. What are the Different Chunking Strategies Used in RAG?

Common chunking strategies are:

1. **Fixed-size Chunking:** Divides text into chunks of a fixed size.
2. **Recursive Chunking:** Splits text using separators like paragraphs and sentences.
3. **Semantic Chunking:** Divides text based on meaning.

### 8. What is Chunk Overlap, and Why is it Used?

Chunk overlap means keeping some common text between consecutive chunks.

It prevents important information from being lost when a sentence or topic is divided.

**Example:**

- Chunk 1: A B C D E
- Chunk 2: D E F G H

Here, D and E are overlapping words.

### 9. How do you Choose the Right Chunk Size?

I choose chunk size based on:

- Document type.
- Amount of information.
- Retrieval accuracy.
- LLM context window.

Smaller chunks provide more specific information, while larger chunks provide more context.

### 10. What is the Difference Between Chunking and Tokenization?

- **Chunking:** Divides a large document into smaller pieces.
- **Tokenization:** Converts text into smaller units called tokens that an LLM can process.

---

## 3. Embeddings and Vector Database

### 11. What are Embeddings in RAG?

Embeddings are numerical representations of text. They convert text into vectors that represent its meaning. These vectors help us find similar information.

### 12. What is a Vector Database?

A vector database stores embeddings (vectors) and helps find similar vectors quickly.

**Examples:** Pinecone, ChromaDB, FAISS and Milvus.

### 13. Difference Between Vector Database and Traditional Database?

| Vector Database | Traditional Database |
|---|---|
| Stores and searches vectors. | Stores structured data. |
| Finds similar meanings. | Finds exact values. |
| Uses similarity search. | Uses SQL queries. |

### 14. What is Cosine Similarity in Vector Search?

Cosine similarity measures how similar two vectors are by calculating the angle between them. A higher score means the vectors are more similar in direction.

### 15. Difference Between Semantic Search and Keyword Search?

- **Keyword Search:** Finds information based on exact words.
- **Semantic Search:** Finds information based on meaning.

**Example:** A search for "How to fix my car?" can find a document titled "Car repair guide" even when the exact words are different.

---

## 4. Retrieval Techniques and Optimisation

### 16. What is Top-K Retrieval in RAG?

Top-K retrieval means selecting the K most relevant documents or chunks for a given query.

**Example:** If K = 5, the system retrieves the top 5 relevant chunks.

### 17. What is Hybrid Search?

Hybrid search combines keyword search and semantic search. It helps retrieve information using both exact keywords and meaning.

### 18. What is Reranking in RAG?

Reranking means sorting the retrieved documents again based on their relevance to the user's query. It helps move the most useful documents to the top.

### 19. What is Query Rewriting, and When is it Useful?

Query rewriting means changing the user's query into a clearer or better search query.

It is useful when the user's question is unclear or contains incomplete information.

**Example:**

- Original: "What about its price?"
- Rewritten: "What is the price of the iPhone 16?"

### 20. What is Metadata Filtering in RAG?

Metadata filtering means filtering documents using additional information like date, category, author or department.

**Example:** Retrieve only documents from the HR department.

### 21. What is Contextual Retrieval?

Contextual retrieval means adding extra information about a chunk before searching for it. It helps the system understand the chunk's context and retrieve more relevant information.

---

## 5. RAG Evaluation Interview Questions

### 22. How do you Evaluate a RAG Pipeline?

I evaluate a RAG pipeline by checking:

1. Whether the correct documents are retrieved.
2. Whether the answer is relevant.
3. Whether the answer is supported by the given context.
4. Whether the response is accurate.

### 23. What are the Important Metrics Used in RAG Evaluation?

Some important metrics are:

- **Faithfulness:** Is the answer supported by the context?
- **Answer Relevancy:** Does the answer match the question?
- **Context Precision:** Are the retrieved chunks relevant?
- **Context Recall:** Did we retrieve all the important information?

### 24. What is the Difference Between Context Precision and Context Recall?

- **Context Precision:** Checks how many retrieved chunks are relevant.
- **Context Recall:** Checks whether all important information was retrieved.

**Example:** If 5 chunks are retrieved and only 3 are relevant, some retrieved results are irrelevant, so precision is lower than if all 5 were relevant.

### 25. What is Faithfulness in RAG?

Faithfulness checks whether the generated answer is based on the retrieved context. A faithful answer does not add unsupported information.

### 26. What is RAGAS, and How is it Used?

RAGAS is a framework used to evaluate RAG systems.

It measures metrics like:

- Faithfulness.
- Answer Relevancy.
- Context Precision.
- Context Recall.

### 27. How would you Identify Whether a RAG Failure Comes from Retrieval or Generation?

I check the retrieved documents first.

- If the retrieved documents are irrelevant, the problem is in retrieval.
- If the documents are correct but the answer is wrong, the problem is in generation.

---

## 6. Advanced RAG Interview Questions

### 28. What is Agentic RAG?

Agentic RAG uses AI agents to decide how and when to retrieve information. The agent can choose tools, perform multiple searches and improve the answer.

### 29. What is Graph RAG?

Graph RAG uses a knowledge graph to store relationships between entities. It helps answer questions that require understanding connections between different pieces of information.

### 30. How do you Reduce Hallucinations in a RAG System?

I can reduce hallucinations by:

1. Retrieving relevant documents.
2. Providing clear context.
3. Giving instructions to answer only from the context.
4. Asking the LLM to say "I don't know" when information is missing.
5. Evaluating the generated answers.

### 31. How do you Handle Multi-Hop Questions in RAG?

Multi-hop questions require information from multiple documents.

I retrieve information from different documents and combine it to generate the final answer.

**Example:** Finding a company's CEO and then finding which university that CEO attended.

### 32. How would you Handle Frequently Updated Documents in RAG?

I update the knowledge base whenever documents change. I remove outdated embeddings and generate new embeddings for updated documents. This keeps the information fresh.

---

## 7. RAG System Design Interview Questions

### 33. Design a RAG-Based Chatbot for Company Documents.

I would design it using these steps:

1. Upload company documents.
2. Extract text from documents.
3. Split text into chunks.
4. Generate embeddings.
5. Store embeddings in a vector database.
6. Convert the user's query into an embedding.
7. Retrieve relevant chunks.
8. Send the query and context to the LLM.
9. Return the final answer.

### 34. How would you Design a RAG System for One Million Documents?

I would use:

1. Distributed document processing.
2. Efficient chunking.
3. Batch embedding generation.
4. A scalable vector database.
5. Metadata filtering.
6. Caching for frequently asked questions.
7. Monitoring and evaluation.

This would help the system handle a large number of documents efficiently.

### 35. How would you Improve the Latency of a RAG Pipeline?

I would improve latency by:

1. Using caching.
2. Optimizing chunk size.
3. Using efficient embedding models.
4. Reducing the number of retrieved chunks.
5. Using parallel processing.
6. Using a fast vector database.

### 36. How would you Secure a RAG Application?

I would secure it using:

1. Authentication and authorization.
2. Role-based access control.
3. Data encryption.
4. Input validation.
5. Filtering documents based on user permissions.
6. Protection against prompt injection.

### 37. How would you Prevent Duplicate or Outdated Information in a RAG Knowledge Base?

I would:

1. Check duplicate documents using unique IDs or hashes.
2. Track document versions.
3. Remove old embeddings.
4. Update embeddings when documents change.
5. Maintain metadata like creation date and update date.

---

## 8. Practical RAG Coding and Implementation Questions

### 38. How do you Build a Basic RAG Pipeline in Python?

I would follow these steps:

1. Load documents using a document loader.
2. Split documents into chunks.
3. Generate embeddings.
4. Store embeddings in a vector database.
5. Retrieve relevant chunks when a user asks a question.
6. Pass the retrieved context to an LLM.
7. Generate the final answer.

### 39. What is the Difference Between LangChain and LlamaIndex?

| LangChain | LlamaIndex |
|---|---|
| Framework for building LLM applications. | Framework focused on connecting LLMs with data. |
| Supports agents, chains and tools. | Supports document indexing and retrieval. |
| Useful for general LLM workflows. | Useful for RAG applications. |

### 40. How would you Debug a RAG Pipeline that Returns Irrelevant Answers?

I would debug it step by step:

1. Check whether documents are loaded correctly.
2. Check chunk size and chunk overlap.
3. Check embedding generation.
4. Check retrieved documents.
5. Check similarity scores.
6. Check the prompt given to the LLM.
7. Evaluate the final answer.

This helps identify whether the problem is in indexing, retrieval or generation.


---
### 41. What are the Different Ranking Techniques Used in RAG?

Ranking techniques are used to arrange retrieved document chunks based on their relevance to the user's query.

Common techniques are:

1. **Cosine Similarity:** Compares the meaning of query and document embeddings.
2. **Dot Product:** Calculates the product of two vectors.
3. **Euclidean Distance:** Measures the distance between two vectors.
4. **BM25:** Ranks documents based on keyword matching.
5. **Cross-Encoder:** Compares the query and document together and gives a relevance score.


---
### 42. What are the Main Bottlenecks of RAG?

Bottlenecks are problems that reduce the speed or accuracy of a RAG system.

Common bottlenecks are:

1. **Poor Chunking:** Important context may get lost.
2. **Poor Embeddings:** Irrelevant documents may be retrieved.
3. **Slow Retrieval:** Searching large amounts of data takes time.
4. **Incorrect Ranking:** Relevant documents may appear lower.
5. **Context Window Limitation:** LLMs can process limited context.
6. **Hallucination:** LLM may generate incorrect answers.
7. **High Cost:** Embedding and LLM API calls can be expensive.
8. **Outdated Data:** Old information may be retrieved.