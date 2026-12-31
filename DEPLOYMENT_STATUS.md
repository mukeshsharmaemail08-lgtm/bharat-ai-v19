# Deployment status

## Added
- `app.py`: FastAPI application and browser chat interface.
- V19 OpenRouter request flow using the `OPENROUTER_API_KEY`, `OPENROUTER_URL`, and `OPENROUTER_MODEL` environment variables.
- V19-style help and safe calculator commands.
- Memory and knowledge retrieval hooks using deployment-configurable JSON paths.
- `/health` and `/chat` endpoints.

## Verified locally
- Python syntax compilation passed.
- App import passed.
- `/help` route logic passed.
- `/calc 25*40` returned `1000`.
- Browser UI route is present.

## Important limitations before public launch
- OpenRouter key has not been configured in Render yet.
- Original notebook audit showed the V19 knowledge JSON had 0 records; memory JSON had 2 records in the Colab Drive runtime. Those data files have not been migrated into this repository.
- Render's ordinary local filesystem is ephemeral. For durable memory/knowledge, configure a persistent disk or external database and set `BHARAT_DATA_DIR` accordingly. The Free plan does not provide persistent disks.
- V15 Voice, V16 Research, and V17 Documents are not enabled in this deployment.
- The service has not yet been deployed or verified at a public URL.

## Render settings
- Runtime: Python 3
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`

Do not commit API keys, memory records, or private knowledge-base records.
