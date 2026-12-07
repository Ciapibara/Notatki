# Sztuczki
$$
\frac{1^n}{3^n} = \left(\frac{1}{3}\right)^n \\\\
3^{2n-1} = (3^2)^n \cdot 3^{-1} = 9^n \cdot \frac{1}{3} \\\\
3 = \sqrt{3} \cdot \sqrt{3} \\\\
\sqrt{3 \cdot 3} = \sqrt{3} \cdot \sqrt{3} \\\\
\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e
$$
# Metody
  - Wyciągamy głównie z mianownika! <- Zamienic to na wyciąganie i stąd i stąd, bardziej uniwersalna!
  - Rzadziej wyciągamy z licznika i mianownika osobno (zależy od zadania)
- Wyciągnięcie największego wyrażenia (np. 5^n) | `5^n * (reszta wyrażenia)`
- Wyciągnięcie największego wyrażenia (np. n^5) | `n^5 * (reszta wyrażenia)`
$$
\lim_{n \to \infty} \frac{\sqrt{9n^4 + 5n^2 - 1} + 2n^2}{\sqrt[3]{8n^6 + 3n^4 + 1} + n^2} = \lim_{n \to \infty} \frac{\sqrt{n^4\left(9 + \frac{5}{n^2} - \frac{1}{n^4}\right)} + 2n^2}{\sqrt[3]{n^6\left(8 + \frac{3}{n^2} + \frac{1}{n^6}\right)} + n^2} = \lim_{n \to \infty} \frac{n^2\sqrt{9 + \frac{5}{n^2} - \frac{1}{n^4}} + 2n^2}{n^2\sqrt[3]{8 + \frac{3}{n^2} + \frac{1}{n^6}} + n^2} = \lim_{n \to \infty} \frac{n^2\left(\sqrt{9 + \frac{5}{n^2} - \frac{1}{n^4}} + 2\right)}{n^2\left(\sqrt[3]{8 + \frac{3}{n^2} + \frac{1}{n^6}} + 1\right)} = \frac{\sqrt{9 + 0 - 0} + 2}{\sqrt[3]{8 + 0 + 0} + 1} = \frac{3 + 2}{2 + 1} = \frac{5}{3}
$$
$$
\lim_{n \to \infty} \frac{\sqrt{4^n + 3^n} + 2^{n-1}}{\sqrt{9^n + 5^n} - 3^{n-1}} = \lim_{n \to \infty} \frac{\sqrt{4^n\left(1 + \left(\frac{3}{4}\right)^n\right)} + 2^n \cdot 2^{-1}}{\sqrt{9^n\left(1 + \left(\frac{5}{9}\right)^n\right)} - 3^n \cdot 3^{-1}} = \lim_{n \to \infty} \frac{2^n\left(\sqrt{1 + \left(\frac{3}{4}\right)^n} + \frac{1}{2}\right)}{3^n\left(\sqrt{1 + \left(\frac{5}{9}\right)^n} - \frac{1}{3}\right)} = \lim_{n \to \infty} \left(\frac{2}{3}\right)^n \cdot \frac{\sqrt{1 + \left(\frac{3}{4}\right)^n} + \frac{1}{2}}{\sqrt{1 + \left(\frac{5}{9}\right)^n} - \frac{1}{3}} = 0 \cdot \frac{\sqrt{1 + 0} + \frac{1}{2}}{\sqrt{1 + 0} - \frac{1}{3}} = 0
$$
Rozumiem ze w pierwszym przykladzie (i odpowiednikach z kolokwium) metoda to rozwin -> wyciagnij mianownik -> uprosc -> koniec?

metoda na eulera -> na sile zamien licznik w mianownik -> sprowadz na wzoru na liczbe eulera -> pomnoz przez oryginalna potege i w mianowniku x liczby eulera, wyciagnij n -> uprosc -> koniec