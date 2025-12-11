
## Human expert baseline

what would be human expert baseline number for GDPval?

This is a great, insightful question, as it defines the entire context of the GDPval benchmark.

The **GDPval** score is not an absolute score (like a test percentage where 100% is perfect). Instead, it is a **Win Rate** metric measured against a human expert baseline.

Therefore, the human expert baseline number for GDPval is **approximately 50%**.

Here's why:

### 1. The Metric: Head-to-Head Win Rate
* **What it measures:** The GDPval benchmark's headline metric is the percentage of tasks where the AI's deliverable is judged by another domain expert to be **better than or equal to** the human expert's deliverable.
* **The Baseline:** If you were to pit two human experts (of similar, high quality) against each other in a blind comparison, you would expect each to be judged "better than or equal to" the other about **50% of the time**. This establishes the human expert's performance as the center point of the comparison.

### 2. Interpretation of the Scores

| Score | Interpretation |
| :--- | :--- |
| **50%** | **Human Parity:** The model's output quality is indistinguishable from the average human expert on these tasks. |
| **< 50%** | **Sub-Human Expert:** The human expert's work is preferred more often than the model's. |
| **> 50%** | **Super-Human Expert:** The model's work is preferred more often than the human expert's. |

### Conclusion on the 70.9%

The **70.9%** score for GPT-5.2 Thinking is thus **highly significant** because it suggests the model's output is judged to be of equal or higher quality than a real-world human professional **7 out of every 10 times**.

This is well beyond parity and suggests that, in the tasks measured by GDPval, the AI model has demonstrably surpassed the quality level of experienced industry experts.


## SOTA 12/11/2025
<img width="1460" height="865" alt="image" src="https://github.com/user-attachments/assets/7af029d9-b8b4-4b54-8ac7-efa9a45568fc" />

Based on the image provided, the number in the last row is actually **70.9%** (not 70.0%), and it appears to be highly significant for several reasons.

Here is an analysis of why that specific data point stands out:

### 1. Massive Generation-over-Generation Leap
The most striking aspect of the "GDPval" row is the delta between the two OpenAI models.
* **GPT-5.1 Thinking:** Scored **38.8%**
* **GPT-5.2 Thinking:** Scored **70.9%**

This represents an approximate **82% increase** in performance between version 5.1 and 5.2. In the context of AI benchmarks, valid performance gains are usually measured in single-digit percentages. A jump of over 30 percentage points suggests a fundamental breakthrough in capability, likely related to the "Thinking" (reasoning) aspect of the model applied to complex tasks.

### 2. Competitive Dominance
While the other models in the chart are competitive in other areas (for example, Gemini 3 Pro is very close on GPQA Diamond and wins on FrontierMath), the gap in **GDPval** is exceptionally wide:
* **Claude Opus 4.5:** 59.6%
* **Gemini 3 Pro:** 53.5%

GPT-5.2 is beating the nearest competitor by over **11 percentage points**. In high-level benchmarks, a lead this large indicates a distinct "moat" or advantage in that specific domain.

### 3. The Nature of the Benchmark ("Knowledge Work")
The benchmark is labeled **"GDPval (Knowledge work tasks)."**
* **Significance:** This implies the benchmark measures the AI's ability to perform economically valuable work (tasks that contribute to GDP).
* **Threshold of Utility:** A score of 38.8% (GPT-5.1) likely implies the model is helpful but requires heavy human supervision. Crossing the **70% threshold** suggests the model has reached a level of reliability where it can autonomously handle a vast majority of complex knowledge work. This is often viewed as a tipping point for widespread economic adoption.

### Summary
The 70.9% is significant because it represents a **non-linear, exponential improvement** rather than a linear one. It suggests that while previous models struggled with real-world economic tasks (scoring below 40-50%), this specific iteration has potentially "solved" a large portion of them, far outpacing both its predecessor and its competitors.

***

**Would you like me to analyze the trends in the "FrontierMath" row, where the results seem to tell a different story?**