[[AI software engineer]]

How does this paper address [[ai software engineer:challenge]]?

## Challenges

This paper presents **AutoCodeRover, a system that combines Large Language Models (LLMs) with code search capabilities to automatically resolve GitHub issues and achieve autonomous program improvement**. This addresses the challenge of moving beyond just automated coding to encompass software maintenance (e.g., bug fixing) and evolution (e.g., feature additions). Automating the resolution of real-life software issues is challenging for several reasons:

* **Handling ambiguous natural language requirements in issue descriptions.**
* **The need to automatically repair generated code for trustworthiness.**
* **The large amount of time developers spend manually fixing bugs.**
* **Resolving issues in mature, large code repositories based solely on issue descriptions.**
* **Reasoning about bug locations across multiple files, analyzing the root cause, proposing fixing strategies, and writing patches that pass all tests.**

The paper aims to demonstrate that by **combining LLMs with code search techniques that mimic human developers' processes**, AutoCodeRover can effectively and efficiently resolve real-life GitHub issues, making a significant step towards autonomous software engineering. 

## Solutions

<html><head></head><body><p>The paper identifies several key challenges in achieving autonomous program improvement and proposes solutions within the AutoCodeRover framework to address them. Here's a table summarizing the challenges and AutoCodeRover's corresponding solutions:</p>

Challenge | Solution
-- | --
Handling ambiguous natural language requirements | Context Retrieval Stage: Employs an LLM agent to navigate the codebase using a set of context retrieval APIs (Table 1). It identifies keywords and code snippets as "hints" in the issue description to retrieve relevant code context (classes, methods, files).
Automating code repair for trustworthiness | Patch Generation Stage: Uses a separate LLM agent to analyze the collected code context, identify buggy locations, and generate patches. Integrates a retry-loop with linting to ensure patch format and syntax.  Optionally uses test suites for patch validation.
Reducing time spent on manual bug fixing | Efficient Context Retrieval: The stratified context search strategy and code search APIs enable the LLM agent to quickly pinpoint potentially buggy locations, reducing the search space and time.
Resolving issues in mature, large codebases | Code Search Capabilities: AutoCodeRover leverages the codebase's structure (classes, methods, files) to guide its search, improving efficiency and scalability compared to treating the codebase as a mere collection of files.
Difficulty in reasoning about bug locations, root cause analysis, and patch writing | Combining LLMs with Code Search: AutoCodeRover combines the reasoning and code generation abilities of LLMs with code search techniques that resemble human developers' processes, enabling it to analyze issue descriptions, navigate the codebase, and generate patches.


<p>Furthermore, the paper explores augmenting AutoCodeRover with program analysis techniques like Spectrum-based Fault Localization (SBFL) when test suites are available.  SBFL helps reveal relevant methods not explicitly mentioned in the issue description, further enhancing the context retrieval process and potentially leading to higher repair efficacy.</p></body></html>