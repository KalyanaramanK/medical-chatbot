# Medical Chatbot

A document-grounded medical-information prototype built with Flask, LangChain,
FastEmbed, Qdrant, and Groq. It is for educational information only; it is not
clinically validated and must not be used to diagnose, prescribe, or delay
professional care. Do not submit personally identifiable or sensitive health
information.

## Architecture

```mermaid
flowchart LR
    subgraph Indexing["Offline document indexing"]
        PDF["Approved PDFs in data/"] --> Loader["store_index.py<br/>PyPDFLoader"]
        Loader --> Split["Text chunks<br/>500 characters, 20 overlap"]
        Split --> EmbedDocs["FastEmbed<br/>all-MiniLM-L6-v2"]
        EmbedDocs --> Qdrant[("Qdrant<br/>medical-chatbot collection")]
    end

    subgraph Runtime["Application runtime"]
        User["Browser"] -->|"HTTP :8080"| Web["Flask + Gunicorn"]
        Web --> Validate["Validate question"]
        Validate --> Chain["LangChain retrieval chain"]
        Chain --> EmbedQuery["Embed question"]
        EmbedQuery --> Search["Qdrant similarity search<br/>top 3 chunks"]
        Search <--> Qdrant
        Search --> Prompt["Question + retrieved context<br/>+ safety instructions"]
        Prompt --> Model["Groq (preferred)<br/>or OpenAI fallback"]
        Model --> Web
        Web -->|"Text answer"| User
    end
```

### Request flow

1. The browser sends the question as form data to `POST /get`.
2. Flask validates the question and passes it to the LangChain retrieval chain.
3. FastEmbed converts the question to a vector. Qdrant returns the three most
   similar indexed text chunks.
4. LangChain combines the question, retrieved context, and medical safety prompt,
   then sends them to Groq or, if Groq is not configured, OpenAI.
5. Flask returns the answer as plain text to the browser.

The app initializes the model and Qdrant connection at startup. The frontend can
load even when the retrieval chain is unavailable; chat requests then return
`503 Service Unavailable`.

## Requirements

- Python 3.11 for local development and indexing.
- Docker for container builds and runs.
- A Groq API key or an OpenAI API key.
- A Qdrant collection indexed with the same embedding model. Qdrant Cloud or
  another externally reachable Qdrant service is recommended for deployments.

The app prefers Groq when `GROQ_API_KEY` is set. `GROQ_MODEL` is optional and
defaults to `openai/gpt-oss-120b`. If Groq is not configured, the app uses
`OPENAI_API_KEY` when available.

## Configuration

Create a local `.env` file and keep it out of source control:

```dotenv
GROQ_API_KEY=replace_with_your_key
# Optional; defaults to openai/gpt-oss-120b
GROQ_MODEL=openai/gpt-oss-120b
QDRANT_URL=https://your-qdrant-endpoint
QDRANT_API_KEY=replace_with_your_key
```

Alternatively, configure `OPENAI_API_KEY` instead of `GROQ_API_KEY`. If
`QDRANT_URL` is omitted, the indexing script and app use local `qdrant_db`
storage. Local storage is suitable for development, but it is not included in
the Docker build and does not provide durable storage in a cloud container.

Never put credentials in frontend files, commit them, or bake them into a
container image. Use AWS Secrets Manager or Systems Manager Parameter Store for
AWS deployments.

## Index documents

1. Put approved PDF documents in the repository's `data/` directory.
2. Configure `QDRANT_URL` and `QDRANT_API_KEY` in `.env` to use remote Qdrant.
3. Install the Python dependencies and run the indexer:

   ```powershell
   python -m pip install -r requirements.txt
   python store_index.py
   ```

The indexer extracts PDF text, splits it into 500-character chunks with a
20-character overlap, embeds each chunk with
`sentence-transformers/all-MiniLM-L6-v2`, and writes the vectors and text to
the `medical-chatbot` Qdrant collection. Run indexing again when the source
documents change.

## Run locally

Create and activate a virtual environment, then install dependencies:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

On macOS or Linux, activate it with:

```bash
source .venv/bin/activate
```

