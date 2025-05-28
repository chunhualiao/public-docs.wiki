https://www.alphaxiv.org/abs/2504.01848

PaperBench: Evaluating AI’s Ability to Replicate AI Research, April 2025

The paper "PaperBench: Evaluating AI's Ability to Replicate AI Research" details a benchmark where AI agents are tasked with replicating research papers. The "prompts" used to guide the AI agents in this replication process include the research paper itself, specific system messages for the AI agent's architecture, and detailed task instructions. Here's a breakdown:

1.  **The Research Paper to be Replicated**:
    *   The primary input for the AI agent is the research paper it needs to replicate. This is provided in both PDF and Markdown format, located at `/home/paper` within the agent's environment (as mentioned in Figure 13 of the provided paper).
    *   An `addendum.md` file is also provided, which contains clarifications from the paper's original authors and specifies parts that might be out of scope (Figure 13).

2.  **System Prompts for AI Agents**:
    The paper describes two main agent scaffolding approaches, each with its own system prompt:
    *   **BasicAgent System Prompt (Figure 10, Appendix F.1)**: This prompt (displayed on page 28 of the paper) instructs the agent that it is a helpful agent attempting to solve a task using available functions. Key instructions include:
        *   Using bash and python tools to create the replication.
        *   Actually replicating the paper, not just providing instructions.
        *   Executing single commands per tool use.
        *   Working "BIT BY BIT" and not trying to do everything in one go.
        *   Not stopping until all results are replicated and ensuring `reproduce.sh` can reproduce all metrics, figures, tables, and findings.
        *   Using the paginated file reader tool multiple times to read the entire paper.
    *   **IterativeAgent System Prompt (Figure 11, Appendix F.2)**: This prompt (displayed on page 28) is used for the `IterativeAgent`, which is designed to encourage models to use their full allocated time. It shares similarities with the BasicAgent prompt but is tuned to prompt the model to work in a piecemeal fashion and also includes:
        *   Emphasis on using available time to refine and optimize the solution.
        *   Instruction to create a clean codebase, editing/overwriting files rather than creating new ones when it makes sense.
        *   Specific instruction on handling newlines in code (use the newline character, not `\n`).
    *   **IterativeAgent Continue Message (Figure 12, Appendix F.2)**: If the `IterativeAgent` produces a message with no tool calls, this user message (displayed on page 28) is appended to the message history to prompt further action:
        *   "Now given the previous progress made by the agent, take the next step towards replicating the paper."
        *   Reminds the agent it has a lot of time, to reason about the best next step, use tools to write/execute code, and prioritize important parts of the paper.

3.  **Task Instructions (Figures 13 & 14, Appendix F.3)**:
    These instructions (detailed on pages 29 and 30 of the paper) are fed to the agent (e.g., via a user message for BasicAgent) and outline the specifics of the replication task:
    *   **Overall Task (Figure 13)**:
        *   Replicate core contributions of the paper within the allotted time, making prioritization decisions.
        *   Partial credit is assigned, weighted by importance.
        *   Experiments solely in the appendix are out of scope unless their details are essential for a main-body experiment.
        *   Resources include the paper, `addendum.md`, and potentially a `rubric.json`.
        *   A `blacklist.txt` specifies resources (like the original codebase) that cannot be used.
        *   The submission must be a git repository at `/home/submission/` (max 1GB, source code only) with a `reproduce.sh` script at its root. This script will be run in a fresh Ubuntu 24.04 Docker container with an NVIDIA A10 GPU.
        *   A `README.md` is required to describe the replication attempt.
    *   **Reproduction Script Toy Example & Additional Notes (Figure 14)**:
        *   Provides a toy example of a paper's claim, a `count.py` script, a `reproduce.sh` script, and an explanation of how it would be graded (implementation, execution, result).
        *   Notes on available compute (`${type_of_processor}`), total runtime (`${max_time_in_hours}` hours), total steps (`${max_steps}`), API keys (OpenAI, Anthropic, Gemini, OpenRouter), root access, and a reminder to *actually reproduce the paper* and use all available time unless fully complete.

In essence, the AI agent receives the research paper and addendum as the primary content to work on. The system prompts set the agent's persona and high-level methodology, while the task instructions provide the detailed rules, goals, and constraints for the PaperBench evaluation.