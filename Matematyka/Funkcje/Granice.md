# Granice funkcji

> [!info] Cel notatki
> Granica funkcji opisuje, do jakiej wartości zbliżają się wartości funkcji, gdy argument \(x\) zbliża się do wybranego punktu lub do nieskończoności. Nie musi oznaczać, że funkcja przyjmuje tę wartość w rozpatrywanym punkcie.

## 1. Intuicja i oznaczenia

Zapis:

$$
\lim_{x \to a} f(x) = L
$$

Czytamy: „granica funkcji \(f(x)\) przy \(x\) dążącym do \(a\) wynosi \(L\)”.

Oznacza to, że gdy \(x\) przyjmuje wartości coraz bliższe \(a\), wartości \(f(x)\) zbliżają się do \(L\).

**Ważne:** wartość \(f(a)\) nie decyduje o istnieniu granicy. Funkcja może:
- nie być określona w punkcie \(a\),
- być określona w punkcie \(a\), ale przyjmować inną wartość niż granica,
- być ciągła w punkcie \(a\), wtedy granica jest równa \(f(a)\).

## 2. Granice jednostronne

### Granica lewostronna

$$
\lim_{x \to a^-} f(x)
$$

Badamy zachowanie funkcji, gdy \(x\) zbliża się do \(a\) od strony wartości mniejszych od \(a\).

### Granica prawostronna

$$
\lim_{x \to a^+} f(x)
$$

Badamy zachowanie funkcji, gdy \(x\) zbliża się do \(a\) od strony wartości większych od \(a\).

### Warunek istnienia granicy obustronnej

Granica obustronna istnieje wtedy i tylko wtedy, gdy istnieją obie granice jednostronne i są sobie równe:

$$
\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L
$$

Jeśli granice jednostronne są różne, granica obustronna nie istnieje.

## 3. Granice niewłaściwe

Granica może być nieskończona:

$$
\lim_{x \to a} f(x) = +\infty
$$

Oznacza to, że wartości funkcji rosną bez ograniczeń, gdy \(x\) zbliża się do \(a\).

Analogicznie:

$$
\lim_{x \to a} f(x) = -\infty
$$

Granice w nieskończoności opisują zachowanie funkcji dla argumentów o coraz większej wartości bezwzględnej:

$$
\lim_{x \to +\infty} f(x),
\qquad
\lim_{x \to -\infty} f(x)
$$

Przykłady:

$$
\lim_{x \to +\infty} \frac{1}{x} = 0,
\qquad
\lim_{x \to -\infty} \frac{1}{x} = 0
$$

$$
\lim_{x \to +\infty} x^2 = +\infty,
\qquad
\lim_{x \to -\infty} x^2 = +\infty
$$

## 4. Podstawowe prawa działań na granicach

Jeżeli:

$$
\lim_{x \to a} f(x) = A,
\qquad
\lim_{x \to a} g(x) = B
$$

to:

**Suma**

$$
\lim_{x \to a} (f(x) + g(x)) = A + B
$$

**Różnica**

$$
\lim_{x \to a} (f(x) - g(x)) = A - B
$$

**Iloczyn**

$$
\lim_{x \to a} (f(x) \cdot g(x)) = A \cdot B
$$

**Iloraz**

$$
\lim_{x \to a} \frac{f(x)}{g(x)} = \frac{A}{B},
\qquad B \neq 0
$$

**Stała przed granicą**

$$
\lim_{x \to a} (c \cdot f(x)) = cA
$$

**Potęga**

$$
\lim_{x \to a} (f(x))^n = A^n
$$

dla odpowiednich dziedzin i wykładników.

**Pierwiastek**

$$
\lim_{x \to a} \sqrt[n]{f(x)} = \sqrt[n]{A}
$$

o ile wyrażenie jest określone w rozpatrywanym zakresie.

Prawa działań stosujemy, gdy występujące granice i działania są poprawnie określone. Nie wolno mechanicznie dzielić przez zero.

## 5. Symbole nieoznaczone

Po podstawieniu do wyrażenia można otrzymać postać, która nie pozwala od razu wyznaczyć granicy. Najczęstsze symbole nieoznaczone to:

| Symbol | Przykładowa sytuacja |
| :--- | :--- |
| $\frac{0}{0}$ | Licznik i mianownik dążą do zera |
| $\frac{\infty}{\infty}$ | Licznik i mianownik rosną bez ograniczeń |
| $0 \cdot \infty$ | Jeden czynnik dąży do zera, drugi do nieskończoności |
| $\infty - \infty$ | Odejmowanie wyrażeń nieograniczonych |
| $1^\infty$ | Podstawa dąży do $1$, wykładnik do nieskończoności |
| $0^0$ | Podstawa i wykładnik dążą do zera |
| $\infty^0$ | Podstawa dąży do nieskończoności, wykładnik do zera |

