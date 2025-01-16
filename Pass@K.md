The **Pass@K** metric is commonly used to evaluate the performance of code generation models. It measures the probability that a correct solution appears within the top \( K \) generated outputs for a given task. Here's a detailed breakdown:

### What Pass@K Represents
- When a model is tasked with generating solutions (e.g., writing code to solve a programming problem), it may generate multiple outputs. 
- Pass@K indicates the proportion of problems for which at least one of the \( K \) generated outputs is correct.

For example:
- Pass@1 measures whether the top solution is correct.
- Pass@5 measures whether any of the top 5 solutions is correct.
- Pass@10 measures whether any of the top 10 solutions is correct.

### Formula
If a model generates \( n \) solutions per problem and we test \( m \) problems, Pass@K is calculated as:

\[
\text{Pass@K} = \frac{\text{Number of problems with a correct solution in top } K}{\text{Total number of problems tested}}
\]

### Importance of Pass@K
1. **Reliability**: Higher Pass@K means the model is more likely to produce a correct solution within \( K \) attempts.
2. **Practicality**: In real-world scenarios, users often try multiple solutions, and Pass@K evaluates the likelihood of finding a correct one within \( K \) tries.
3. **Evaluation of Models**: It is particularly useful for ranking models and understanding their performance across varying levels of output breadth.

### Example
Suppose a model is tested on 100 programming tasks with \( K = 5 \), and for 85 of these tasks, at least one of the top 5 generated outputs is correct. The Pass@5 metric would be:


$\text{Pass@5} = \frac{85}{100} = 0.85 \text{ (or 85%)}$

This means that 85% of the time, the model can generate a correct solution within its top 5 attempts.

### Contexts Where Pass@K is Used
- Code generation (e.g., in models like OpenAI Codex or GPT for programming tasks).
- Problem-solving models, such as those applied in competitive programming.
- Evaluating multi-output generation tasks where correctness is binary (pass/fail). 

In summary, Pass@K provides a practical measure of a model's ability to solve tasks effectively, considering multiple tries.