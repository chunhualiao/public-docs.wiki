[[ollama]]

## Generate

```
curl http://localhost:11434/api/generate -d '{
  "model": "gemma3:27b",
  "prompt": "What is the capital of France?",
  "stream": false
}'
```

{"model":"gemma3:27b","created_at":"2025-08-28T23:25:20.616162533Z","response":"The capital of France is **Paris**. \n\nIt's also the country's most populous city! 🇫🇷\n\n\n\n","done":true,"done_reason":"stop","context":[105,2364,107,3689,563,506,5279,529,7001,236881,106,107,105,4368,107,818,5279,529,7001,563,5213,50429,84750,236743,108,1509,236789,236751,992,506,2891,236789,236751,1346,129093,3207,236888,236743,246598,242644,110],"total_duration":1055523618,"load_duration":95781290,"prompt_eval_count":16,"prompt_eval_duration":92355537,"eval_count":27,"eval_duration":866756758}

## Chat

```
curl http://localhost:11434/api/chat -d '{
  "model": "gemma3:27b",
  "messages": [
    {
      "role": "user",
      "content": "What is the capital of France?"
    }
  ],
  "stream": false
}'
```

{"model":"gemma3:27b","created_at":"2025-08-28T23:29:21.260150245Z","message":{"role":"assistant","content":"The capital of France is **Paris**. \n\nIt's also the country's most populous city! 🇫🇷\n\n\n\n"},"done_reason":"stop","done":true,"total_duration":1001581583,"load_duration":98220358,"prompt_eval_count":16,"prompt_eval_duration":56346831,"eval_count":27,"eval_duration":846236455}

### Multiple rounds

```
"messages": [
  {"role": "user", "content": "Hi, I have a question."},
  {"role": "assistant", "content": "Ask away!"},
  {"role": "user", "content": "What is the capital of France?"}
]
```

### with system message

```
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.1",
  "messages": [
    {
      "role": "system",
      "content": "You are a knowledgeable geography expert who provides concise and accurate answers about world capitals."
    },
    {
      "role": "user",
      "content": "What is the capital of Brazil?"
    }
  ],
  "stream": false
}'
```

### combined together

```
"messages": [
  {"role": "system", "content": "You are a geography expert who provides concise and accurate answers about world capitals."},
  {"role": "user", "content": "What is the capital of Brazil?"},
  {"role": "assistant", "content": "The capital of Brazil is Brasília."},
  {"role": "user", "content": "And what about Japan?"}
]
```
