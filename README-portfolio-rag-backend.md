# Portfolio RAG Backend

A retrieval-augmented generation (RAG) backend that powers a conversational AI assistant — chat with an AI to ask questions and get answers grounded in real, retrieved context rather than the model's raw memory.

## Overview

Instead of relying purely on a language model's built-in knowledge, this backend retrieves relevant source content and feeds it to the LLM as context before generating a response. This keeps answers grounded, accurate, and specific to the underlying source material — a common pattern for building trustworthy AI chat products. It pairs with the [portfolio-rag-frontend](https://github.com/mamathabyreddy99/portfolio-rag-frontend) repo for the chat interface.

## Tech Stack

- **Python**
- **LangChain** — retrieval and LLM orchestration
- **RAG (Retrieval-Augmented Generation)** architecture

## How It Works

1. **Ingest** — Source content is chunked and embedded.
2. **Retrieve** — On each user query, the most relevant chunks are retrieved based on semantic similarity.
3. **Generate** — Retrieved context is passed to the LLM along with the user's question to produce a grounded response.
4. **Serve** — The backend exposes an API that the frontend chat interface calls to send queries and receive responses.

## Setup

```bash
git clone https://github.com/mamathabyreddy99/portfolio-rag-backend.git
cd portfolio-rag-backend
pip install -r requirements.txt
```

Add any required API keys (e.g. LLM provider key) to your environment, then run the backend server. Pair with the frontend repo for the full chat experience.

## Related

- Frontend: [portfolio-rag-frontend](https://github.com/mamathabyreddy99/portfolio-rag-frontend)

## Author

Mamatha Byreddy — [LinkedIn](https://www.linkedin.com/in/byreddy-mamatha-296a221a8/) · [GitHub](https://github.com/mamathabyreddy99)
