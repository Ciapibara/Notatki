# Rodzaje
## Zwykłe
> [!example]- Wyścig potęg
> $$\lim_{n \to \infty} \frac{4n^3 + 2n^2 - 7}{2n^5 + 9n^3 + 1}$$
>
> **1. Wyciągamy najwyższą potęgę z licznika i mianownika:**
> $$\lim_{n \to \infty} \frac{n^3 \left(4 + \frac{2}{n} - \frac{7}{n^3}\right)}{n^5 \left(2 + \frac{9}{n^2} + \frac{1}{n^5}\right)}$$
>
> **2. Skracamy i podstawiamy $\frac{1}{n^k} \to 0$:**
> $$\lim_{n \to \infty} \frac{1}{n^2} \cdot \frac{4 + 0 - 0}{2 + 0 + 0} = 0 \cdot 2 = 0$$

> [!example]- Sprzężenie
> $$\lim_{n \to \infty} \left(\sqrt{n^2 + 4n} - n\right)$$
>
> **1. Mnożymy i dzielimy przez sprzężenie $(a - b)(a + b) = a^2 - b^2$:**
> $$\lim_{n \to \infty} \frac{\left(\sqrt{n^2 + 4n} - n\right)\left(\sqrt{n^2 + 4n} + n\right)}{\sqrt{n^2 + 4n} + n} = \lim_{n \to \infty} \frac{4n}{\sqrt{n^2 + 4n} + n}$$
>
> **2. Wyciągamy $n$ przed nawias i skracamy:**
> $$\lim_{n \to \infty} \frac{4n}{n \left(\sqrt{1 + \frac{4}{n}} + 1\right)} = \frac{4}{\sqrt{1 + 0} + 1} = 2$$

> [!example]- Liczba eulera
> Wzór: $\lim_{n \to \infty} \left(1 + \frac{1}{a_n}\right)^{a_n} = e$, gdy $a_n \to \pm\infty$
>
> $$\lim_{n \to \infty} \left( \frac{7n - 2}{7n + 5} \right)^n$$
>
> **1. Wyciągamy jedynkę w środku:**
> $$\lim_{n \to \infty} \left( 1 + \frac{-7}{7n + 5} \right)^n$$
>
> **2. Dopasowujemy wykładnik pod wzór na $e$:**
> $$\lim_{n \to \infty} \left[ \left( 1 + \frac{-7}{7n + 5} \right)^{7n + 5} \right]^{\frac{n}{7n + 5}}$$
>
> **3. Wnętrze daje $e^{-7}$, a zewnętrzny wykładnik $\frac{1}{7}$:**
> $$\left(e^{-7}\right)^{\frac{1}{7}} = e^{-1}$$

> [!example]- Twierdzenie o trzech ciągach
> $$\lim_{n \to \infty} \frac{3n + \sqrt[n]{2^n + 5^n}}{n + 1}$$
>
> **1. Z lewej strony wyrzucamy mniejsze wyrazy spod pierwiastka, a z prawej zamieniamy je na największy wyraz ($2^n \to 5^n$):**
> $$\frac{3n + \sqrt[n]{5^n}}{n + 1} \le \frac{3n + \sqrt[n]{2^n + 5^n}}{n + 1} \le \frac{3n + \sqrt[n]{5^n + 5^n}}{n + 1}$$
>
> **2. Upraszczamy pierwiastki (z prawej mamy $\sqrt[n]{2 \cdot 5^n} = 5\sqrt[n]{2}$):**
> $$\frac{3n + 5}{n + 1} \le \frac{3n + \sqrt[n]{2^n + 5^n}}{n + 1} \le \frac{3n + 5\sqrt[n]{2}}{n + 1}$$
>
> **3. Lewą i prawą granicę liczymy już zwykłym wyścigiem potęg (pamiętając, że $\sqrt[n]{a} \to 1$):**
> $$\lim_{n \to \infty} \frac{3n + 5}{n + 1} = 3 \quad \text{oraz} \quad \lim_{n \to\infty} \frac{3n + 5\sqrt[n]{2}}{n + 1} = 3 \implies \lim_{n \to \infty} \frac{3n + \sqrt[n]{2^n + 5^n}}{n + 1} = 3$$
## Asymptoty