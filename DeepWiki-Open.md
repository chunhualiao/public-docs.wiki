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

## Outputs

| DeepWiki Mermaid Diagram Type         | SysML Diagram Type             | Description                                                                 |
|---------------------------------------|--------------------------------|-----------------------------------------------------------------------------|
| `graph TD` (top-down graph)           | Block Definition Diagram (BDD) | Used for component relationships and architecture in DeepWiki; maps to SysML's BDD which shows system structure and hierarchies |
| `sequenceDiagram`                     | Sequence Diagram               | Both represent interactions between components over time, showing message flows |
| `classDiagram`                        | Block Definition Diagram (BDD) | DeepWiki uses this for class hierarchies; maps to SysML's BDD which can show class structures |
| `stateDiagram`                        | State Machine Diagram          | Both represent state transitions and system behavior                         |
| Data flow diagrams (`graph TD`)       | Internal Block Diagram (IBD)   | DeepWiki uses top-down graphs for data flow; maps to SysML's IBD which shows internal structure and flows |
| Process workflows (`graph TD`)        | Activity Diagram               | DeepWiki uses top-down graphs for workflows; maps to SysML's Activity Diagram which shows processes |


The mapping isn't one-to-one because SysML has more specialized diagram types than Mermaid, but the core concepts align. DeepWiki uses Mermaid's more general-purpose diagram types to represent similar concepts as SysML's specialized diagrams.

## Inputs

DeepWiki-open does scan all folders and files in a repository, but it employs several strategies to make this process efficient and manageable. 

The system prioritizes code files, excludes common large directories, filters out extremely large files, and implements caching to avoid unnecessary rescanning. For very large repositories, the documentation suggests starting with smaller repositories first.

| Prompt Type                      | Purpose                                               | Location                      | Key Components                                                     |
|----------------------------------|-------------------------------------------------------|-------------------------------|--------------------------------------------------------------------|
| Wiki Structure Generation        | Determines the overall wiki structure based on repository analysis | `src/app/page.tsx:386-442`   | Repository file tree, README content, XML output format            |
| Page Content Generation          | Creates detailed content for each wiki page           | `src/app/page.tsx:244-299`   | File paths, markdown formatting, diagram instructions              |
| System Prompt (Backend)         | Sets the tone and guidelines for AI responses         | `api/api.py:140-176`         | Role definition, formatting guidelines, style instructions         |
| RAG System Prompt               | Guides the RAG system for context-aware responses     | `api/rag.py:53-76`           | Language detection, markdown formatting rules                      |
| Mermaid Diagram Error Correction| Fixes broken Mermaid diagrams                         | `src/app/page.tsx:90-97`     | Error message, original chart, correction instructions             |
| RAG Template                    | Structures the context for retrieval-augmented generation | `api/rag.py:79-105`       | System prompt, conversation history, context, user prompt          |