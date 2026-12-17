# API Documentation

## Chat
`POST http://127.0.0.1:8080/v1/chat/completions`

## Health
`GET http://127.0.0.1:8080/health`

## Example request
```json
{
  "model": "qwen",
  "messages": [
    {"role": "user", "content": "Hello"}
  ],
  "temperature": 0.7,
  "max_tokens": 180
}
```

The response must contain:
`choices[0].message.content`

The frontend sends up to 12 recent messages and may include persona instructions, memory and document context.
