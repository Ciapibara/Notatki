---
tags:
  - matematyka
  - analiza-matematyczna
  - pochodne
  - fiszki
status: gotowe
---

# Pochodne funkcji

## Cel notatki

Pochodna funkcji mierzy szybkość zmian wartości funkcji względem jej argumentu. Geometrycznie określa nachylenie stycznej do wykresu funkcji w danym punkcie, a w praktyce służy do badania monotoniczności, szukania ekstremów (minimów i maksimów) oraz obliczania trudnych granic (reguła de l'Hospitala).

---

## 1. Definicja pochodnej i jej interpretacje

Pochodną funkcji $f(x)$ w punkcie $x_0$ nazywamy granicę ilorazu różnicowego (o ile istnieje i jest skończona):

$$
f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h} \quad \text{lub} \quad f'(x_0) = \lim_{x \to x_0} \frac{f(x) - f(x_0)}{x - x_0}
$$

Inne popularne oznaczenia pochodnej: $\frac{df}{dx}$, $\frac{dy}{dx}$, $\dot{y}$ (w fizyce dla pochodnej po czasie).

### Interpretacje

1. **Interpretacja geometryczna:** $f'(x_0) = \tan \alpha$, gdzie $\alpha$ to kąt nachylenia stycznej do wykresu funkcji w punkcie $P = (x_0, f(x_0))$ do dodatniej półosi $OX$.
   * **Równanie stycznej:** $y - f(x_0) = f'(x_0)(x - x_0)$
   * **Równanie normalnej** (prostej prostopadłej do stycznej w punkcie $P$, dla $f'(x_0) \neq 0$): $y - f(x_0) = -\frac{1}{f'(x_0)}(x - x_0)$

2. **Interpretacja fizyczna:** Jeśli $s(t)$ to droga w czasie $t$, to pierwsza pochodna $v(t) = s'(t)$ jest prędkością chwilową, a druga pochodna $a(t) = s''(t)$ to przyspieszenie.

### Wykres poglądowy: sieczna przechodząca w styczną

Gdy przyrost $h \to 0$, punkt $Q = (x_0 + h, f(x_0 + h))$ zbliża się do punktu $P = (x_0, f(x_0))$, a sieczna $PQ$ przechodzi w styczną do wykresu w punkcie $x_0$.

* **Osie i krzywa:** oś $OX$ (pozioma), oś $OY$ (pionowa) oraz wykres funkcji $y = f(x)$ przechodzący przez punkty $P = (x_0, f(x_0))$ i $Q = (x_0 + h, f(x_0 + h))$.
* **Sieczna (**$h > 0$**):** prosta przechodząca przez punkty $P$ i $Q$; jej współczynnik kierunkowy to iloraz różnicowy $\frac{f(x_0 + h) - f(x_0)}{h}$.
* **Styczna (**$a = f'(x_0)$**):** graniczne położenie siecznej przy $h \to 0$, nachylona pod kątem $\alpha$ do dodatniej półosi $OX$ ($\tan \alpha = f'(x_0)$).

### Różniczkowalność a ciągłość

Jeśli funkcja ma pochodną w punkcie $x_0$ (jest różniczkowalna), to musi być w tym punkcie ciągła.

> [!warning] Uwaga
> Twierdzenie odwrotne **nie jest prawdziwe**! Funkcja ciągła nie musi mieć pochodnej (np. $f(x) = \vert{}x\vert{}$ jest ciągła w $0$, ale ma tam ostrze i pochodna w $0$ nie istnieje).

---

## 2. Tablica pochodnych funkcji elementarnych i przydatnych wzorów

