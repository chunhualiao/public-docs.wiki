Applied to refactor my own code
* 


Best model so far
* Gemini-2.0-pro-exp-02-05

Avoid
* gemini-2.0-flash-001: often copy entire code again to the top, horrible!
* llama 3.3 70b instruct -q8: does not follow instructions at all

https://www.reddit.com/r/CLine/comments/1ig6yvs/local_ollama_models_with_tool_use/

I'm also trying to find a good model for local use in Cline. I'm having some luck running "mistral-small-24b-instruct-2501" on my M3 Macbook Pro with 36gb or RAM. I'm running it through LM Studio but Ollama should work fine as well. I expected to this the 32k max content length, but so far I haven't. I'm running some simple tests though, asking it to generate various apps. It's doing ok, better than most other local models.

The other model I've have some luck with is "qwen2.5-7b-instruct-1m". Look into enabling Flash Attention, as it will reduce the amount of memory required to load the models, for example when increasing the context length on the qwen model.

I've also personally not had great luck with the R1 model variants with Cline.