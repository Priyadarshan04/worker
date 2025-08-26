# worker

Worker service for the multi-tenant RAG platform.

## Development

- Install: `pip install -r requirements.txt`
- Run: `uvicorn app.main:app --reload`

## Container

- Exposes port 8080
- Uses a slim Python base image for production