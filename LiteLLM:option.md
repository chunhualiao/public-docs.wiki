LiteLLM provides an **OpenAI-compatible API server** (often called the LiteLLM Proxy) that acts as a unified gateway to over 100 LLM providers (OpenAI, Azure, Anthropic, Cohere, Ollama, Hugging Face, Bedrock, Vertex AI, etc.). The exposed hyperparameters/options fall into two categories:

1. **Per-request options** — Passed in the `/chat/completions`, `/completions`, or `/embeddings` request body (exactly like the OpenAI API).
2. **Per-model defaults** — Set in the proxy's `config.yaml` under `litellm_params` for each model (or globally via provider configs).

### Per-Request Hyperparameters (OpenAI-Compatible)
LiteLLM accepts **all standard OpenAI Chat Completion parameters** and intelligently maps or passes them to the underlying provider. If a parameter is not supported by the target model/provider, it can be automatically dropped (enable `drop_params: true` in config or per-call).

| Parameter                | Type              | Description                                                                 | Supported by All Models? |
|--------------------------|-------------------|-----------------------------------------------------------------------------|--------------------------|
| `temperature`            | float (0-2)       | Controls randomness (higher = more creative)                                | Yes (most providers)     |
| `top_p`                  | float (0-1)       | Nucleus sampling                                                            | Yes                      |
| `top_k`                  | int               | Top-K sampling (used by Anthropic, Cohere, Ollama, etc.)                    | Provider-specific        |
| `max_tokens` / `max_completion_tokens` | int        | Maximum tokens to generate                                                  | Yes                      |
| `stop`                   | str/array         | Stop sequences                                                              | Yes                      |
| `presence_penalty`       | float (-2 to 2)   | Penalize new tokens that already appeared                                   | Mostly OpenAI-like       |
| `frequency_penalty`      | float (-2 to 2)   | Penalize tokens based on frequency in text so far                           | Mostly OpenAI-like       |
| `logit_bias`             | dict              | Modify likelihood of specific tokens                                        | OpenAI, Azure, some others |
| `seed`                   | int               | For reproducible outputs                                                    | OpenAI, Azure, Cohere    |
| `tools` / `functions`    | array             | Function calling / tool use                                                 | Varies widely            |
| `tool_choice` / `function_call` | str/object | Force tool use                                                              | Varies                   |
| `response_format`        | object            | e.g., `{ "type": "json_object" }`                                           | OpenAI, Gemini, some others |
| `n`                      | int               | Number of completions                                                       | Mostly OpenAI-like       |
| `stream`                 | bool              | Streaming response                                                          | Yes                      |
| `extra_headers`          | dict              | Custom headers sent to provider                                             | Yes                      |
| `metadata` / `user`      | str/dict          | Tracking / end-user identifier                                              | Yes (LiteLLM internal)   |

You can also pass **any provider-specific parameter** directly in the request body — LiteLLM will forward it unchanged to the target provider (e.g., `top_k` for Claude, `num_predict` for Ollama, `keep_alive` for Ollama, `repetition_penalty` for many open-source models).

**Example request (curl):**
```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-1234" \
  -d '{
    "model": "ollama/llama3.1",
    "messages": [{"role": "user", "content": "Hello"}],
    "temperature": 0.1,
    "num_predict": 512,
    "repeat_penalty": 1.15,
    "top_k": 40
  }'
```

### Per-Model Default Hyperparameters (in config.yaml)
In the proxy config you can set defaults under `litellm_params` for each model entry:

```yaml
model_list:
  - model_name: my-llama3
    litellm_params:
      model: ollama/llama3.1
      api_base: http://host.docker.internal:11434
      temperature: 0.7
      max_tokens: 8192
      top_p: 0.95
      repeat_penalty: 1.1
      num_predict: -1
      keep_alive: "30m"      # Ollama-specific
```

These act as defaults but can be overridden per-request.

### Are They Model-Specific?
**Yes, very much so**:

- LiteLLM tries to accept everything and map it where possible (e.g., `max_tokens` → `max_new_tokens` for Hugging Face, `num_predict` for Ollama).
- If a parameter has no equivalent, it is either ignored or (with `drop_params: true`) stripped before sending to the provider.
- Some parameters only work on certain backends (e.g., `logit_bias` only on OpenAI/Azure, `mirostat` only on llama.cpp-based servers like Ollama/vLLM).
- You can see exactly which parameters are supported for a given model on your proxy by calling `/v1/model/info` or using the CLI `litellm --model <model> --debug`.

In short: LiteLLM gives you the **full OpenAI parameter set + any extra provider-specific params**, and intelligently routes/drops them based on the selected model. This makes it extremely flexible compared to running Ollama directly. For the absolute latest list, check the official docs at https://docs.litellm.ai/docs/completion/input and the provider-specific pages.