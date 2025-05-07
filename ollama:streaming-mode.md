[[ollama]]

Streaming mode in the Ollama API context refers to how the generated text is delivered from the language model to your application. Let me explain the key aspects of this approach:

## What is Streaming Mode?

When using streaming mode with the Ollama API (`"stream": true` in your request), the API:

1. Returns the generated text token-by-token as they're produced by the model
2. Sends each token as a separate JSON object in a continuous HTTP response stream
3. Allows your application to process and display tokens as they arrive, rather than waiting for the full response

## How Streaming Works in the Script

In the Python script I provided, streaming mode works this way:

```python
response = requests.post(url, headers=headers, json=payload, stream=True)
            
for line in response.iter_lines():
    if line:
        data = json.loads(line)
        if "response" in data:
            token_count += 1
        if data.get("done", False):
            total_time = time.time() - start_time
            results.append((token_count, total_time))
            break
```

Each line from `response.iter_lines()` contains a JSON object that looks something like:
```json
{"model":"llama2","created_at":"2025-05-07T12:34:56.789Z","response":" the","done":false}
```

The script:
- Processes each JSON object as it arrives
- Counts each object containing a "response" field as one token
- Stops when it receives an object with `"done": true`

## Advantages of Streaming

1. **Real-time experience**: Users see text appear progressively, similar to watching someone type
2. **Accurate token counting**: Each chunk from the stream represents a token, allowing precise measurement
3. **Faster perceived response time**: Users see initial output immediately instead of waiting for the complete response
4. **Ability to interrupt generation**: Since you're processing the response incrementally, you can stop generation early
5. **More accurate timing measurements**: You can measure exactly when each token arrives

## Non-Streaming Alternative

In non-streaming mode (`"stream": false`), the API:
1. Waits until the model completes the entire response
2. Returns the full text all at once in a single JSON response
3. Provides less visibility into the token-by-token generation process

This makes token counting and timing less precise in the script, which is why it uses an approximation based on word count.

Streaming mode is generally preferred for performance measurement as it gives you direct access to the token stream, allowing for more accurate metrics about real-time model performance.