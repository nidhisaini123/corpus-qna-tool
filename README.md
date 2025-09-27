# Natural Language Answering System

## Problem Statement
This project aims to build a system capable of answering questions based on a large corpus of text, specifically the collected works of MK Gandhi. The system should efficiently process natural language queries and return relevant answers extracted from the corpus.

## Project Structure
- `api_call.py`: Handles API requests and responses.
- `dict.cpp`, `dict.h`: Dictionary implementation for word lookups.
- `Node.cpp`, `Node.h`: Data structures for search and indexing.
- `qna_tool.cpp`, `qna_tool.h`: Core logic for question answering.
- `search.cpp`, `search.h`: Search algorithms for text retrieval.
- `tester.cpp`: Testing and validation scripts.
- `unigram_freq.csv`: Frequency data for unigrams in the corpus.
- `Corpora/MK Gandhi/`: Contains the text files of MK Gandhi's collected works.

## How It Works
1. **Corpus Preparation**: The system uses the text files in `Corpora/MK Gandhi/` as its knowledge base.
2. **Indexing & Search**: Implements efficient search algorithms to locate relevant passages.
3. **Question Answering**: Processes user queries, matches them to the corpus, and extracts answers.
4. **API Integration**: Provides an interface for external applications to interact with the system.

## Getting Started
1. Clone the repository and ensure all dependencies in `requirements.txt` are installed.
2. Build the C++ components using the provided `Makefile`.
3. Run the main scripts to start the question answering service.

## Usage
- Place your queries via the API or command-line interface.
- The system will return the most relevant answer from the corpus.

## Requirements
- Python 3.x
- C++ compiler (for building C++ modules)
- Required Python packages (see `requirements.txt`)

## References
- MK Gandhi Collected Works (provided in `Corpora/MK Gandhi/`)

## License
This project is for educational and research purposes only.
