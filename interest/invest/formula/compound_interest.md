# Compound Interest

| Metadata      | Value                      |
| ------------- | -------------------------- |
| Author        | Lyzander Marciano Andrylie |
| Creation Date | Nov 29, 2026               |
| Last Updated  | Dec 13, 2026               |

## References

- [1_basic_pasar_modal.md](../saham/stockbit-academy/1_basic_pasar_modal/1_basic_pasar_modal.md): Compounding interest (snowball effect) and the Rule of 72 in personal investing

## Description

Compound interest reinvests earned interest back into the principal so growth accelerates exponentially over time, governed by $A = P\left(1 + \frac{r}{n}\right)^{nt}$ for discrete compounding and $A = Pe^{rt}$ for continuous compounding.

## Concepts

### 1. Discrete compounding grows principal exponentially per period

Each compounding period adds interest to both the initial principal and previously accumulated interest:

$$
A = P\left(1 + \frac{r}{n}\right)^{nt}
$$

- **$A$**: Final amount (principal plus accumulated interest).
- **$P$**: Principal (initial investment or loan amount).
- **$r$**: Annual interest rate as a decimal (e.g., `5%` = `0.05`).
- **$n$**: Compounding frequency per year (`1` annually, `4` quarterly, `12` monthly, `365` daily).
- **$t$**: Time in years.
- **Compound interest earned ($I$)**: Total profit excluding principal, given by:

$$
I = A - P
$$

### 2. Continuous compounding is the limit as compounding frequency approaches infinity

Taking $n \to \infty$ yields the upper bound of compounding growth using Euler's number ($e$):

$$
A = Pe^{rt}, \quad e = \lim_{m \to \infty} \left(1 + \frac{1}{m}\right)^m \approx 2.71828
$$

- **Derivation**: Substitute $m = \frac{n}{r}$ (so $n = mr$ and $m \to \infty$ as $n \to \infty$):

$$
A = \lim_{n \to \infty} P\left(1 + \frac{r}{n}\right)^{nt} = P \lim_{m \to \infty} \left[\left(1 + \frac{1}{m}\right)^m\right]^{rt} = Pe^{rt}
$$

![Growth of $1,000 at 5% annual rate comparing simple, discrete, and continuous compounding](./attachments/compound_interest_growth.png)

### 3. The Rule of 70 and Rule of 72 estimate doubling time mentally

Both rules approximate the number of years ($t$) needed to double an investment ($A = 2P$) at a fixed annual interest rate $r$:

| Rule           | Formula                                  | Derivation Basis                                                                                                                                    | Best Use Case                                                                                     | Worked Example                                                                                                        |
| :------------- | :--------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------------------------------------------------- |
| **Rule of 70** | $t \approx \dfrac{70}{r\text{ (in \%)}}$ | Continuous compounding: $e^{rt} = 2 \implies rt = \ln(2) \approx 0.693 \implies t \approx \dfrac{69.3}{r\text{ (in \%)}}$                           | Continuous compounding or low interest rates                                                      | At **7%**, money doubles in $\approx 70 / 7 = 10$ years                                                               |
| **Rule of 72** | $t \approx \dfrac{72}{r\text{ (in \%)}}$ | Annual compounding: $(1 + r)^t = 2 \implies t = \dfrac{\ln(2)}{\ln(1 + r)}$; since $\ln(1 + r) < r$, doubling takes slightly longer than $69.3 / r$ | Typical annual compounding rates (**6%–10%**); `72` is evenly divisible by `2, 3, 4, 6, 8, 9, 12` | At **8%** annually, money doubles in $\approx 72 / 8 = 9$ years (exact: $\dfrac{\ln 2}{\ln 1.08} \approx 9.01$ years) |

## Applications

- **Worked monthly compounding example**: Investing **\$1,000** ($P = 1{,}000$) at **5%** annual interest ($r = 0.05$), compounded **monthly** ($n = 12$) for **10 years** ($t = 10$):

$$
A = 1000\left(1 + \frac{0.05}{12}\right)^{12 \times 10} = 1000\left(1 + 0.0041\overline{6}\right)^{120} \approx 1000 \times 1.64701 = \$1{,}647.01
$$

- **Final amount ($A$)**: \$1,647.01
- **Total interest earned ($I$)**: $\$1{,}647.01 - \$1{,}000 = \$647.01$
