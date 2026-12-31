# BHARAT AI ONE V19

This repository is the deployment workspace for BHARAT AI ONE V19.

## Current status

- The original development work is in a Google Colab notebook.
- The notebook's V19 FastAPI wrapper exposes `/health` and `/chat`.
- The notebook currently depends on Colab runtime state and Google Drive paths.
- A standalone production app, persistent database configuration, and deployment environment variables still need to be prepared.
- Do not deploy this repository until the application source and runtime configuration have been completed.

## Required configuration

Set secrets in the hosting provider's environment settings. Never commit API keys or passwords.

Expected OpenRouter settings:
- `OPENROUTER_API_KEY`
- `OPENROUTER_URL` (normally `https://openrouter.ai/api/v1/chat/completions`)
- `OPENROUTER_MODEL` (the notebook currently uses `openrouter/free`)

## Planned deployment

Target host: Render  
Planned custom domain: `ai.mukesh.com` (DNS can be configured only after the domain is purchased and access is available).

## Important

This repository is not yet a live website. The notebook must first be converted into a self-contained application without losing the existing V19 assistant functionality.
