# Compound Interest

## Formula

$$
A = P\left(1 + \frac{r}{n}\right)^{nt}
$$

Where:
- **$A$** = Final amount (principal + accumulated interest)
- **$P$** = Principal (initial investment or loan amount)
- **$r$** = Annual interest rate (as a decimal, e.g., `5%` = `0.05`)
- **$n$** = Number of times interest is compounded per year (e.g., `1` for annually, `4` for quarterly, `12` for monthly, `365` for daily)
- **$t$** = Time in years

To find only the **compound interest earned ($I$)**:

$$
I = A - P
$$

### Continuous Compounding

When interest is compounded continuously (as the number of compounding periods $n \to \infty$):

$$
A = Pe^{rt}
$$

This comes directly from the limit definition of **Euler's number ($e$)**:

$$
e = \lim_{m \to \infty} \left(1 + \frac{1}{m}\right)^m \approx 2.71828
$$

Taking the limit of the compound interest formula as $n \to \infty$ and substituting $m = \frac{n}{r}$ (so $n = mr$, and $m \to \infty$ as $n \to \infty$):

$$
A = \lim_{n \to \infty} P\left(1 + \frac{r}{n}\right)^{nt} = P \lim_{m \to \infty} \left[\left(1 + \frac{1}{m}\right)^m\right]^{rt} = Pe^{rt}
$$

## Example

Suppose you invest **\$1,000** at an annual interest rate of **5%**, compounded **monthly**, for **10 years**:

- $P = 1{,}000$
- $r = 0.05$
- $n = 12$
- $t = 10$

$$
A = 1000\left(1 + \frac{0.05}{12}\right)^{12 \times 10}
$$

$$
A = 1000\left(1 + 0.004167\right)^{120} \approx 1000 \times 1.64701 = \$1{,}647.01
$$

- **Final amount ($A$):** \$1,647.01
- **Total interest earned ($I$):** $\$1{,}647.01 - \$1{,}000 = \$647.01$

## Doubling Time: Rule of 70 & Rule of 72

Both rules estimate how many years ($t$) it takes for an investment to **double** at a fixed annual interest rate $r$.

### Rule of 70 (Continuous Compounding)

For continuous compounding $A = Pe^{rt}$ to double ($A = 2P$):

$$
e^{rt} = 2 \implies rt = \ln(2) \approx 0.693 \implies t \approx \frac{69.3}{r\text{ (in \%)}} \approx \frac{70}{r\text{ (in \%)}}
$$

- **Best for:** continuous compounding or low interest rates.
- **Example:** At **7%** interest, your money doubles in roughly $70 / 7 = 10$ years.

### Rule of 72 (Annual Compounding)

For annual compounding $(1 + r)^t = 2$, the exact doubling time is $t = \frac{\ln(2)}{\ln(1 + r)}$. Since $\ln(1 + r)$ is slightly smaller than $r$, the doubling time is slightly longer than $69.3 / r$:

$$
t \approx \frac{72}{r\text{ (in \%)}}
$$

- **Best for:** typical annual compounding rates (roughly **6%–10%**).
- **Mental math advantage:** `72` is evenly divisible by `2, 3, 4, 6, 8, 9, 12`.
- **Example:** At **8%** compounded annually, your money doubles in roughly $72 / 8 = 9$ years (exact: $\frac{\ln 2}{\ln 1.08} \approx 9.01$ years).
