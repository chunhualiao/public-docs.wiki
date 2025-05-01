https://github.com/AsyncFuncAI/deepwiki-open
* use DeepWiki to understand DeepWiki-Open https://deepwiki.com/AsyncFuncAI/deepwiki-open
  * https://deepwiki.com/search/how-does-deepwikiopen-generate_4f0ccbb6-729d-43d9-9ee5-0f86605b9745

When generating content for a wiki page, DeepWiki includes specific instructions in its prompt to the AI model to create Mermaid diagrams: page.tsx:255-262

These instructions explicitly ask the AI to include Mermaid diagrams to visualize:
* Component relationships
* Data flow
* Architecture
* Processes or workflows
* Class hierarchies
* State transitions
The system provides detailed formatting guidelines to ensure the diagrams are properly structured: page.tsx:263-271

Importantly, DeepWiki instructs the AI to create vertically-oriented diagrams using "graph TD" (top-down) format to ensure better readability: page.tsx:264-267

The system even provides a template example of how the Mermaid diagram should be formatted: page.tsx:273-284