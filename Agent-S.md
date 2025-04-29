# Agent S: Overview and Workflow

Agent S is designed as an agentic framework to interact with computer GUIs (Graphical User Interfaces) to perform complex, multi-step tasks, similar to how a human uses a computer. Its core components and workflow are illustrated in Figure 3 (page 4) and described throughout Section 3.

## Goal
- To automate diverse desktop tasks by directly controlling the mouse and keyboard via the GUI.

## Core Strategy
- Experience-Augmented Hierarchical Planning: Breaks down complex tasks into smaller subtasks, and uses both external knowledge and internal past experiences (memory) to figure out how to perform them.

## Main Components and Workflow

### Input
- User task (`Tu`) and initial computer screen observation (`O0`).

### Manager Module
- **Receives the task and observation**.
- **Retrieval**:
  - **External Knowledge**: Performs an Online Web Search (like Perplexica) to get up-to-date instructions (Section 3.1.1).
  - **Internal Experience**: Queries its Narrative Memory (`Mn`) for past similar tasks (Section 3.1.1).
- **Fusion & Planning**:
  - Fuses external (`Kweb`) and internal (`En`) knowledge using an LLM.
  - Subtask Planner generates a sequence of subtasks (`s0, ..., sn`) with associated context (`Csi`) (Section 3.1.1).

### Worker Modules
- Each subtask (`si`) is assigned to a Worker (`wi`) for execution (Section 3.1.2).
- **Retrieval & Reflection**:
  - Queries Episodic Memory (`Me`) for step-by-step past experiences (`Esi`).
  - Uses a Trajectory Reflector (`TRi`) for real-time advice during execution.
- **Action Generation**:
  - Based on past experience (`Esi`), current observation, and reflection, decides next action (`at`) (e.g., click, type) using a Chain-of-Thought process.
- **Subtask Completion**:
  - Executes actions until the subtask is completed, then signals 'DONE' or 'FAIL'.

### Agent-Computer Interface (ACI)
- **Perception**:
  - Captures screenshots and Accessibility Tree (UI structure, locations, OCR-enhanced).
- **Action Execution**:
  - Translates primitive actions into real mouse/keyboard commands.
  - Uses a constrained action space (click, type, scroll) for safety and immediate feedback (Table 5, Appendix A.1).

### Self-Evaluation and Memory Update
- **Episodic Update**:
  - Upon subtask completion, summarizes the strategy (`Rsi`) and updates Episodic Memory (`Me`) (Section 3.1.3, Appendix C.3).
- **Narrative Update**:
  - Upon full task completion, summarizes the entire experience (`Enu`) and updates Narrative Memory (`Mn`) (Section 3.1.3, Appendix C.3).
- **Continual Learning**:
  - Feedback loop enables learning from successes and failures.
  - Initial memory built through self-supervised exploration (Section 3.2, Figure 4).

---

## Essence of Agent S

Agent S operates hierarchically:
- The **Manager** plans high-level subtasks using web knowledge and narrative memory.
- **Workers** execute subtasks using episodic memory and real-time reflection.
- **ACI** bridges decisions to GUI actions.
- **Self-Evaluator** enables continual improvement by memory updates.


# Ablation Studies on Agent S Design Choices

Yes, the authors explicitly studied whether the design choices were necessary through ablation studies, which are presented in Section 4.3 (Ablation Study) and Appendix A.2 & A.3 of the paper.

They systematically removed or modified key components of the Agent S framework to observe the impact on performance using a subset of the OSWorld benchmark (test_sub). Here's a summary of what they investigated and found:

## Learning from Experience Components (Table 2, Figure 6)

- **Web Knowledge**: Removing external web search significantly reduced performance, showing the importance of up-to-date, general knowledge.
- **Narrative Memory**: Removing retrieval of full-task experiences led to a noticeable drop in performance.
- **Episodic Memory**: Removing retrieval of subtask-specific experiences also degraded performance.
- **Removing All Experience**: When all three learning sources (Web, Narrative, Episodic) were removed, the performance dropped drastically, becoming only slightly better than the baseline OSWorld agent. This highlights the critical role of the overall experience-augmented approach.

## Agent-Computer Interface (ACI) (Figure 6, Appendix Table 6)

- They compared the baseline OSWorld agent to Agent S versions with and without the ACI and retrieval components.
- The results show that the ACI significantly enhances performance, particularly when combined with the experiential learning (retrieval) components.
- It demonstrates ACI's effectiveness in improving grounding and enabling better agentic learning compared to the baseline interface.

## Hierarchical Planning (Section 4.3 text, comparing results in Figure 6)

- The study implicitly tested the hierarchical structure by comparing the full Agent S (which includes hierarchy) against a version with ACI and Experiential Learning but without the Manager/Worker hierarchical split (labeled "Agent S (ACI + Retrieval)").
- The full Agent S performed significantly better (26.15% vs 20.00% on test_sub), underscoring the importance of hierarchical planning for breaking down complex, long-horizon tasks, especially when combined with the learned experience components.

## Memory Construction & Update Mechanisms (Figure 7, Appendix Table 7)

- **Self-supervised Exploration**: Removing the initial exploration phase (where the agent builds initial memory) resulted in a major performance drop, indicating the necessity of bootstrapping the memory.
- **Continual Memory Update**: Removing the ability to learn from new tasks during inference (only using the initial exploration memory) also reduced performance, showing the value of ongoing learning.
- **Self-Evaluator**: Replacing the summarized experiences (generated by the Self-Evaluator) with the original full trajectories for memory storage led to lower performance, demonstrating the benefit of using concise, abstracted summaries for learning.

---

## Conclusion

The ablation studies performed by the authors provide strong evidence that the major components of Agent S – the experience-augmented retrieval (Web, Narrative, Episodic), the Agent-Computer Interface, the Hierarchical Planning structure, and the specific memory construction/update mechanisms (Exploration, Continual Update, Self-Evaluation) – are indeed necessary and contribute positively to the framework's overall effectiveness and state-of-the-art performance. The complexity appears justified by the performance gains achieved through these integrated components.