Here’s a step-by-step, intuition-first look at what “**expected CRRA utility of terminal wealth for each simulated path**” really means and why people bother to compute it.

---

## 1. Why utility instead of just dollars?

* **Raw wealth (or return) treats every extra dollar the same.**
* **Most humans don’t.** The first \$100 000 feels more valuable than the *next* \$100 000, and a \$100 000 *loss* feels worse than the same-size gain feels good.
* Utility functions translate “dollar world” into “happiness / satisfaction world,” capturing this diminishing-marginal-value and loss-aversion behavior.

---

## 2. What CRRA utility looks like

The **Constant Relative Risk Aversion (CRRA)** family is popular because it:

* has a single parameter, $\gamma$ (“gamma”), that dials **risk aversion**:

  * $\gamma = 1$  →  $U(W)=\ln W$ (log utility)
  * $\gamma = 2$  →  square-root-shaped curve
  * Higher $\gamma$  →  steeper dislike of volatility
* is *scale-invariant*—doubling all wealth outcomes doesn’t change the investor’s choices, which fits many real-world decisions.

Mathematically

$$
U(W)=
\begin{cases}
\dfrac{W^{1-\gamma}}{1-\gamma}, & \gamma \neq 1 \\[6pt]
\ln W, & \gamma = 1
\end{cases}
$$

---

## 3. Where “simulated paths” come in

When you back-test or Monte-Carlo-simulate an investment strategy, you generate **many possible future histories** (paths). Each path ends in a different *terminal wealth* $W_i$.

| Path (i) | terminal wealth $W_i$ |
| -------- | --------------------- |
| 1        | \$90 000              |
| 2        | \$110 000             |
| …        | …                     |
| N        | \$160 000             |

---

## 4. Step-by-step calculation

1. **Compute utility for each path**
   $U_i = U(W_i)$

2. **Average them** (a simple, equally weighted mean if paths are simulated with equal probability)

   $$
   \text{Expected utility} = \frac{1}{N}\sum_{i=1}^{N} U_i
   $$

   That single number summarizes, in *utility space*, both the *average outcome* and the *dispersion* of outcomes your strategy produces.

3. **(Optional but common) Translate back into dollars—certainty equivalent**
   Solve for the sure amount $CE$ that gives the same utility:

   $U(CE) = \text{Expected utility}$

   If $CE$ is much lower than the average terminal wealth, the strategy is “too risky” for someone with risk-aversion $\gamma$.

---

### Concrete mini-example

Assume **three** equiprobable paths:

| Path | $W_i$     | Utility when $\gamma = 2$                                |
| ---- | --------- | -------------------------------------------------------- |
| A    | \$80 000  | $U = \tfrac{80{,}000^{\,-1}}{-1}=1/80{,}000 = 0.0000125$ |
| B    | \$100 000 | $U = 1/100{,}000 = 0.00001$                              |
| C    | \$140 000 | $U = 1/140{,}000 = 0.00000714$                           |

Expected utility
$= (0.0000125+0.00001+0.00000714)/3 ≈ 0.00000988$

Certainty equivalent when $\gamma = 2$:
$$CE = 1 / (0.00000988) ≈ \$101 200$$

Even though the **average wealth** of the three paths is \$106 667, a risk-averse investor with $\gamma = 2$ would be *indifferent* between facing that risky distribution and simply receiving a sure \$101 200.

---

## 5. What it tells you in practice

* **Compare strategies:** Higher expected utility (for the *same* $\gamma$) → better for that investor.
* **Tune risk exposure:** Vary allocation until expected utility stops rising, rather than maximising raw return.
* **Stress-test risk aversion:** Check results for several $\gamma$ values (e.g., 1, 3, 5) to see how sensitive your conclusions are.

---

### Key takeaways

* Expected CRRA utility is just “take every simulated outcome, score it with a risk-adjusted happiness ruler, then average.”
* It rewards *higher average wealth* **and** penalises *dispersion* in one coherent metric.
* Converting the result back to a certainty equivalent makes the abstract utility number feel like dollars again.

*(All formulas assume positive wealth; if paths can hit zero or negative values, you’d clip those or use another utility form to keep the math well-defined.)*
