Reflexion: Language Agents with Verbal Reinforcement Learning, 2023

The paper "Reflexion: Language Agents with Verbal Reinforcement Learning" introduces a novel framework for reinforcing language agents through linguistic feedback rather than traditional weight updates[1][3]. Key aspects of the Reflexion framework include:

1. Verbal Reinforcement: Agents reflect on task feedback signals verbally and maintain their reflective text in an episodic memory buffer[1][3].

2. Flexibility: Reflexion can incorporate various types of feedback (scalar values or free-form language) from different sources (external or internally simulated)[3][5].

3. Performance Improvements: The approach achieves significant improvements over baseline agents across diverse tasks, including sequential decision-making, coding, and language reasoning[3][5].

4. Coding Benchmark: Reflexion achieved a 91% pass@1 accuracy on the HumanEval coding benchmark, surpassing the previous state-of-the-art GPT-4's 80% accuracy[3][5].

5. Model Components: The framework utilizes three distinct models: an Actor (Ma) for generating text and actions, an Evaluator (Me) for scoring outputs, and a Self-Reflection model (Msr) for generating verbal reinforcement cues[3].

6. Learning Process: Reflexion converts binary or scalar feedback from the environment into verbal feedback, which is then used as additional context for the language model agent in subsequent episodes[3].

7. Interpretability: The approach provides a more interpretable and explicit form of episodic memory compared to traditional reinforcement learning methods[4].

The authors conducted ablation and analysis studies to provide insights into how different feedback signals, incorporation methods, and agent types affect performance[3][5].

Citations:
* [1] https://typeset.io/papers/reflexion-language-agents-with-verbal-reinforcement-learning-242t789l
* [2] https://www.youtube.com/watch?v=LxBDh5YouGc
* [3] https://openreview.net/pdf?id=vAElhFcKW6
* [4] https://www.promptingguide.ai/techniques/reflexion
* [5] https://arxiv.org/pdf/2303.11366.pdf
* [6] https://openreview.net/forum?id=vAElhFcKW6
* [7] https://arxiv.org/abs/2303.11366
* [8] https://dl.acm.org/doi/10.5555/3666122.3666499