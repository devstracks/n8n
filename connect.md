In n8n you can connect to Qdrant using the **HTTP Request** node or the **Qdrant Vector Store** node (if using AI features).

---

## Option 1: HTTP Request node (works for any API call)

1. Add **HTTP Request** node
2. Configure:
   - **Method**: `GET` / `POST` / etc.
   - **URL**: `https://qdrant.nodeplicity.com/collections`
   - **Authentication**: Generic Credential Type → Header Auth
   - **Header Name**: `api-key`
   - **Header Value**: `e8f78b50-e380-4a77-90a6-3e8be9c2e81d`

Example endpoints:
| Action | Method | URL |
|--------|--------|-----|
| List collections | GET | `/collections` |
| Get collection | GET | `/collections/test` |
| Search | POST | `/collections/test/points/search` |
| Upsert points | PUT | `/collections/test/points` |

---

## Option 2: Qdrant Vector Store node (for AI workflows)

n8n has a built-in **Qdrant Vector Store** node for RAG/AI workflows.

1. Go to **Credentials** → Add **Qdrant API**
   - **URL**: `https://qdrant.nodeplicity.com`
   - **API Key**: `e8f78b50-e380-4a77-90a6-3e8be9c2e81d`

2. Use **Qdrant Vector Store** node in your workflow:
   - Insert documents with embeddings
   - Search similar vectors
   - Works with OpenAI/embedding nodes

---

## Quick test workflow

1. **HTTP Request** node:
   - Method: `GET`
   - URL: `https://qdrant.nodeplicity.com/collections`
   - Headers: `api-key: e8f78b50-e380-4a77-90a6-3e8be9c2e81d`

2. Run it → should return your `test` collection

Let me know if you want me to help build a specific workflow (e.g., embed documents → store in Qdrant → search).