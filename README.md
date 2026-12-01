# Medical Chatbot

A document-grounded medical-information prototype using Flask, LangChain, FastEmbed,
Qdrant, and Groq. It is an educational tool, not a medical device: it is not clinically
validated and must not be used to diagnose, prescribe, or delay professional care.
Do not submit personally identifiable or sensitive health information.

## Architecture

- **Web app and API:** Flask application served by Gunicorn in a Docker container on
  Amazon ECS Express Mode. Flask serves the frontend and API from the same origin.
- **Retrieval:** PDF text is split into chunks, embedded with
  `sentence-transformers/all-MiniLM-L6-v2`, and stored in Qdrant.
- **Generation:** LangChain passes retrieved context to the configured Groq model.

The browser sends questions to `POST /get`. `GET /health` checks process liveness;
`GET /ready` reports whether retrieval and generation initialized successfully.
Health checks do not prove answer quality.

## Local setup

1. Use Python 3.11 and create/activate a virtual environment.
2. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Configure `GROQ_API_KEY`. For remote Qdrant, also set `QDRANT_URL` and
   `QDRANT_API_KEY`. Without a Qdrant URL, the application uses local `qdrant_db`
   storage. Keep credentials in an ignored local `.env` file or environment variables;
   never put them in frontend code or source control.
4. Put approved PDF source documents in `data/`, then index them:

   ```bash
   python store_index.py
   ```

5. Start the development server and open `http://127.0.0.1:8080`:

   ```bash
   python app.py
   ```

## Tests

Run the backend regression suite:

```bash
python -m unittest discover -v
```

Tests use mocked services and do not require live model or Qdrant credentials.

## Deployment

Build the included `Dockerfile`, push the image to Amazon ECR, then deploy it with
Amazon ECS Express Mode. Configure the container port as `8080` and health check path
as `/health`. Supply `GROQ_API_KEY`, `QDRANT_URL`, and `QDRANT_API_KEY` from AWS
Secrets Manager or Systems Manager Parameter Store; do not put credentials in the
image or source control. Use Qdrant Cloud (or another externally reachable Qdrant
service) for persistent vector storage; the container's local filesystem is ephemeral.
ECS Express Mode requires an ECR image and the ECS task execution and infrastructure
IAM roles. See the [ECS Express Mode getting-started guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-getting-started.html).

The Flask app serves its frontend and API on the same origin, so no separate frontend
hosting or CORS configuration is needed. If you host the frontend separately, set
`FRONTEND_ORIGINS` to a comma-separated list of its exact origins.

After deployment, check `/health` for process status and `/ready` for RAG readiness.
The API returns a not-ready response until a model and compatible Qdrant collection
are available. The GitHub Actions workflow runs tests; it does not deploy to AWS.

## Limitations

- The answer quality depends on the coverage and quality of indexed documents.
- Responses do not currently include source citations or page references.
- There is no user authentication, rate limiting, conversation history, or clinical
  validation.
- Do not use the project with patient records or for medical decisions.
