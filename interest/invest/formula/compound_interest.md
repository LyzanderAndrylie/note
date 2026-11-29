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
