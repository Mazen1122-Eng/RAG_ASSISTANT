
# RAG Lecture Assistant

A Python-based Retrieval-Augmented Generation (RAG) system
designed to answer questions using Information Retrieval lectures
and section materials.

## Project Overview

The system combines semantic search and keyword search
to retrieve relevant lecture chunks and generate answers
using a language model.

## Main Features

- PDF text extraction
- Text preprocessing and chunking
- Semantic search using BAAI/bge-m3
- Keyword search using BM25
- Hybrid retrieval using Reciprocal Rank Fusion (RRF)
- Top-K document ranking
- Answer generation using Google FLAN-T5 Large
- Source and page reference display

## Technologies

- Python
- Sentence Transformers
- ChromaDB
- BM25
- Hugging Face Transformers
- FLAN-T5 Large

## Project Structure

- src/: Python source code
- requirements.txt: Required dependencies
- README.md: Project documentation

## Installation

Clone the repository:

```bash
git clone https://github.com/USERNAME/RAG_Lecture_Assistant.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Add the lecture PDF files locally and run the document
processing and indexing scripts before starting the assistant.

## Run

```bash
python src/rag_assistant.py
```

## Notes

Lecture PDFs, generated chunks, embeddings, ChromaDB files,
and virtual environments are not included in this repository.

The embedding and generation models are downloaded
when required.

## Project Status

Implemented:
- Document processing
- Semantic retrieval
- BM25 keyword retrieval
- Hybrid retrieval and ranking
- Answer generation
