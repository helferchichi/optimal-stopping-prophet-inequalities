# Optimal Stopping and Prophet Inequalities

Numerical experiments on i.i.d. prophet inequalities comparing non-anticipating dynamic-programming stopping rules against the prophet's expected maximum $\mathbb{E}[\max_{1 \le i \le n} X_i]$.

| Notebook | Topic | Focus |
| --- | --- | --- |
| [Hill–Kertz bounds and extremal laws](hill_kertz_bounds.ipynb) | Hill & Kertz (1982) | Solves for the finite-horizon multiplicative bounds $a_n$ and additive bounds $b_n$, verifies $a_2 = 4 - 2\sqrt{2}$ and $b_2 = 1/16$, and reconstructs Lemma 2.5 indifference laws (including the $n=10$ extremal distribution achieving $a_{10} \approx 1.301015$). |
| [Correa ODE and concave revenue curves](correa_prophet_inequality.ipynb) | Correa et al. (2017, 2021) | Solves Correa et al.'s blind-offer ODE for the critical constant $\beta^* \approx 1.341489$ ($1/\beta^* \approx 0.745440$), compares it with the finite-$n$ recurrence, and benchmarks DP vs. $\mathbb{E}[\max]$ across concave quantile-revenue curves $R(q)$. |

## Running the notebooks

From the repository root, create a Python environment and launch JupyterLab:

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

Run all cells in order in either notebook. All numerical experiments are deterministic and self-contained (requiring NumPy 2.0 or later, SciPy, and Matplotlib).

## References

- T. P. Hill and R. P. Kertz (1982), *Comparisons of Stop Rule and Supremum Expectations of I.I.D. Random Variables*, *The Annals of Probability* 10(2), 336–345.
- J. Correa, P. Foncea, R. Hoeksma, T. Oosterwijk, and T. Vredeveld (2017), *Posted Price Mechanisms for a Random Stream of Customers*, *Proceedings of the 2017 ACM Conference on Economics and Computation (EC)*; journal version: *Posted Price Mechanisms and Optimal Threshold Strategies for Random Arrivals*, *Mathematics of Operations Research* 46(4), 1452–1478 (2021).
