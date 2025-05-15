[[AlphaEvolve]]

evolves its own instructions to LLMs.


Certainly. Let’s walk through **how meta-prompting works in AlphaEvolve**, using a **concrete example** in the context of optimizing an image classification model written in JAX (as shown in Figure 3 of the paper).

---

## 🧩 What Is Meta-Prompting?

**Meta-prompting** in AlphaEvolve means:

> Evolving not just solutions (like code), but also the *prompts* that are used to generate those solutions.

In other words, AlphaEvolve learns to improve the way it asks LLMs for code changes, just as it evolves the code itself.

---

## 🧪 Concrete Example: Evolving a CNN in JAX

Let's say a user is trying to improve a **ConvNet architecture** for image classification. The user has:

* An initial ConvNet using 3 ResNet blocks
* An `evaluate` function scoring accuracy and log loss
* Evolution blocks in code marked with `# EVOLVE-BLOCK-START` / `# EVOLVE-BLOCK-END`

---

### 🔁 Step-by-Step: How Meta-Prompting Works

---

### **Step 1: AlphaEvolve builds a prompt template**

The base prompt to the LLM might look like:

```
Act as an expert software developer. Your task is to iteratively improve the provided codebase.

Here is the current program (accuracy: 0.862, log-loss: 0.387):

class ConvNet(hk.Module):
    def __init__(...):
        self._block1 = ResNetBlock(...)
        self._block2 = ResNetBlock(...)
        self._block3 = ResNetBlock(...)
    ...

Suggest a modification that improves performance.

Use the following diff format:
<<<<<<< SEARCH
(original code)
=======
(modified code)
>>>>>>> REPLACE
```

---

### **Step 2: AlphaEvolve uses an LLM to generate this prompt**

AlphaEvolve asks *another LLM* (or another call to the same model) to generate or improve the prompt template above. For example:

> “Write a prompt for a coding LLM that will help it generate a better version of the current ConvNet architecture to improve accuracy and reduce overfitting.”

The LLM might output:

```
As a deep learning optimization expert, your goal is to enhance model generalization and learning dynamics. Consider adding layers, changing activation functions, modifying optimizer settings, or tuning regularization techniques. Reflect on recent successful architectures like EfficientNet or DenseNet.

Use diff format. Ensure changes are consistent.
```

This becomes the **meta-prompt**, used in future iterations.

---

### **Step 3: Store and evolve meta-prompts**

AlphaEvolve keeps a **meta-prompt database**, just like it stores programs.

Each time a new meta-prompt leads to a **better solution**, it gets **scored** and stored. Over time, AlphaEvolve learns *which types of prompts help the LLM generate better diffs*.

---

### **Step 4: Use meta-prompts in main loop**

Now, when AlphaEvolve is generating new solutions, it can:

* Select a high-performing meta-prompt from the database
* Combine it with context (previous programs, scores, code blocks)
* Use this composite prompt to query the LLM for new diffs

---

### **Example of an Evolved Prompt (vs. Initial)**

| Prompt Type        | Prompt Snippet                                                                                                                                                                                             |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Initial**        | “Act as an expert software developer. Improve the code below.”                                                                                                                                             |
| **Evolved Prompt** | “You are optimizing a CNN for CIFAR-10. Consider adding dropout, using GELU instead of ReLU, and switching to AdamW with weight decay. Target improvements in top-1 accuracy and stability over 5 epochs.” |

---

### **Step 5: Co-Evolution of Prompts and Programs**

This creates a **feedback loop**:

1. Better meta-prompts → better code modifications
2. Better code modifications → higher evaluation scores
3. Higher scores → better feedback on which meta-prompts are effective

Over time, AlphaEvolve **co-evolves** both the solutions and the strategies for producing them.

---

## 🧠 Why Meta-Prompting Matters

* It reduces reliance on human-crafted prompts.
* It adapts to **task-specific best practices**, e.g., tuning CNNs vs. optimizing hardware circuits.
* It leverages the LLM’s own reasoning ability to *bootstrap better instructions*.

This is like having a researcher who not only proposes ideas—but also **learns how to ask better questions over time**.

---

Would you like to see how the meta-prompt evolution database might be structured or how it compares in ablation studies?
