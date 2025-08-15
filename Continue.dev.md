[[Cline vs. Continue.dev]]

Continue.dev is approved for our use (so long as you follow the configuration guide):
 
https://myconfluence.llnl.gov/pages/viewpage.action?pageId=606047341&spaceKey=BOWTIE&title=Continue%2BVS%2BCode%2BExtension

```
models:
  - name: LivAI claude-sonnet-3.7
    provider: Anthropic
    model: claude-sonnet-3.7    
    apiKey: ${{ secrets.LIVAI_API_KEY }}
    apiBase: "https://livai-api.llnl.gov/v1"
    roles:
      - chat
      - edit
      - apply
    capabilities:
      - tool_use
      - image_input
```