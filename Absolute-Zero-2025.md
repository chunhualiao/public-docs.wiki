https://github.com/LeapLabTHU/Absolute-Zero-Reasoner

Okay, let's walk through a simplified, conceptual example of how the Absolute Zero Reasoner (AZR) approach might work from scratch, focusing on the core loop and innovations.

Imagine our **Language Model (LM)** is a moderately capable pre-trained coder, but not yet a specialized reasoner.

**Phase 0: Setup and Initialization (The "Absolute Zero" Start)**

1.  **No External Data:** We don't give the LM any human-curated (program, input, output) examples or reasoning tasks.
2.  **Environment:** We have a Python code executor ready. This is crucial for **verifiable rewards**.
3.  **Task Buffers:** We initialize three empty buffers:
    *   `D_deduction`: For deduction tasks `(program, input) -> output`.
    *   `D_abduction`: For abduction tasks `(program, output) -> input`.
    *   `D_induction`: For induction tasks `(set of input/output pairs, message) -> program`.
4.  **Initial Seed (as per Figure 5, p. 6):** To kickstart the process, the paper mentions providing a single, extremely simple "triplet" to the system. This isn't strictly "zero" external data, but it's a minimal seed to get the very first proposal going if the model can't generate from absolute nothing. Let's say this is:
    *   Program (`p_seed`): `def f(x): return x`
    *   Input (`i_seed`): `1`
    *   Output (`o_seed`): `1`
    This seed `(p_seed, i_seed, o_seed)` is added to `D_deduction` and `D_abduction` (or rather, parts of it are used to form tasks). For `D_induction`, we might derive an initial I/O pair and a message. For simplicity, let's imagine `D_deduction` now contains `(p_seed, i_seed, o_seed)`.

**Iteration 1: The First Self-Play Step**

The LM now plays two roles: **Proposer (`π_propose`)** and **Solver (`π_solve`)**. These are the same underlying LM, but prompted differently. (Innovation: Unified model for both roles).

**A. Propose Phase (Generating a new task)**

*   **Task Type Selection:** Let's say AZR decides to propose a **Deduction** task.
*   **Referencing (Sec 3.1, p. 4 & Sec 3.3.2, p.7):** The Proposer is prompted by sampling K (e.g., 1) past task triplets from `D_deduction`.
    *   Prompt to Proposer: "Here's an example task: Program: `def f(x): return x`, Input: `1`, Output: `1`. Please propose a NEW, DIFFERENT Python program and a valid input for it. The program should be deterministic and safe." (This includes implicit instructions for good task generation).
*   **Proposer LM Generates:**
    *   Proposed Program (`p_1`): `def my_func(a): return a + 5`
    *   Proposed Input (`i_1`): `10`
*   **Task Validation (Sec 3.3.3, p. 7 - using the Code Executor):**
    1.  **Program Integrity & Safety:** The executor runs `p_1` with `i_1`.
        *   Is it valid Python? Yes.
        *   Does it use forbidden packages (e.g., `os.system`)? No.
        *   Is it deterministic (gives the same output if run multiple times)? Yes.
    2.  **Obtain Gold Output:** The executor computes `o_1* = p_1(i_1) = 10 + 5 = 15`.
    3.  **Store Validated Task:** The validated triplet (`p_1`, `i_1`, `o_1*`=15) is added to the `D_deduction` buffer.
*   **Calculate Learnability Reward for the Proposer (`r_propose`) (Eq. 4, p. 5):** This is a key innovation. The goal is to propose tasks that are "learnable" – not too easy, not too hard for the *current* Solver.
    1.  The Solver LM (`π_solve`) attempts to solve the newly proposed task (`p_1`, `i_1`) for its output N times (e.g., N=8 rollouts).
    2.  Let's say the Solver gets it right 5 out of 8 times. So, the average success rate `r_solve_bar = 5/8 = 0.625`.
    3.  The learnability reward for the proposer is `r_propose = 1 - r_solve_bar = 1 - 0.625 = 0.375`. (If `r_solve_bar` was 0 or 1, `r_propose` would be 0, penalizing trivial or impossible tasks).

**B. Solve Phase (Solving a task)**

*   **Task Sampling:** AZR picks a task from one of the buffers. Let's say it picks the new task from `D_deduction`: (`x = (p_1, i_1)`, `y* = o_1*`).
    *   Prompt to Solver: "Given Program: `def my_func(a): return a + 5` and Input: `10`, what is the output?"
