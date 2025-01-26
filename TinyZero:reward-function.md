[[TinyZero]]

docs/preparation/reward_function.rst

- Implemented through the `RewardManager` class.
- Supports multiple reward types:
  - **Rule-based rewards** (e.g., GSM8K math problem scoring).
  - **Model-based rewards** (using a separate reward model).
  - **KL penalties** to prevent too much deviation from the reference policy.
- Rewards can be computed at **token-level** or **sequence-level**.

