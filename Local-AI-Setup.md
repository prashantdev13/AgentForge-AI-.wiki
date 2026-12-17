# Local AI Setup

AgentForge expects an OpenAI-compatible chat completions endpoint.

## Endpoints
- GET `/health`
- POST `/v1/chat/completions`

## Example test
```bash
curl http://127.0.0.1:8080/health
```

## Expected response
The frontend reads:
`choices[0].message.content`

The configured model identifier is `qwen`.

## Important
127.0.0.1 refers to the device running the frontend. Inside Android WebView it refers to Android itself. Ensure the AI server is reachable from that environment.
