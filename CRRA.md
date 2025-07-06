3.  **Computes Expected Utility:** Calculates the expected Constant Relative Risk Aversion (CRRA) utility of terminal wealth for each simulated path. This utility function quantifies investor satisfaction with wealth, accounting for risk aversion.

    The CRRA utility function is defined as:

    U(W) = (W^(1-gamma))/(1-gamma)  if gamma != 1
    U(W) = log(W)                   if gamma == 1

    where:
        W = terminal wealth
        gamma = coefficient of relative risk aversion

    Example:
        Let's say an investor has a terminal wealth of $100,000 and a risk aversion coefficient (gamma) of 2.
        The utility would be calculated as:
        U(100000) = (100000^(1-2))/(1-2) = (100000^(-1))/(-1) = 1/100000 = 0.00001