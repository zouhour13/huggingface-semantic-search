# Hugging Face Semantic Search

## Project Objective

This project explores semantic search using pretrained sentence embedding models from the Hugging Face ecosystem.

The objective is to transform natural language into numerical representations (embeddings) and retrieve documents based on semantic similarity rather than exact keyword matching.

The project uses [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2), a lightweight pretrained transformer model that generates 384-dimensional sentence embeddings.

## Implemented Features

- Load a pretrained Sentence Transformer model.
- Generate document and query embeddings.
- Calculate cosine similarity.
- Rank documents by similarity.
- Retrieve the Top-K most relevant documents.
- Validate search inputs and handle edge cases.

## Learning Objectives

- Explore pretrained transformer models.
- Understand tokenization and sentence embeddings.
- Understand how semantic similarity works.
- Implement a basic document retrieval system.
- Explore the foundations of information retrieval.

## Technical Stack

- Python 3.12
- Hugging Face
- Sentence Transformers
- PyTorch
- NumPy
- scikit-learn
- Jupyter Notebook
- uv

## Current Limitations

- Uses a small, manually defined document collection.
- Stores document embeddings in memory.
- Uses brute-force cosine similarity for retrieval.
- Has not yet been evaluated on a formal retrieval benchmark.

## Future Improvements

- Load documents from external datasets.
- Compare semantic search with keyword-based search.
- Evaluate retrieval quality using Precision@K and Recall@K.
- Benchmark inference performance on CPU and GPU.
- Explore vector databases for larger document collections.
- Integrate the retrieval pipeline into a Retrieval-Augmented Generation (RAG) application.
