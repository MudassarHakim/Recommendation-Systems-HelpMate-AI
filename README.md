# Recommendation Systems HelpMate AI

## Project Overview
This project implements a Retrieval-Augmented Generation (RAG) system known as "HelpMate AI" designed to efficiently retrieve and manage information from complex documents, such as life insurance policies. It features a semantic search pipeline augmented with a specialized caching mechanism, offering rapid text retrieval while minimizing API costs and latency.

## Key Features
- **Intelligent PDF Extraction**: Extracts text and isolates tables seamlessly from PDF documents using `pdfplumber`, ensuring clean data processing.
- **Context-Aware Text Chunking**: Implements a customized sliding-window chunking mechanism to optimally preserve contextual meaning across text segments.
- **Vector Database Integration**: Utilizes `ChromaDB` for the persistent storage and scalable retrieval of document embeddings.
- **Semantic Caching Mechanism**: A dedicated cache collection intercepts user queries. If a semantically similar query (determined via a distance threshold) exists in the cache, the system returns the cached context instantly, bypassing the need to query the main document collection.
- **High-Quality Embeddings**: Converts text into vector representations using OpenAI's `text-embedding-ada-002` embedding function.

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/MudassarHakim/Recommendation-Systems-HelpMate-AI.git
   cd Recommendation-Systems-HelpMate-AI
   ```

2. Establish a virtual environment (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install the required dependencies:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Configuration**: Ensure you have an active OpenAI API key. The notebook expects it to be available (e.g., read from a designated text file or set as an environment variable).
2. **Execute the Pipeline**: Open and run `helpmate-ai-upgrad_mudassar_hakim.ipynb` using Jupyter Notebook or JupyterLab.
   - The notebook will parse the provided sample PDF, chunk its contents, and generate embeddings.
   - These embeddings are stored in a persistent local ChromaDB directory.
3. **Querying the System**: You can use the `input()` cells at the bottom of the notebook to interact with the system.
   - Example Query: *"What types of coverage does this policy include?"*
   - The pipeline will search the semantic cache first; if no close match is found, it will execute a full semantic search against the document collection, returning the most relevant chunks and simultaneously caching the result for future identical or similar queries.

## Repository Structure

- `helpmate-ai-upgrad_mudassar_hakim.ipynb`: The primary Jupyter Notebook containing the full data extraction, embedding, and caching retrieval pipeline.
- `requirements.txt`: The list of Python dependencies required to run the notebook.
- `Project_Report_HelpMate_AI_Mudassar_Hakim.pdf`: A comprehensive project report detailing the system architecture, methodology, and evaluation.
- `search1.png`, `search2.png`, `search3.png`: Visual representations/screenshots of the core semantic search functionality.
- `Query1.png`, `Query2.png`, `Query3.png`: Screenshots demonstrating the execution and outcomes of specific queries.

## Technologies Used
- **Python 3.10+**
- **ChromaDB**: For vector storage and retrieval.
- **OpenAI API**: For generating text embeddings.
- **pdfplumber**: For robust PDF parsing.
- **Sentence Transformers**
- **Pandas**: For structured data manipulation.

## Future Enhancements
- Integration of a Large Language Model (e.g., GPT-4 or Claude) to synthesize the retrieved context into fluid, conversational answers, turning the retrieval system into a fully-fledged RAG chatbot.
- Exploring advanced reranking methods (such as cross-encoders) for heightened retrieval precision.
