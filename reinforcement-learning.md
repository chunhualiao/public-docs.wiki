https://qwenlm.github.io/blog/gspo/

Reinforcement Learning (RL) has emerged as a pivotal paradigm for scaling language models and enhancing their deep reasoning and problem-solving capabilities. To scale RL, the foremost prerequisite is maintaining stable and robust training dynamics. However, we observe that existing RL algorithms (such as GRPO) exhibit severe instability issues during long training and lead to irreversible model collapse, hindering further performance improvements with increased compute.

To enable successful RL scaling, we propose the Group Sequence Policy Optimization (GSPO) algorithm. Unlike previous RL algorithms, GSPO defines the importance ratio based on sequence likelihood and performs sequence-level clipping, rewarding, and optimization.


Why interesting and important?
* a promising path to super-human intelligience

Learn by doing example projects [[RL:projects]]
* [[reinforcement learning:report]]
* Reinforcement learning with verifiable rewards RLVR
  * [[Absolute Zero 2025]] 

When designing a reinforcement learning (RL) training system, several essential components must be carefully considered to ensure effective learning and performance. Below is a breakdown of the key components:

TD stands for Temporal Difference.
* Temporal Difference learning is a class of reinforcement learning algorithms that learn from the difference in the estimated values of states over time. The "TD error" represents the difference between the updated value estimate (based on the observed reward and the value of the succeeding state) and the previously estimated value.

[[reinforcement learning:suitable problems]]

[[SARSA]]

[[rejection sampling]]
* [[reinforcement learning:policy]]
* [[on-policy vs. off-policy learning]]

### 1. **Environment**
   - **Definition**: The environment is the world in which the agent operates. It defines the rules, dynamics, and interactions between the agent and its surroundings.
   - **Key Considerations**:
     - State representation (e.g., continuous, discrete, or mixed).
     - Action space (e.g., discrete actions, continuous control).
     - Reward function (e.g., sparse, dense, or shaped rewards).
     - Termination conditions (e.g., episode length, success/failure criteria).

---

### 2. **Agent**
   - **Definition**: The agent is the learner or decision-maker that interacts with the environment.
   - **Key Components**:
     - **Policy**: A function that maps states to actions (e.g., deterministic or stochastic).
     - **Value Function**: Estimates the expected cumulative reward from a given state or state-action pair.
     - **Model (optional)**: A representation of the environment's dynamics (used in model-based RL).

---

### 3. **Reward Signal**
   - **Definition**: The reward signal provides feedback to the agent about the success or failure of its actions.
   - **Key Considerations**:
     - Reward shaping to guide learning.
     - Sparse vs. dense rewards (e.g., rewards at every step vs. only at the end of an episode).
     - Avoiding reward hacking (e.g., unintended behaviors that maximize rewards but don't solve the task).

---

### 4. **State and Action Spaces**
   - **State Space**: The set of all possible states the environment can be in.
     - Can be discrete, continuous, or hybrid.
   - **Action Space**: The set of all possible actions the agent can take.
     - Can be discrete (e.g., selecting from a list of actions) or continuous (e.g., controlling a robot arm).

---

### 5. **Exploration vs. Exploitation**
   - **Exploration**: The agent tries new actions to discover their effects and potentially find better strategies.
   - **Exploitation**: The agent uses its current knowledge to maximize rewards.
   - **Balancing Mechanisms**:
     - **Epsilon-greedy**: Randomly explores with probability ε.
     - **Softmax**: Selects actions based on a probability distribution.
     - **Thompson Sampling**: Uses Bayesian methods for exploration.
     - **Intrinsic Motivation**: Encourages exploration through curiosity or novelty.

---

### 6. **Learning Algorithm**
   - **Definition**: The algorithm used to update the agent's policy or value function based on experience.
   - **Types**:
     - **Value-Based Methods**: Learn a value function (e.g., Q-learning, Deep Q-Networks).
     - **Policy-Based Methods**: Directly optimize the policy (e.g., REINFORCE, Policy Gradients).
     - **Actor-Critic Methods**: Combine value-based and policy-based approaches (e.g., A3C, PPO).
     - **Model-Based Methods**: Learn a model of the environment and plan using it (e.g., Dyna-Q).

---

### 7. **Experience Replay (for Off-Policy Methods)**
   - **Definition**: A buffer that stores past experiences (state, action, reward, next state) for training.
   - **Purpose**:
     - Improves sample efficiency by reusing past experiences.
     - Stabilizes training by breaking correlations between consecutive samples.
   - **Variants**:
     - Prioritized Experience Replay: Prioritizes important or rare experiences.

---

### 8. **Neural Networks (for Deep RL)**
   - **Definition**: Used to approximate the policy, value function, or model in high-dimensional or continuous spaces.
   - **Key Considerations**:
     - Architecture design (e.g., feedforward, convolutional, recurrent).
     - Regularization techniques (e.g., dropout, weight decay).
     - Optimization algorithms (e.g., Adam, RMSProp).

---

### 9. **Training Loop**
   - **Steps**:
     1. The agent interacts with the environment to collect experience.
     2. The experience is used to update the agent's policy or value function.
     3. The process repeats until convergence or a stopping criterion is met.
   - **Key Considerations**:
     - Batch size and update frequency.
     - Synchronous vs. asynchronous training (e.g., A3C).

---

### 10. **Evaluation and Monitoring**
   - **Definition**: Assessing the agent's performance during and after training.
   - **Key Components**:
     - Metrics: Cumulative reward, success rate, episode length, etc.
     - Visualization: Learning curves, action distributions, etc.
     - Debugging: Identifying issues like reward hacking, overfitting, or exploration failures.

---

### 11. **Hyperparameters**
   - **Definition**: Parameters that control the learning process but are not learned by the agent.
   - **Examples**:
     - Learning rate.
     - Discount factor (gamma).
     - Exploration rate (epsilon).
     - Batch size.
     - Network architecture (e.g., number of layers, hidden units).

---

### 12. **Simulation and Real-World Considerations**
   - **Simulation**:
     - High-fidelity simulators for training in safe, controlled environments.
     - Transfer learning to adapt from simulation to the real world.
   - **Real-World**:
     - Safety constraints (e.g., avoiding catastrophic actions).
     - Sample efficiency (e.g., minimizing the number of interactions with the real environment).

---

### 13. **Scalability and Parallelization**
   - **Definition**: Techniques to speed up training and handle large-scale problems.
   - **Approaches**:
     - Distributed training (e.g., using multiple workers or GPUs).
     - Asynchronous methods (e.g., A3C, IMPALA).

---

### 14. **Benchmarking and Baselines**
   - **Definition**: Comparing the agent's performance against standard benchmarks or simple baselines.
   - **Purpose**:
     - Ensures the agent is learning effectively.
     - Provides a reference point for improvement.

---

By carefully designing and integrating these components, you can create a robust and efficient reinforcement learning system tailored to your specific problem domain.