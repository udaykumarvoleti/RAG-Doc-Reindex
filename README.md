# RAG-Doc-Reindex
This Python project focuses on handling document updates in a Retrieval-Augmented Generation (RAG) indexing pipeline. In real-world scenarios, source documents are frequently updated, and the vector database must be kept in sync with the latest content.

The project explores and implements strategies to update the vector database efficiently, including:

Delete and reindex all documents

Detect changes and reindex only updated documents

The goal is to ensure accurate retrieval results while minimizing unnecessary reindexing time and computation.