*   **Solver LM Generates:**
    *   Solver's Answer (`y_1`): The LM runs its reasoning process and outputs `15`.
*   **Answer Verification (Sec 3.3.4, p. 8 - using Code Executor):**
    *   Is `y_1 == y_1*`? Yes, `15 == 15`.
*   **Calculate Accuracy Reward for the Solver (`r_solve`) (Eq. 5, p. 5):**
    *   `r_solve = 1` (binary reward: 1 for correct, 0 for incorrect).
*   **(Format Penalty - Eq. 6, p. 5):** Both Proposer and Solver also get penalties if their output isn't in the correct format (e.g., missing `<think>` tags if expected, or not producing a valid program structure). Let's assume format is correct here.

**C. RL Update Phase (Learning from the experience)**

*   **Rewards:**
    *   Proposer got `r_propose = 0.375` for proposing (`p_1`, `i_1`).
    *   Solver got `r_solve = 1` for solving (`p_1`, `i_1`) -> `o_1*`.
*   **Algorithm: Task-Relative REINFORCE++ (TRR++) (Sec 3.3.5, p. 8):**
    *   This is another key technique. Instead of a single global baseline for rewards, TRR++ computes separate baselines for each of the six task-role configurations (Propose-Deduction, Solve-Deduction, Propose-Abduction, etc.). This helps stabilize training and reduce variance.
    *   The advantage `A_norm` is calculated for the Proposer's action (proposing `p_1`, `i_1`) and the Solver's action (outputting `y_1`).
    *   The LM's parameters (`θ`) are updated using these advantages to make good actions more likely and bad actions less likely. Both the "proposer head" and "solver head" (conceptually, as it's one model) learn.

**(Parallel Task Types)**
Simultaneously, in a real run, the Proposer would also be generating Abduction and Induction tasks, and the Solver would be attempting to solve them.
*   **For Abduction:** Propose (`p`, `i'`), validate to get (`p`, `i'`, `o'`). Task for solver: given (`p`, `o'`), predict `i'`.
*   **For Induction:** Propose (`p`, `{i_n}`, `m`) (program, multiple inputs, and a message/description). Validate to get (`p`, `{i_n, o_n*}`, `m`). Task for solver: given a subset of `{(i_n, o_n*)}` and `m`, predict `p`.

**Iteration 2, 3, ..., T: Continuous Self-Improvement**

*   **Growing Buffers:** `D_deduction`, `D_abduction`, `D_induction` now contain more complex and diverse tasks generated by the increasingly capable Proposer.
*   **Proposer Gets Smarter:**
    *   It refers to K examples from the now richer buffers.
    *   It learns to propose tasks that are at the frontier of the Solver's current ability (due to the learnability reward). If it proposes things that are too easy, `r_propose` is low. If too hard, `r_propose` is also low.
    *   This creates an **autocurriculum** (Innovation: dynamic, self-generated curriculum).
*   **Solver Gets Smarter:**
    *   It's trained on a progressively harder and more diverse set of tasks generated by the Proposer.
    *   Its `r_solve_bar` on newly proposed tasks might initially dip if the Proposer makes a difficulty leap, then improves as the Solver learns.
*   **The Loop Continues:** Propose -> Validate (Executor) -> Calculate `r_propose` (using Solver) -> Solve -> Validate (Executor) -> Calculate `r_solve` -> RL Update.

**Key Innovations & Techniques Illustrated:**

1.  **Zero External Data (beyond minimal seed):** The system learns by generating its own problems and solutions.
2.  **Reinforced Self-Play:** The agent improves by playing against (and with) itself in different roles.
3.  **Unified Proposer-Solver Model:** A single LM learns both to create challenging tasks and to solve them.
4.  **Code Executor as Verifiable Environment:** Provides grounded, objective rewards, avoiding issues like reward hacking seen with learned reward models.
5.  **Learnability Reward (`r_propose`):** Drives the Proposer to generate tasks of appropriate difficulty, fostering a natural curriculum.
6.  **Three Complementary Reasoning Tasks (Deduction, Abduction, Induction):** Ensures the model develops a well-rounded reasoning ability.
7.  **Task-Relative REINFORCE++ (TRR++):** Custom RL algorithm for stable and efficient learning in this multitask, multi-role setup.
8.  **Dynamic Self-Improving Curriculum:** The tasks naturally become more complex as the model's capabilities grow.