| Funkcja $f(x)$ | Pochodna $f'(x)$ | Uwagi / Dziedzina pochodnej |
| :--- | :--- | :--- |
| $c$ (stała) | $0$ | $c \in \mathbb{R}$ |
| $x$ | $1$ | $x \in \mathbb{R}$ (szczególny przypadek $x^1$) |
| $c \cdot x$ | $c$ | $c \in \mathbb{R}$, $x \in \mathbb{R}$ |
| $x^n$ | $n \cdot x^{n-1}$ | dla $n \in \mathbb{R}$ (w dziedzinie funkcji i pochodnej) |
| $\sqrt{x}$ | $\frac{1}{2\sqrt{x}}$ | $x > 0$ (bo $\sqrt{x} = x^{1/2}$) |
| $\sqrt[n]{x}$ | $\frac{1}{n \sqrt[n]{x^{n-1}}}$ | dla $x > 0$ (lub $x \neq 0$ przy $n$ nieparzystym, gdy $n \ge 2$) |
| $\frac{1}{x}$ | $-\frac{1}{x^2}$ | $x \neq 0$ (bo $\frac{1}{x} = x^{-1}$) |
| $\frac{1}{x^n}$ | $-\frac{n}{x^{n+1}}$ | $x \neq 0$ (bo $\frac{1}{x^n} = x^{-n}$) |
| $e^x$ | $e^x$ | $x \in \mathbb{R}$ |
| $a^x$ | $a^x \ln a$ | $a > 0$, $a \neq 1$, $x \in \mathbb{R}$ |
| $\ln x$ | $\frac{1}{x}$ | $x > 0$ |
| $\log_a x$ | $\frac{1}{x \ln a}$ | $x > 0$, $a > 0$, $a \neq 1$ |
| $\sin x$ | $\cos x$ | $x \in \mathbb{R}$ (radiany!) |
| $\cos x$ | $-\sin x$ | $x \in \mathbb{R}$ (radiany!) |
| $\tan x$ | $\frac{1}{\cos^2 x} = 1 + \tan^2 x$ | $x \neq \frac{\pi}{2} + k\pi$, $k \in \mathbb{Z}$ |
| $\cot x$ | $-\frac{1}{\sin^2 x} = -(1 + \cot^2 x)$ | $x \neq k\pi$, $k \in \mathbb{Z}$ |
| $\arcsin x$ | $\frac{1}{\sqrt{1 - x^2}}$ | $x \in (-1, 1)$ |
| $\arccos x$ | $-\frac{1}{\sqrt{1 - x^2}}$ | $x \in (-1, 1)$ |
| $\arctan x$ | $\frac{1}{1 + x^2}$ | $x \in \mathbb{R}$ |
| $\operatorname{arccot} x$ | $-\frac{1}{1 + x^2}$ | $x \in \mathbb{R}$ |

### Przydatne wzory na funkcje złożone (wersje „gotowe”)

