# Sentence Transformers API
A lightweight Flask API that generates embeddings for input text using the [Sentence Transformers](https://www.sbert.net/) library with the `all-MiniLM-L6-v2` model.

### Why this project?
This service provides a simple HTTP interface for generating vector embeddings from text.  
It’s useful for:
- Storing embeddings in vector databases like **Qdrant**, **Pinecone**, or **Weaviate**.
- Performing semantic search, clustering, or similarity comparisons.
- Powering recommendation systems or NLP-driven features.

### Installation

1. Create and activate a virtual environment (recommended):

```bash
python3 -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

### Run locally

```bash
python app.py
```

The API will be available at http://localhost:5001/embed accepting POST requests with JSON body:

```bash
{
  "text": "Your text to embed"
}
```
The response example:
```bash
{
  "embedding": [
    0.01851784624159336,
    -0.004652775336057901,
    ...
  ]
}
```

### Example use case
You can use this API to vectorize text before storing it in Qdrant or another vector database.
For example, to store a product description:

1. Send the text to this API.
2. Store the resulting vector in Qdrant along with the product metadata.
3. Later, when a user searches, convert their query to an embedding and retrieve the most semantically similar products.

---
### Note: 
- The default model all-MiniLM-L6-v2 is a general-purpose, small-size embedding model.
- You can swap it for a domain-specific model if needed.