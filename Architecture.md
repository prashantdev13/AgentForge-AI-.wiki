# Architecture

```text
User
 |
React Frontend
 |
Agent Persona + Context
 |
OpenAI-Compatible API
 |
Local AI Server
 |
Language Model
```

## API
Chat endpoint:
`http://127.0.0.1:8080/v1/chat/completions`

Health endpoint:
`http://127.0.0.1:8080/health`

## Browser Storage
- af_messages: chat history
- af_memory: user context

Browser localStorage is not encrypted. Do not store secrets or sensitive information there.