Configure `.env`, index documents as described above, then start the development
server:

```powershell
python app.py
```

Open `http://127.0.0.1:8080`.

## Run with Docker

Run these commands from the repository root. The `.dockerignore` excludes
`.env`, `data/`, and `qdrant_db/`; pass configuration at runtime and use remote
Qdrant for the container.

```powershell
docker build -t medical-chatbot .
docker run --rm --name medical-chatbot -p 8080:8080 --env-file .env medical-chatbot
```

Open `http://localhost:8080`. If port 8080 is already in use, map a different
host port, for example `-p 8081:8080`, and open `http://localhost:8081`.
Keep the terminal open while the container is running; press `Ctrl+C` to stop it.

## Deploy on an Ubuntu EC2 instance

These steps build the image directly on the EC2 instance. Commands shown after
SSH are for the remote Ubuntu shell, not Windows PowerShell.

1. Launch an Ubuntu EC2 instance. For testing, allow inbound SSH (TCP 22) from
   your IP and app traffic (TCP 8080) from your IP in its security group.
2. Connect using the instance's public DNS or public IP:

   ```powershell
   ssh -i "C:\path\to\your-key.pem" ubuntu@<EC2-PUBLIC-DNS>
   ```

3. In the SSH session, install Docker:

   ```bash
   sudo apt update
   sudo apt install -y docker.io
   sudo systemctl enable --now docker
   sudo usermod -aG docker ubuntu
   exit
   ```

   Reconnect over SSH so the Docker group membership takes effect.

4. Copy or clone the project onto the instance, create `.env` there with the
   required API and Qdrant settings, and ensure the Qdrant collection has been
   indexed. Do not copy secrets into the Docker image.
5. From the project directory on EC2, build and run the container:

   ```bash
   cd ~/medical-chatbot
   chmod 600 .env
   docker build -t medical-chatbot .
   docker run -d --name medical-chatbot --restart unless-stopped \
     -p 8080:8080 --env-file .env medical-chatbot
   ```

6. Open `http://<EC2-PUBLIC-DNS>:8080`. Use the instance's **public** address,
   not its private `172.31.x.x` address. The security group must allow port 8080
   from your client IP.

AWS credits may offset eligible charges, but EC2 compute, storage, and public
IPv4 usage can still incur costs. Check the AWS Billing console and delete
resources when they are no longer needed.

## Alternative: Amazon ECS Express Mode

The Docker image can also be pushed to Amazon ECR and deployed with ECS Express
Mode. Configure container port `8080`, health check path `/health`, and supply
credentials through Secrets Manager or Parameter Store. Use remote Qdrant for
persistent vector storage. Express Mode provisions AWS resources such as a load
balancer and Fargate tasks, which may incur charges. See the
[ECS Express Mode guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/express-service-getting-started.html).

## Health and API endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /` | Serves the chatbot frontend. |
| `POST /get` | Accepts a question in the `msg` form field and returns a text answer. |
| `GET /health` | Process liveness check; returns HTTP 200 when Flask is responding. |
| `GET /ready` | Readiness check; returns HTTP 200 only when the RAG chain initialized. |

`/health` does not prove that the model or Qdrant is ready. If `/ready` returns
503, check the container logs and verify the model credentials and indexed
Qdrant collection.

## Tests

Run the backend regression suite:

```powershell
python -m unittest discover -v
```

Tests mock external services and do not require live model or Qdrant credentials.
The GitHub Actions workflow runs tests; it does not deploy the application.

## Limitations and safety

- This is an educational prototype, not a medical device or clinical decision
  support system.
- Answers depend on the coverage and quality of indexed documents. Responses do
  not currently include source citations or page references.
- There is no authentication, rate limiting, conversation history, or clinical
  validation.
- Do not use patient records or submit personally identifiable or sensitive
  health information.
- Restrict network access during testing. Add authentication, rate limiting, and
  HTTPS before making the service broadly accessible.

  ## output
  <img width="1917" height="1013" alt="image" src="https://github.com/user-attachments/assets/e59246d3-7356-411b-89e4-3465c58482d3" />

