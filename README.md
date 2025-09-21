# Anime Recommender System (LLMOPS)

This repository contains an Anime Recommender System project, developed as a learning exercise based on a Udemy course. The project demonstrates the use of modern machine learning operations (LLMOPS) and vector databases to build a recommendation engine for anime titles.

## About This Repository
- **Learning Purpose:** This is a learning repository inspired by a Udemy course. The code and structure are designed to help understand the concepts of recommendation systems, vector stores, and MLOps best practices.
- **Technologies Used:**
  - Python
  - FastAPI (or Flask, depending on the course)
  - ChromaDB (vector database)
  - Docker
  - Pandas, NumPy, and other data science libraries

## Project Structure
- `app/` - Main application code (API server)
- `src/` - Core modules: data loading, vector store, recommender logic
- `pipeline/` - Data processing and pipeline scripts
- `config/` - Configuration files
- `data/` - Datasets used for recommendations
- `utils/` - Utility functions and custom exceptions
- `chroma_db/` - Vector database files
- `logs/` - Log files
- `requirements.txt` - Python dependencies
- `Dockerfile` - Containerization setup

## Getting Started
1. **Clone the repository:**
   ```sh
   git clone <repo-url>
   cd ANIME-RECOMMENDER-SYSTEM-LLMOPS
   ```
2. **Install dependencies:**
   ```sh
   pip install -r requirements.txt
   ```
3. **Run the application:**
   ```sh
   python app/app.py
   ```
   Or use Docker:
   ```sh
   docker build -t anime-recommender .
   docker run -p 8000:8000 anime-recommender
   ```

## Features
- Content-based anime recommendations
- Vector search using ChromaDB
- Modular pipeline for data processing
- Logging and error handling

## Acknowledgements
- This repository is for educational purposes and is based on a Udemy course. All credits to the original course instructor.

## License
This project is for learning and demonstration purposes only.