> [!warning] Uwaga
> Symbol nieoznaczony **nie jest** wynikiem granicy. Oznacza, że trzeba przekształcić wyrażenie lub zastosować odpowiednie twierdzenie (np. regułę de l'Hospitala).
## 6. Metody obliczania granic

### 6.1. Bezpośrednie podstawienie

Jeśli funkcja jest ciągła w punkcie \(a\), można obliczyć granicę przez podstawienie \(x = a\).

Przykład:

$$
\lim_{x \to 2} (3x^2 - 2x + 1)
= 3 \cdot 2^2 - 2 \cdot 2 + 1 = 9
$$

### 6.2. Wyłączanie wspólnego czynnika

**Przykład:**

$$\lim_{x \to 2} \frac{x^2 - 4}{x - 2}$$

Po podstawieniu otrzymujemy symbol $\frac{0}{0}$. Rozkładamy licznik:

$$\frac{x^2 - 4}{x - 2} = \frac{(x - 2)(x + 2)}{x - 2} = x + 2$$

dla $x \neq 2$. Zatem:

$$\lim_{x \to 2} (x + 2) = 4$$

### 6.3. Usuwanie niewymierności przez sprzężenie

Przykład:

$$
\lim_{x \to 0} \frac{\sqrt{x + 1} - 1}{x}
$$

Mnożymy licznik i mianownik przez wyrażenie sprzężone:

$$
\frac{\sqrt{x + 1} - 1}{x}
\cdot
\frac{\sqrt{x + 1} + 1}{\sqrt{x + 1} + 1}
$$

Korzystamy ze wzoru \(a^2 - b^2 = (a-b)(a+b)\):

$$
= \frac{x + 1 - 1}{x(\sqrt{x + 1} + 1)}
= \frac{1}{\sqrt{x + 1} + 1}
$$

Stąd:

$$
\lim_{x \to 0} \frac{1}{\sqrt{x + 1} + 1}
= \frac{1}{2}
$$

### 6.4. Sprowadzanie do wspólnego mianownika

Przy wyrażeniach będących różnicą ułamków warto sprowadzić je do wspólnego mianownika, a następnie uprościć.

### 6.5. Porównanie stopni wielomianów

Dla granicy funkcji wymiernej w nieskończoności:

$$
\lim_{x \to \infty}
\frac{a_n x^n + \ldots}{b_m x^m + \ldots}
$$

porównujemy stopnie licznika i mianownika.

- Jeśli \(n < m\), granica wynosi \(0\).
- Jeśli \(n = m\), granica jest równa ilorazowi współczynników przy najwyższych potęgach: \(\frac{a_n}{b_m}\).
- Jeśli \(n > m\), wartość bezwzględna wyrażenia rośnie bez ograniczeń; znak granicy zależy od znaków współczynników i kierunku dążenia.

Przykład:

$$
\lim_{x \to \infty} \frac{3x^2 + 2x - 1}{5x^2 - x + 4}
= \frac{3}{5}
$$

Dzielimy licznik i mianownik przez najwyższą potęgę występującą w mianowniku, tutaj \(x^2\):

$$
\begin{aligned}
&\lim_{x \to \infty}
\frac{3x^2 + 2x - 1}{5x^2 - x + 4} \\
&= \lim_{x \to \infty}
\frac{3 + \frac{2}{x} - \frac{1}{x^2}}
{5 - \frac{1}{x} + \frac{4}{x^2}} \\
&= \frac{3}{5}
\end{aligned}
$$

### 6.6. Wyciąganie najwyższej potęgi spod pierwiastka

**Przykład:**

$$\lim_{x \to \infty} \frac{\sqrt{4x^2 + 1}}{x}$$

Dla $x \to +\infty$ zachodzi $x > 0$, więc:

$$\frac{\sqrt{4x^2 + 1}}{x} = \sqrt{4 + \frac{1}{x^2}} \longrightarrow 2$$

> [!warning] Uwaga
> $\sqrt{x^2} = |x|$, a nie zawsze $x$. Dla $x \to -\infty$ trzeba uwzględnić wartość bezwzględną (wtedy $|x| = -x$).

## 7. Granice szczególne

Poniższe granice są często wykorzystywane w analizie matematycznej.

### Granica trygonometryczna

Przy kącie wyrażonym w radianach:

$$
\boxed{\lim_{x \to 0} \frac{\sin x}{x} = 1}
$$

Wynik ten jest podstawą wielu obliczeń z funkcjami trygonometrycznymi.

Wynikający z niej przykład:

$$
\begin{aligned}
\lim_{x \to 0} \frac{\sin(3x)}{x}
&= 3 \lim_{x \to 0} \frac{\sin(3x)}{3x} \\
&= 3
\end{aligned}
$$

Ponadto:

$$
\lim_{x \to 0} \frac{\tan x}{x} = 1
$$

### Granica związana z liczbą \(e\)

$$
\boxed{\lim_{x \to 0} (1+x)^{\frac{1}{x}} = e}
$$

Równoważna postać:

$$
\boxed{\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e}
$$

gdzie \(e \approx 2{,}71828\).

## 8. Twierdzenie o trzech funkcjach (twierdzenie o dwóch policjantach)

Jeżeli w pewnym otoczeniu punktu \(a\):

$$
f(x) \leq g(x) \leq h(x)
$$

oraz:

$$
\lim_{x \to a} f(x) = \lim_{x \to a} h(x) = L
$$

to:

$$
\boxed{\lim_{x \to a} g(x) = L}
$$

Przykład:

Ponieważ dla każdego \(x\):

$$
-1 \leq \sin x \leq 1
$$

to po pomnożeniu przez \(x^2 \geq 0\):

$$
-x^2 \leq x^2 \sin x \leq x^2
$$

Obie skrajne funkcje dążą do zera dla \(x \to 0\), zatem:

$$
\lim_{x \to 0} x^2 \sin x = 0
$$

## 9. Asymptoty a granice

Granice pomagają wyznaczać asymptoty wykresu funkcji.

### Asymptota pionowa

Prosta \(x = a\) jest asymptotą pionową, jeżeli przynajmniej jedna z granic jednostronnych funkcji w punkcie \(a\) jest nieskończona:

$$
\lim_{x \to a^-} f(x) = \pm\infty
\quad \text{lub} \quad
\lim_{x \to a^+} f(x) = \pm\infty
$$
### Asymptota pozioma

Prosta $y = b$ jest asymptotą poziomą, jeżeli:

$$\lim_{x \to +\infty} f(x) = b$$

lub:

$$\lim_{x \to -\infty} f(x) = b$$

> [!note] Uwaga
> Funkcja może mieć różne asymptoty poziome dla $+\infty$ i $-\infty$.
### Asymptota ukośna

Prosta $y = ax + b$, gdzie $a \neq 0$, jest asymptotą ukośną, jeżeli:

$$\lim_{x \to \pm\infty} \left(f(x) - (ax + b)\right) = 0$$

Współczynniki wyznaczamy ze wzorów:

$$a = \lim_{x \to \pm\infty} \frac{f(x)}{x}$$

$$b = \lim_{x \to \pm\infty} \left(f(x) - ax\right)$$

o ile te granice istnieją i są skończone.

---

## 10. Schemat rozwiązywania zadań

1. **Sprawdź, do czego dąży $x$.** Punkt, $+\infty$, czy $-\infty$?
2. **Spróbuj podstawić wartość.** Jeśli otrzymujesz konkretny wynik, często jest to koniec zadania.
3. **Rozpoznaj symbol nieoznaczony.** Najczęściej pojawia się $\frac{0}{0}$ lub $\frac{\infty}{\infty}$.
4. **Dobierz przekształcenie.** Rozkład na czynniki, skracanie, sprzężenie, wspólny mianownik lub podzielenie przez najwyższą potęgę.
5. **Sprawdź dziedzinę i znak.** Szczególnie przy pierwiastkach, mianownikach i granicach jednostronnych.
6. **Oblicz granicę** uproszczonego wyrażenia.
7. **Zapisz wynik** i krótko uzasadnij przekształcenia.

---

## 11. Typowe błędy

* Uznawanie, że $\frac{0}{0} = 0$. To symbol nieoznaczony.
* Zakładanie, że granica musi być równa wartości funkcji w punkcie.
* Skracanie składników sumy zamiast wspólnych czynników.
* Pomijanie granic jednostronnych, gdy zachowanie funkcji z obu stron może być różne.
* Przyjmowanie, że $\sqrt{x^2} = x$ dla każdego $x$. Poprawnie: $\sqrt{x^2} = |x|$.
* Stosowanie granicy $\lim_{x \to 0} \frac{\sin x}{x} = 1$ dla argumentów w stopniach. Wzór wymaga radianów.
* Porównywanie samych najwyższych potęg bez sprawdzenia znaków, szczególnie przy $x \to -\infty$.

## 12. Powiązane zagadnienia

- [[Funkcje]]
- [[Ciągłość funkcji]]
- [[Pochodne]]
- [[Asymptoty]]

---

## Do uzupełnienia

- [ ] Dodać przykłady granic jednostronnych z wykresami.
- [ ] Dodać więcej przykładów symboli nieoznaczonych.
- [ ] Uzupełnić granice ciągów, jeśli są wymagane na zajęciach.
- [ ] Dodać regułę de l'Hospitala po omówieniu jej na wykładzie.
- [ ] Dopasować zakres notatki do listy zagadnień prowadzącego.
