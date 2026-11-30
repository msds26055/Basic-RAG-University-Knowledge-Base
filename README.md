
# Basic RAG — University Knowledge Base

## Project Overview
This project implements a Basic Retrieval-Augmented Generation (RAG) system using a sample university knowledge base.

The system retrieves relevant information from documents and uses FLAN-T5 to generate answers.

## Technologies Used
- Python
- Google Colab
- Sentence Transformers
- FAISS
- Hugging Face Transformers
- FLAN-T5

## RAG Workflow
1. Document collection
2. Document chunking
3. Text embeddings
4. FAISS vector indexing
5. Similarity-based retrieval
6. Answer generation using FLAN-T5

## Installation
Install the required libraries:

```bash
pip install sentence-transformers faiss-cpu transformers sentencepiece
```

## How to Run
1. Download or open Basic_RAG_Implementation.ipynb.
2. Open it using Google Colab.
3. Run the notebook cells from top to bottom.
4. Ask questions about the sample university documents.
5. View generated answers and their source documents.

## Sample Questions
- What is the minimum attendance requirement?
- How much is the semester tuition fee?
- What documents are required for admission?
- What are the university library rules?

## Dataset
The project uses six illustrative university documents covering:
- Admission policy
- Fee structure
- Attendance policy
- Examination rules
- Scholarship policy
- Library rules

These are sample demonstration documents, not official university policies.

## Author
Student Assignment — Retrieval-Augmented Generation (RAG)

