# Exact-Catalysis-Remote-Wigner-Negativity-No-Go

Code for the paper

**Exact Single-Round Catalysis Cannot Overcome the Gaussian-Steering Barrier for Remote Wigner Negativity**
Sudip Chakrabarty, S. N. Bose National Centre for Basic Sciences, Kolkata, India.

## What the paper is about

Alice and Bob share a Gaussian state. Bob measures his mode and tells Alice the outcome, and Alice may then apply only Gaussian operations. Can Bob make Alice's mode Wigner negative in this way? This works only if the shared state is steerable from Alice to Bob. The paper turns this into a quantitative statement. It introduces the steered negativity, the integrated trace norm of an operator-valued Wigner function. It proves that this quantity cannot increase under the allowed operations and that it is a closed-form function of the Gaussian steerability. Together these give a budget on the average Wigner negativity that Bob can herald. Copies, ancillas and positive auxiliary states cannot beat this budget. Neither can a catalyst, even a Wigner-negative or steerable one, as long as it is returned exactly in a single round.

## Contents

| File | Description |
|---|---|
| `remote_negativity_catalysis_numerics.ipynb` | Reproduces every number of the Letter and its Supplemental Material and generates Fig. 1 |
| `fig_budget.pdf` | Fig. 1 of the Letter, as produced by the notebook |
| `requirements.txt` | Python packages needed to run the notebook |

All outputs, including the figure, are saved in the notebook, so the results can be read on GitHub without running it.

## What the notebook computes

1. Helper functions for the operator-valued Wigner function of a lossy two-mode squeezed vacuum in the Fock basis
2. The steered negativity, Eqs. (8), (16) and (19), compared with direct numerical integration, with a convergence study
3. A check of the Fock expansion of the Gaussian operator used in SM C
4. The negativity heralded by photon counting, Eq. (14), with a convergence study
5. The operator Sigma_B and the bounds of Eqs. (12), (13) and (15)
6. The logarithmic bound of Eq. (18)
7. Figure 1, both panels
8. The lossy single photon, Eq. (22), and the beam-splitter example
9. The approximate-return (embezzling) example of Remark 2
10. A summary of all numbers quoted in the Letter

## Numerical settings

The steered negativity is evaluated with a Fock cutoff of 40 photons per mode and a radial trapezoid rule on |alpha| <= 6 with step 2.5e-3. It agrees with the closed form of Eq. (19) to within 3e-6. Photon counting keeps outcomes up to 60 photons and uses a radial grid on |alpha| <= 7 with step 3.5e-4, and it is converged to better than 1e-7. At squeezing r = 0.5 without loss, the budget is N - 1 = 0.543080635, and photon counting heralds an average excess negativity of 0.1077763. The procedure is described in Sec. F of the Supplemental Material.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook remote_negativity_catalysis_numerics.ipynb
```

The notebook needs only Python 3 with numpy, scipy and matplotlib, and it runs in about two minutes on a laptop.

## Citation

If you use this code, please cite the paper above.
