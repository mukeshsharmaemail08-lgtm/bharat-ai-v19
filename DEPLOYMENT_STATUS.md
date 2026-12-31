# Deployment status

The repository has a safe starter configuration, but it is not deployable yet.

## Still required

1. Extract the existing V19 engine from the Colab notebook into importable Python modules while preserving its behavior.
2. Replace Colab-only Google Drive paths with persistent host storage.
3. Add and test the production FastAPI entry point and a browser-facing chat interface.
4. Configure `OPENROUTER_API_KEY`, `OPENROUTER_URL`, and `OPENROUTER_MODEL` as host environment variables.
5. Test `/health` and real `/chat` requests on the hosting provider before sharing the site.

Do not commit secrets, user memory data, or private knowledge-base records.