* $([f(x)]^n)' = n \cdot [f(x)]^{n-1} \cdot f'(x)$
* $(\sqrt{f(x)})' = \frac{f'(x)}{2\sqrt{f(x)}}$, dla $f(x) > 0$
* $\left(\frac{1}{f(x)}\right)' = -\frac{f'(x)}{[f(x)]^2}$, dla $f(x) \neq 0$
* $(e^{f(x)})' = e^{f(x)} \cdot f'(x)$
* $(a^{f(x)})' = a^{f(x)} \ln a \cdot f'(x)$
* $(\ln f(x))' = \frac{f'(x)}{f(x)}$, dla $f(x) > 0$
* **Funkcja potęgowo-wykładnicza** $y = [f(x)]^{g(x)}$ (gdzie $f(x) > 0$):
  $$y' = [f(x)]^{g(x)} \left( g'(x) \ln f(x) + \frac{g(x) \cdot f'(x)}{f(x)} \right)$$

---

## 3. Reguły różniczkowania — w tym dodawanie i odejmowanie

Niech $f(x)$ i $g(x)$ będą funkcjami różniczkowalnymi w danym punkcie/przedziale, a $c \in \mathbb{R}$ stałą:

1. **Dodawanie i odejmowanie (liniowość):**
   $$(f(x) + g(x))' = f'(x) + g'(x)$$
   $$(f(x) - g(x))' = f'(x) - g'(x)$$
   * **Ważne:** pochodna sumy to suma pochodnych, a pochodna różnicy to różnica pochodnych. Działa to także dla dowolnej liczby składników:
     $$(f_1(x) + f_2(x) - f_3(x))' = f_1'(x) + f_2'(x) - f_3'(x)$$

2. **Wyciąganie stałej przed pochodną:**
   $$(c \cdot f(x))' = c \cdot f'(x)$$
   * **Uwaga:** stała *mnożąca* funkcję wychodzi przed pochodną. Natomiast pochodna samej stałej (gdy stoi osobno, np. $+5$ lub $-7$) wynosi $0$:
     $$(4x^3 - 7)' = (4x^3)' - (7)' = 4 \cdot 3x^2 - 0 = 12x^2$$

3. **Pochodna iloczynu:**
   $$(f(x) \cdot g(x))' = f'(x) \cdot g(x) + f(x) \cdot g'(x)$$

4. **Pochodna ilorazu:**
   $$\left(\frac{f(x)}{g(x)}\right)' = \frac{f'(x) \cdot g(x) - f(x) \cdot g'(x)}{[g(x)]^2}, \qquad g(x) \neq 0$$

5. **Pochodna funkcji złożonej (reguła łańcuchowa):**
   $$[f(g(x))]' = f'(g(x)) \cdot g'(x)$$

### Przykład dodawania i odejmowania wyraz po wyrazie
Oblicz pochodną funkcji $f(x) = 3x^4 - 5\sin x + \ln x - 8$:
* Rozbijamy na pochodne poszczególnych składników (z zachowaniem znaków $+$ i $-$):
  $$f'(x) = (3x^4)' - (5\sin x)' + (\ln x)' - (8)'$$
* Liczymy każdą pochodną osobno:
  $$f'(x) = 3 \cdot 4x^3 - 5\cos x + \frac{1}{x} - 0 = 12x^3 - 5\cos x + \frac{1}{x}$$

### Przykład funkcji złożonej (krok po kroku)
Oblicz pochodną $y = \sin(3x^2 + 1)$:
* Funkcja zewnętrzna: $\sin(u) \implies$ pochodna: $\cos(u)$
* Funkcja wewnętrzna: $u = 3x^2 + 1 \implies$ pochodna: $6x$
* Wynik: $y' = \cos(3x^2 + 1) \cdot 6x = 6x\cos(3x^2 + 1)$

---

## 4. Sposoby i techniki rozwiązywania zadań z pochodnych

W zadaniach rachunkowych kluczowe jest odpowiednie **przygotowanie wyrażenia przed różniczkowaniem**, aby uniknąć zbędnych iloczynów, ilorazów czy skomplikowanych ułamków.

### 4.1. Zamiana pierwiastków i ułamków na potęgi
Zamiast od razu stosować regułę ilorazu dla ułamków z $x$ w mianowniku lub liczyć pierwiastki z pamięci, często prościej zapisać je jako potęgi:
* $\frac{1}{x^k} = x^{-k}$
* $\sqrt[n]{x^k} = x^{\frac{k}{n}}$

**Przykład:** oblicz pochodną $f(x) = \frac{2}{x^3} + 5\sqrt{x} - \frac{4}{\sqrt[3]{x}}$:
1. Zamieniamy na potęgi:
   $$f(x) = 2x^{-3} + 5x^{\frac{1}{2}} - 4x^{-\frac{1}{3}}$$
2. Różniczkujemy wyraz po wyrazie ze wzoru $(x^n)' = nx^{n-1}$:
   $$f'(x) = 2(-3)x^{-4} + 5 \cdot \frac{1}{2}x^{-\frac{1}{2}} - 4\left(-\frac{1}{3}\right)x^{-\frac{4}{3}}$$
3. Porządkujemy wynik:
   $$f'(x) = -\frac{6}{x^4} + \frac{5}{2\sqrt{x}} + \frac{4}{3\sqrt[3]{x^4}}$$

### 4.2. Rozdzielenie ułamka na sumę/różnicę ułamków (gdy mianownik jest prosty)
Gdy w liczniku jest suma lub różnica, a w mianowniku jeden wyraz (np. jednomian lub potęga), lepiej podzielić każdy wyraz licznika przez mianownik niż stosować wzór na iloraz.

**Przykład:** oblicz pochodną $f(x) = \frac{x^3 - 4x^2 + 6x}{2x}$ (dla $x \neq 0$):
1. Dzielimy każdy składnik przez $2x$:
   $$f(x) = \frac{x^3}{2x} - \frac{4x^2}{2x} + \frac{6x}{2x} = \frac{1}{2}x^2 - 2x + 3$$
2. Liczymy pochodną wielomianu:
   $$f'(x) = \frac{1}{2} \cdot 2x - 2 \cdot 1 + 0 = x - 2$$

### 4.3. Wyciąganie wspólnego czynnika przed nawias (szczególnie przy ekstremach i monotoniczności)
Po obliczeniu pochodnej (np. z iloczynu lub funkcji wykładniczej/potęgowej) **zawsze wyciągaj wspólny czynnik przed nawias** — dzięki temu łatwo znajdziesz miejsca zerowe pochodnej ($f'(x) = 0$) i określisz jej znak!

**Przykład:** oblicz pochodną $f(x) = x^2 e^{-x}$ i uprość ją do postaci iloczynowej:
1. Reguła iloczynu:
   $$f'(x) = (x^2)' \cdot e^{-x} + x^2 \cdot (e^{-x})' = 2x e^{-x} + x^2 \cdot (-e^{-x}) = 2x e^{-x} - x^2 e^{-x}$$
2. Wyciągamy wspólny czynnik $x e^{-x}$ przed nawias:
   $$f'(x) = x e^{-x}(2 - x)$$
* *Wskazówka praktyczna:* ponieważ $e^{-x} > 0$ dla każdego $x \in \mathbb{R}$, znak pochodnej $f'(x)$ zależy wyłącznie od znaku iloczynu $x(2 - x)$!

### 4.4. Wymnażanie nawiasów przed różniczkowaniem
Jeśli funkcja jest iloczynem prostych nawiasów (np. $(x + 2)(x - 5)$), czasem szybciej wymnożyć nawiasy i policzyć pochodną wielomianu niż stosować regułę iloczynu.

**Przykład:** $f(x) = (x + 2)(x - 5) = x^2 - 3x - 10 \implies f'(x) = 2x - 3$.

### 4.5. Logarytmowanie obustronne dla funkcji typu $[f(x)]^{g(x)}$
Gdy zarówno podstawa, jak i wykładnik zależą od $x$ (np. $y = x^x$ lub $y = (\sin x)^x$, dla $f(x) > 0$):
1. Nakładamy logarytm naturalny na obie strony: $\ln y = g(x) \ln f(x)$.
2. Różniczkujemy obustronnie po $x$ (pamiętając, że $(\ln y)' = \frac{y'}{y}$):
   $$\frac{y'}{y} = g'(x) \ln f(x) + g(x) \cdot \frac{f'(x)}{f(x)}$$
3. Mnożymy przez $y = [f(x)]^{g(x)}$:
   $$y' = [f(x)]^{g(x)} \left( g'(x) \ln f(x) + \frac{g(x) f'(x)}{f(x)} \right)$$

### 4.6. Schemat rozwiązywania typowych zadań z pochodnych
1. **Wyznacz dziedzinę funkcji** (mianowniki $\neq 0$, pod pierwiastkiem parzystego stopnia $\ge 0$, argument logarytmu $> 0$).
2. **Uprość wzór funkcji przed liczeniem pochodnej** (potęgi zamiast pierwiastków/ułamków, rozbicie ułamka, wymnożenie prostych nawiasów).
3. **Dobierz odpowiednią regułę** (dodawanie/odejmowanie, iloczyn, iloraz, złożenie).
4. **Oblicz pochodną krok po kroku**, pilnując znaków minus oraz pochodnych wewnętrznych.
5. **Uporządkuj wynik** (wyciągnij wspólny czynnik przed nawias, sprowadź do wspólnego mianownika, gdy szukasz miejsc zerowych lub znaku pochodnej).

---

## 5. Zastosowania pochodnych

### 5.1. Monotoniczność i ekstrema lokalne
* Jeśli $f'(x) > 0$ na przedziale, to funkcja jest na nim rosnąca ($\nearrow$).
* Jeśli $f'(x) < 0$ na przedziale, to funkcja jest na nim malejąca ($\searrow$).
* **Warunek konieczny istnienia ekstremum:** jeśli funkcja różniczkowalna ma w punkcie $x_0$ ekstremum lokalne, to $f'(x_0) = 0$ (tzw. punkt stacjonarny).
* **Warunek wystarczający:** pochodna w punkcie $x_0$ zmienia znak:
  * z $+$ na $-$ $\implies$ maksimum lokalne,
  * z $-$ na $+$ $\implies$ minimum lokalne.

### Wykres poglądowy: znak pochodnej a przebieg funkcji
* **Przedziały monotoniczności:** na przedziałach, gdzie $f'(x) > 0$, wykres funkcji rośnie ($\nearrow$); w przedziale pomiędzy ekstremami, gdzie $f'(x) < 0$, wykres funkcji maleje ($\searrow$).
* **MAX lokalne (**$f'(x_1) = 0$**):** styczna do wykresu jest pozioma, a pochodna zmienia znak z $+$ na $-$.
* **MIN lokalne (**$f'(x_2) = 0$**):** styczna do wykresu jest pozioma, a pochodna zmienia znak z $-$ na $+$.

### 5.2. Druga pochodna ($f''(x)$) — wypukłość i punkty przegięcia
* $f''(x) > 0 \implies$ funkcja jest wypukła ($\cup$).
* $f''(x) < 0 \implies$ funkcja jest wklęsła ($\cap$).
* Punkt, w którym $f''(x_0) = 0$ i druga pochodna zmienia znak, to **punkt przegięcia**.

### 5.3. Reguła de l'Hospitala
Jeśli przy obliczaniu granicy $\lim_{x \to a} \frac{f(x)}{g(x)}$ otrzymujemy symbol nieoznaczony $\left[\frac{0}{0}\right]$ lub $\left[\frac{\infty}{\infty}\right]$, oraz funkcje są różniczkowalne w sąsiedztwie punktu $a$ ($g'(x) \neq 0$), to:

$$
\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}
$$

o ile granica po prawej stronie istnieje.

> [!warning] Uwaga przy regule de l'Hospitala
> Liczymy **osobno** pochodną licznika i **osobno** pochodną mianownika: $\frac{f'(x)}{g'(x)}$! Nie stosujemy tu wzoru na pochodną ilorazu $\left(\frac{f}{g}\right)'$.

---

## 6. Typowe błędy (Checklist przed kolokwium)
* Mylenie $(a^x)'$ z $(x^a)'$: dla zmiennej w wykładniku $(2^x)' = 2^x \ln 2$, a nie $x \cdot 2^{x-1}$.
* Zapominanie o pochodnej funkcji wewnętrznej przy funkcjach złożonych (np. $(e^{2x})' = 2e^{2x}$, a nie $e^{2x}$).
* Błędny znak w pochodnej ilorazu: w liczniku jest minus ($f'g - fg'$), a nie plus.
* Błędne traktowanie stałej stojącej osobno jako czynnika: $(x^2 + 5)' = 2x + 0 = 2x$, a nie $2x + 5$.
* Brak wyciągania wspólnego czynnika przed nawias przy badaniu znaku pochodnej (łatwo wtedy zgubić pierwiastek lub pomylić znak).
* Traktowanie każdego miejsca zerowego $f'(x) = 0$ jako ekstremum: funkcja $f(x) = x^3$ ma $f'(0) = 0$, ale w $0$ nie ma ekstremum, bo pochodna nie zmienia znaku (wszędzie jest $\ge 0$).
* Stosowanie reguły de l'Hospitala bez sprawdzenia symbolu nieoznaczonego (działa tylko dla $\frac{0}{0}$ oraz $\frac{\infty}{\infty}$).

---

## 7. Fiszki do powtórek (Spaced Repetition)

> [!tip] Jak używać tej sekcji w Obsidianie
> Poniższe fiszki są zapisane w składni obsługiwanej przez wtyczkę **Spaced Repetition** (`?` dla fiszek wielolinijkowych, `::` dla jednoliniowych).

#flashcards/matematyka/pochodne

Jaka jest definicja pochodnej funkcji $f(x)$ w punkcie $x_0$ za pomocą granicy ilorazu różnicowego?
?

$$
f'(x_0) = \lim_{h \to 0} \frac{f(x_0 + h) - f(x_0)}{h}
$$

Jak zachowuje się pochodna względem dodawania i odejmowania funkcji? :: $(f \pm g)' = f' \pm g'$ — pochodna sumy/różnicy to suma/różnica pochodnych.

Ile wynosi pochodna funkcji $f(x) = a^x$ (gdzie $a > 0$, $a \neq 1$)? :: $(a^x)' = a^x \ln a$

Ile wynosi pochodna funkcji $f(x) = \ln x$? :: $(\ln x)' = \frac{1}{x}$ (dla $x > 0$)

Ile wynosi pochodna funkcji $f(x) = \tan x$ oraz $f(x) = \cot x$?
?

$$
(\tan x)' = \frac{1}{\cos^2 x}, \qquad (\cot x)' = -\frac{1}{\sin^2 x}
$$

Ile wynosi pochodna funkcji $f(x) = \arcsin x$, $\arccos x$, $\arctan x$ oraz $\operatorname{arccot} x$?
?

$$
(\arcsin x)' = \frac{1}{\sqrt{1 - x^2}}, \qquad (\arccos x)' = -\frac{1}{\sqrt{1 - x^2}}
$$

$$
(\arctan x)' = \frac{1}{1 + x^2}, \qquad (\operatorname{arccot} x)' = -\frac{1}{1 + x^2}
$$

Podaj wzór na pochodną ilorazu $\left(\frac{f(x)}{g(x)}\right)'$.
?

$$
\left(\frac{f(x)}{g(x)}\right)' = \frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}
$$

Podaj wzór na pochodną funkcji złożonej $[f(g(x))]'$. :: $[f(g(x))]' = f'(g(x)) \cdot g'(x)$

Po co w zadaniach wyciąga się wspólny czynnik przed nawias po obliczeniu pochodnej?
?
Aby łatwo wyznaczyć miejsca zerowe pochodnej ($f'(x) = 0$) i określić znak pochodnej na przedziałach (co jest potrzebne do badania monotoniczności i ekstremów).

Jaki jest warunek wystarczający istnienia ekstremum lokalnego funkcji różniczkowalnej w punkcie $x_0$?
?

1. $f'(x_0) = 0$ (warunek konieczny)

2. Pochodna $f'(x)$ zmienia znak przy przejściu przez punkt $x_0$ (z $+$ na $-$ to maksimum, z $-$ na $+$ to minimum).

Co oznacza znak drugiej pochodnej $f''(x) > 0$ oraz $f''(x) < 0$?
?

* $f''(x) > 0 \implies$ funkcja jest wypukła ($\cup$)

* $f''(x) < 0 \implies$ funkcja jest wklęsła ($\cap$)

Kiedy możemy zastosować regułę de l'Hospitala i na czym ona polega?
?
Stosujemy ją wyłącznie dla symboli nieoznaczonych $\left[\frac{0}{0}\right]$ lub $\left[\frac{\infty}{\infty}\right]$. Polega na zastąpieniu granicy ilorazu funkcji granicą ilorazu ich pochodnych:

$$
\lim_{x \to a} \frac{f(x)}{g(x)} = \lim_{x \to a} \frac{f'(x)}{g'(x)}
$$

---

## 8. Powiązane zagadnienia

* Granice funkcji (iloraz różnicowy, reguła de l'Hospitala)

* Funkcje (dziedziny, funkcje złożone, trygonometryczne i cyklometryczne)

* Ciągłość funkcji (warunek konieczny różniczkowalności)

* Całki (operacja odwrotna do różniczkowania)