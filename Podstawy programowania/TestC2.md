---
tags:
  - flashcards/jezyk-c
  - programowanie
  - c2
  - politechnika-lodzka
  - kompendium
cssclasses:
  - wide-page
---

# Kompendium do Testu C2 — Język C (IIS PŁ)

> [!abstract] Cel notatki i powiązane zasoby
> Kompletny materiał przygotowujący do testu **C2** na bazie wykładów *Instytutu Informatyki Stosowanej PŁ*. Zawiera szczegółową analizę mechanizmów języka C wraz z przykładami kodu, zestaw testowy ABCD oraz bazę fiszek pod wtyczkę **Spaced Repetition** (`#flashcards/jezyk-c`).
>
> **Schemat wizualny (Excalidraw):**
> ![[Diagram_Pamiec_Wskazniki_Zasieg.excalidraw]]

---

## 1. Wyrażenia, konwersje typów i efekty uboczne

### 1.1. Typ wyrażenia arytmetycznego i rzutowanie
* **Zasada przypisania:** Jeżeli wyrażenie zawiera operator przypisania (`=`), typem **całego** wyrażenia jest typ zmiennej po lewej stronie. Jeśli go nie ma, typ wynika z konwersji niejawnej składników (promocja do typu „szerszego”).
* **Operator rzutowania:** `(nazwa_typu) wyrażenie` — wymusza jawną konwersję przed wykonaniem operacji.

```c
int a;
double b = 5.0, c = 2.0, d = 4.0;

// Wyrażenie (b * c / d) ma typ double (wynik: 2.5),
// ale całe wyrażenie (a = b * c / d) ma typ int (wartość: 2).
a = b * c / d;

int w1 = 5 / 7;          // 0 (dzielenie całkowite — obcięcie części ułamkowej)
float w2 = (float)5 / 7; // 0.714285... (rzutowanie 5 na float wymusza dzielenie rzeczywiste)
float w3 = 5 / 7.0;      // 0.714285... (literał 7.0 jest typu double)
```

### 1.2. Preinkrementacja (`++n`) vs Postinkrementacja (`n++`)
Oba operatory modyfikują wartość zmiennej w pamięci, ale zwracają inną wartość do otaczającego wyrażenia:
* `++n` (**przedrostkowy**): najpierw zwiększa `n` o $1$, potem zwraca **nową** wartość.
* `n++` (**przyrostkowy**): najpierw zwraca **starą** wartość `n`, potem zwiększa `n` o $1$.

```c
int n = 5, x;
x = n++; // x otrzymuje 5, następnie n staje się 6
// stan: x == 5, n == 6

n = 5;
x = ++n; // n staje się 6, następnie x otrzymuje 6
// stan: x == 6, n == 6
```

### 1.3. Wartości logiczne, priorytety i łączność operatorów
* **Reprezentacja prawdy i fałszu:** W języku C każde wyrażenie skalarne ma interpretację logiczną: `0` oznacza **fałsz**, natomiast **każda wartość różna od zera** (np. `1`, `-5`, `0.01`, adres nie-NULL) oznacza **prawdę**.
* **Wynik operatorów:** Operatory relacji (`>`, `<`, `>=`, `<=`), przyrównania (`==`, `!=`) oraz logiczne (`!`, `&&`, `||`) zwracają wyłącznie `1` lub `0`.
* **Wyrażenia przypisania złożonego:** `wyr1 op= wyr2` jest równoważne `wyr1 = (wyr1) op (wyr2)`. Zwróć uwagę na niejawne nawiasy wokół `wyr2`!

```c
int x = 3, y = 4;
x *= y + 1; // Równoważne: x = x * (y + 1) -> x = 3 * 5 = 15 (NIE: 3 * 4 + 1 = 13!)
```

> [!warning] Pułapki łączności i efektów ubocznych (częste na teście!)
> 1. **Łączność prawostronną** mają wyłącznie trzy grupy operatorów:
>    * **Jednoargumentowe:** `!`, `~`, `++`, `--`, unarne `+` i `-`, `*` (wyłuskanie), `&` (adres), `(typ)` (rzutowanie), `sizeof`.
>    * **Operator warunkowy:** `?:`.
>    * **Operatory przypisania:** `=`, `+=`, `-=`, `*=`, `/=`, `%=`, `^=`, `|=`, `<<=`, `>>=`.
>    * Pozostałe (np. `() [] -> .`, `* / %`, `+ -`, `< <= > >=`, `== !=`, `&&`, `||`, `,`) mają **łączność lewostronną**.
> 2. **Nieokreślona kolejność obliczania (efekty uboczne):** Standard C nie narzuca kolejności obliczania argumentów operatorów (np. `+`) ani argumentów wywołania funkcji.
>    ```c
>    x = f() + g();                      // Nie wiadomo, czy najpierw wykona się f(), czy g()
>    printf("%d %f\n", ++n, pow(2, n));  // BŁĄD LOGICZNY: nie wiadomo, które n trafi do pow()
>    a[i] = i++;                         // Niezdefiniowane zachowanie (UB)
>    ```

---

## 2. Typy danych, kwalifikatory i dyrektywy

### 2.1. Typy podstawowe i dopuszczalne kwalifikatory
W języku C istnieją **4 typy podstawowe**: `char`, `int`, `float`, `double`.

| Kwalifikator | `char` | `int` | `float` | `double` | Znaczenie / Uwagi |
| :--- | :---: | :---: | :---: | :---: | :--- |
| `signed` | TAK | TAK | NIE | NIE | Ze znakiem (domyślne dla `int`) |
| `unsigned` | TAK | TAK | NIE | NIE | Bez znaku (tylko wartości $\ge 0$) |
| `short` | NIE | TAK | NIE | NIE | Krótka liczba całkowita (`short int` $\equiv$ `short`) |
| `long` | NIE | TAK | NIE | TAK | Długa liczba całkowita lub `long double` |
| `const` | TAK | TAK | TAK | TAK | Obiekt tylko do odczytu (stała) |
| `volatile` | TAK | TAK | TAK | TAK | Obiekt ulotny — kompilator nie optymalizuje odczytów z pamięci (np. rejestry sprzętowe, przerwania) |

### 2.2. Rozmiary i zakresy (wg wykładu PŁ: architektura 32-bit / 16-bit)

| Typ | Rozmiar [B] | Zakres wartości |
| :--- | :---: | :--- |
| `char` | $1$ | $-128 \dots 127$ |
| `unsigned char` | $1$ | $0 \dots 255$ |
| `short` | $2$ | $-32768 \dots 32767$ |
| `unsigned short` | $2$ | $0 \dots 65535$ |
| `int` | $4$ ($2$) | $-2^{31} \dots 2^{31}-1$ ($-2^{15} \dots 2^{15}-1$) |
| `unsigned` | $4$ ($2$) | $0 \dots 2^{32}-1$ ($0 \dots 2^{16}-1$) |
| `long` | $4$ | $-2^{31} \dots 2^{31}-1$ |
| `unsigned long` | $4$ | $0 \dots 2^{32}-1$ |
| `float` | $4$ | $\pm 1.175 \cdot 10^{-38} \dots \pm 3.403 \cdot 10^{38}$ |
| `double` | $8$ | $\pm 2.225 \cdot 10^{-308} \dots \pm 1.798 \cdot 10^{308}$ |

### 2.3. Stałe symboliczne (`#define`) oraz typ `void`
* `#define NAZWA tekst_zastępujący` — dyrektywa preprocesora wykonująca podstawienie tekstowe przed kompilacją (bez średnika na końcu!).
* `void` (typ próżny):
  * `int funkcja(void);` — funkcja **nie przyjmuje żadnych parametrów**.
  * `void funkcja(int x);` — funkcja **nie zwraca żadnej wartości**.

---

## 3. Tablice jednowymiarowe, napisy i tablice wielowymiarowe

### 3.1. Zasady indeksowania i inicjalizacji zbiorczej
* Indeksy tablic w języku C **zawsze** numerowane są od `0` do `wymiar - 1`.
* Jeżeli lista inicjalizacyjna jest krótsza niż rozmiar tablicy, pozostałe elementy są automatycznie zerowane.

```c
long t[4] = {72896, 15, 6, 70800};
float ta[4] = {1.2, 5.0}; // ta[0]=1.2, ta[1]=5.0, ta[2]=0.0, ta[3]=0.0
int tt[] = {3, 6, 19};    // Kompilator sam wyznacza rozmiar: 3 elementy
```

### 3.2. Tablice znakowe (`char[]`) a łańcuchy tekstowe
Napis ujęty w cudzysłów (`"..."`) zawiera na końcu niejawny znak końca łańcucha `'\0'` (ASCII $0$). Funkcja `strlen(s)` z `<string.h>` liczy znaki **bez** `'\0'`.

```c
char t1[] = {"Tatry"};               // Rozmiar tablicy: 6 bajtów ('T','a','t','r','y','\0')
char t2[] = {'T','a','t','r','y'};   // Rozmiar tablicy: 5 bajtów (brak '\0' - to NIE jest poprawny string!)
// strlen(t1) zwróci 5.
```

### 3.3. Tablice wielowymiarowe — reguła pomijania wymiarów
Przy inicjalizacji tablicy wielowymiarowej można pominąć **wyłącznie pierwszy (skrajnie lewy) wymiar**. Wszystkie kolejne wymiary muszą być jawnie określone, aby kompilator znał skok w pamięci (rozmiar pojedynczego wiersza/podtablicy).

```c
short aa[][3] = {{3, 7, 13}, {8, 50, 71}};          // POPRAWNIE (2 wiersze po 3 elementy)
short ab[][3] = {3, 7, 13, 8, 50, 71};              // POPRAWNIE (inicjalizacja płaska)
int bbb[][2][2] = {0, 7, 8, 256, 90, 8, 675, 1};    // POPRAWNIE (tablica [2][2][2])
// int blad[][][2] = {0, 7, 8, 256, 90, 8, 675, 1}; // BŁĄD KOMPILACJI! Brak drugiego wymiaru.
```

---

## 4. Instrukcje sterujące

* **Niejednoznaczność `if ... else`:** Słowo kluczowe `else` wiąże się **zawsze z najbliższym poprzedzającym `if`**, który nie ma jeszcze własnego `else` (wcięcia w kodzie nie mają znaczenia dla kompilatora — liczą się tylko nawiasy klamrowe `{}`).
  ```c
  // Tutaj else należy do wewnętrznego if (a > b)!
  if (a != 0 && b != 0)
      if (a > b)
          x = 4 * a;
      else
          x = 4 * b;
  ```
* **Pętla `for` jako `while`:**
  `for (wyr1; wyr2; wyr3) instrukcja` jest równoważna:
  ```c
  wyr1;
  while (wyr2) {
      instrukcja
      wyr3;
  }
  ```
* **`switch (wyrażenie)`:** Wymaga wyrażenia typu całkowitego (lub `char`) oraz stałych etykiet `case stała:`. Brak `break;` powoduje przejście do kolejnej gałęzi (*fall-through*).
* **`break` vs `continue` vs `goto`:**
  * `break` — natychmiast przerywa wykonywanie **najbardziej wewnętrznej** pętli (`for`, `while`, `do-while`) lub instrukcji `switch`.
  * `continue` — przerywa bieżącą iterację pętli i przechodzi bezpośrednio do kolejnego kroku (w pętli `for` wykonuje najpierw `wyrażenie3`, a potem sprawdza warunek `wyrażenie2`).
  * `goto etykieta;` — skok bezwarunkowy (np. do wyjścia z głęboko zagnieżdżonych pętli); w programowaniu strukturalnym **niezalecany**.

---

## 5. Funkcje, zasięg zmiennych, klasy pamięci i pliki `.h`

### 5.1. Deklaracja a definicja oraz organizacja wieloplikowa
* **Deklaracja:** Informuje kompilator o nazwie, typie i klasie obiektu, ale **nie przydziela** pamięci (np. prototyp funkcji `int potega(int, int);` lub deklaracja zmiennej zewnętrznej `extern int b;`).
* **Definicja:** Jest deklaracją, która **dodatkowo rezerwuje miejsce w pamięci** (np. `int b = 3;` lub ciało funkcji).

> [!danger] Złota zasada plików nagłówkowych (`.h`)
> W plikach nagłówkowych wolno umieszczać **prototypy funkcji**, **deklaracje zmiennych zewnętrznych (`extern`)**, definicje stałych `#define` oraz definicje typów `typedef`.
> **W plikach nagłówkowych NIE WOLNO umieszczać definicji zmiennych!** (Spowodowałoby to błąd wielokrotnej definicji przy dołączeniu `.h` do kilku plików `.c`).

### 5.2. Cztery klasy pamięci w języku C
1. **`auto`**: Domyślna klasa dla zmiennych lokalnych (wewnętrznych). Tworzone przy wejściu do bloku, niszczone przy wyjściu (wartość początkowa nieokreślona — śmieci).
2. **`register`**: Sugestia dla kompilatora, aby przechowywać zmienną lokalną w rejestrze procesora (szybszy dostęp). Nie można pobierać adresu takiej zmiennej operatorem `&`.
3. **`static`**:
   * Dla **zmiennej lokalnej** (wewnątrz funkcji): zmienna jest inicjalizowana tylko raz i **zachowuje swoją wartość pomiędzy kolejnymi wywołaniami funkcji** (widoczna nadal tylko lokalnie).
   * Dla **zmiennej globalnej lub funkcji**: ogranicza widoczność wyłącznie do bieżącego pliku źródłowego `.c`.
   * *Uwaga z wykładu:* Zmiennymi statycznymi w sensie czasu życia są wszystkie zmienne zewnętrzne (globalne) oraz zmienne wewnętrzne zdefiniowane ze słowem `static`.
4. **`extern`**: Deklaruje odwołanie do zmiennej globalnej zdefiniowanej w innym miejscu (np. w innym pliku `.c`).

### 5.3. Przesłanianie nazw i przekazywanie tablic do funkcji
* **Przesłanianie:** Zmienna lokalna lub parametr funkcji o tej samej nazwie co zmienna globalna **przesłania** ją wewnątrz swojego bloku.
* **Przekazywanie tablic:** Nazwa tablicy przekazana jako argument funkcji przekazuje adres jej pierwszego elementu. Oznacza to, że funkcja (np. `void reverse(char s[])`) operuje bezpośrednio na oryginale i **modyfikuje tablicę wywołującego w miejscu**.

---

## 6. Wskaźniki i arytmetyka wskaźników

* **Wskaźnik** to zmienna przechowująca **adres** innego obiektu w pamięci.
* Operator `&` pobiera adres zmiennej; operator `*` (wyłuskanie/dereferencja) odwołuje się do wartości pod wskazywanym adresem.

```c
int x, a = 1, b = 2;
int *p;

p = &a;  x = *p;    // x = 1 (p wskazuje na a)
*p = 0;  x = a;     // x = 0 (modyfikacja *p zmieniła wartość a na 0!)
p = &b;  x *= *p;   // x = 0 * 2 = 0 (p wskazuje teraz na b)
x = *p;             // x = 2
x = *p / 2;         // x = 2 / 2 = 1
```

### Arytmetyka wskaźników na tablicach
Dla `int a[5]; int *p = a;` (czyli `p = &a[0]`):
* `p + i` wskazuje na `i`-ty element tablicy (adres przesuwa się o $i \cdot \text{sizeof(int)}$ bajtów).
* `*(p + i)` oraz `*(a + i)` są całkowicie równoważne zapisowi `a[i]`.
* **Odejmowanie wskaźników:** Jeżeli `cp` i `lp` wskazują na elementy tej samej tablicy (np. początek i znak `'\0'` napisu), to `lp - cp` zwraca **liczbę elementów** pomiędzy nimi (długość napisu).
* **Uwaga na priorytet `*(w++)`:** Ponieważ `++` przyrostkowy i `*` jednoargumentowy mają ten sam priorytet i **łączność prawostronną**, zapis `*(w++)` najpierw pobiera wartość `*w`, a dopiero potem przesuwa wskaźnik `w` na kolejny element tablicy.

---

## 7. Przegląd algorytmów obowiązkowych z wykładu

1. **Potęgowanie binarne (`potega1`):** Oblicza $x^n$ w czasie logarytmicznym. Dopóki wykładnik $m \neq 0$: jeśli $m$ jest nieparzyste (`m % 2 == 1`), mnoży wynik `y *= z`; następnie dzieli wykładnik całkowitoliczbowo `m = m / 2` i podnosi podstawę do kwadratu `z = z * z`.
2. **Rekurencyjny algorytm Euklidesa (`NWD`):** Oblicza resztę `r = x % y`. Jeśli `r == 0`, wynikiem jest `y`; w przeciwnym razie wywołuje rekurencyjnie `NWD(y, r)`.
3. **Sortowanie bąbelkowe (`sort_b`):** Porównuje sąsiednie elementy `a[i] > a[i+1]` i zamienia je miejscami.
   * **Własność kluczowa:** Po $k$ przebiegach na **ostatnich $k$ pozycjach** znajdują się już docelowe (największe) elementy ciągu.
   * **Zastosowanie:** Zalecane do sprawdzania, czy ciąg jest posortowany, oraz do porządkowania ciągów prawie posortowanych (gdy uporządkowanie zakłócono tylko na kilku pozycjach).
4. **Sortowanie szybkie (`sort_s` — Quick Sort):** Sortowanie przez podział względem elementu wzorcowego (pivota) `w = a[(l + p) / 2]`. Wskaźnik/indeks lewy `i` szuka elementu $\ge w$, prawy `j` szuka elementu $\le w$, po czym następuje zamiana i rekurencyjne wywołanie dla podprzedziałów `(l, j)` oraz `(i, p)`.

---

## 8. Test kontrolny (A / B / C / D)

### Pytanie 1
Dany jest kod:
```c
int a = 10;
double b = 3.0;
```
Jaki typ ma wyrażenie `a = b / 2` oraz jaką wartość przyjmie zmienna `a`?
* **A)** typ `double`, wartość `1.5`
* **B)** typ `int`, wartość `1`
* **C)** typ `double`, wartość `1`
* **D)** typ `int`, wartość `2`

> [!tip]- Rozwiązanie Pytania 1
> **Poprawna odpowiedź: B.** Wyrażenie zawierające operator przypisania `=` przyjmuje typ zmiennej po lewej stronie (`int a`). Prawa strona `b / 2` daje `1.5` (`double`), co przy przypisaniu do `int` zostaje obcięte do `1`.

### Pytanie 2
Która z poniższych deklaracji z jednoczesną inicjalizacją jest **niepoprawna składniowo** w języku C?
* **A)** `short aa[][3] = {3, 7, 13, 8, 50, 71};`
* **B)** `int bbb[][2][2] = {0, 7, 8, 256, 90, 8, 675, 1};`
* **C)** `int bbb[][][2] = {0, 7, 8, 256, 90, 8, 675, 1};`
* **D)** `float ta[4] = {1.2, 5.0};`

> [!tip]- Rozwiązanie Pytania 2
> **Poprawna odpowiedź: C.** W tablicy wielowymiarowej można pominąć wyłącznie pierwszy wymiar (`bbb[][2][2]`). Pominięcie drugiego wymiaru uniemożliwia kompilatorowi obliczenie adresów elementów.

### Pytanie 3
Co wypisze poniższy fragment kodu?
```c
int a = 0, b = 5, x = 10;
if (a != 0)
    if (b > 0)
        x = 1;
else
    x = 2;
printf("%d", x);
```
* **A)** `1`
* **B)** `2`
* **C)** `10`
* **D)** Błąd kompilacji (niejednoznaczne `else`)

> [!tip]- Rozwiązanie Pytania 3
> **Poprawna odpowiedź: C.** Mimo mylącego wcięcia, klauzula `else` wiąże się zawsze z najbliższym `if` (czyli `if (b > 0)`). Ponieważ zewnętrzny warunek `a != 0` jest fałszywy, blok wewnętrzny wraz z `else` w ogóle się nie wykonuje, a `x` pozostaje równe `10`.

### Pytanie 4
Która kombinacja kwalifikatora i typu podstawowego jest **niedozwolona** w języku C?
* **A)** `long double`
* **B)** `unsigned char`
* **C)** `short float`
* **D)** `volatile int`

> [!tip]- Rozwiązanie Pytania 4
> **Poprawna odpowiedź: C.** Kwalifikator `short` można łączyć wyłącznie z typem `int` (`short int` / `short`). Typ `float` nie przyjmuje kwalifikatorów rozmiaru ani znaku (jedynie `const` i `volatile`).

### Pytanie 5
Co jest prawdą o plikach nagłówkowych (`.h`) oraz różnicy między deklaracją a definicją w języku C?
* **A)** Definicja nie rezerwuje pamięci, a deklaracja rezerwuje pamięć.
* **B)** W plikach nagłówkowych można umieszczać prototypy funkcji oraz deklaracje `extern`, ale nie wolno umieszczać definicji zmiennych.
* **C)** W plikach nagłówkowych należy umieszczać definicje zmiennych globalnych współdzielonych między plikami `.c`.
* **D)** Prototyp funkcji jest definicją funkcji.

> [!tip]- Rozwiązanie Pytania 5
> **Poprawna odpowiedź: B.** Definicja przydziela pamięć, deklaracja jedynie informuje o istnieniu i typie obiektu. Umieszczenie definicji zmiennej w pliku `.h` spowoduje błąd linkera przy dołączeniu go do wielu plików źródłowych.

### Pytanie 6
W algorytmie sortowania bąbelkowego po wykonaniu $k$ pełnych przebiegów przez tablicę $n$-elementową (sortowanie niemalejące):
* **A)** Pierwsze $k$ pozycji tablicy zawiera najmniejsze elementy w ostatecznej kolejności.
* **B)** Ostatnie $k$ pozycji tablicy zawiera właściwe (największe) elementy ciągu, podczas gdy wcześniejsze nie muszą być jeszcze uporządkowane.
* **C)** Tablica jest podzielona względem elementu środkowego `w = a[(l+p)/2]`.
* **D)** Liczba wykonanych zamian w każdym przebiegu wynosi dokładnie $n - k$.

> [!tip]- Rozwiązanie Pytania 6
> **Poprawna odpowiedź: B.** W każdym przebiegu największy z nieuporządkowanych elementów „wypływa” na koniec nieposortowanej części tablicy.

### Pytanie 7
Dane są deklaracje: `char tekst[] = {"Tatry"};` oraz `char litery[] = {'T', 'a', 't', 'r', 'y'};`. Jakie są rozmiary (`sizeof`) tych tablic?
* **A)** `sizeof(tekst) == 5`, `sizeof(litery) == 5`
* **B)** `sizeof(tekst) == 6`, `sizeof(litery) == 5`
* **C)** `sizeof(tekst) == 6`, `sizeof(litery) == 6`
* **D)** `sizeof(tekst) == 5`, `sizeof(litery) == 6`

> [!tip]- Rozwiązanie Pytania 7
> **Poprawna odpowiedź: B.** Inicjalizacja łańcuchem w cudzysłowie `"Tatry"` dopisuje na końcu znak `'\0'` (łącznie 6 bajtów), podczas gdy lista znaków w nawiasach klamrowych tworzy tablicę dokładnie 5-elementową.

### Pytanie 8
Co oznacza zapis `*(w++)` przy założeniu `int tab[5] = {10, 20, 30, 40, 50}; int *w = tab;`?
* **A)** Zwiększa wartość `tab[0]` o $1$ (wynik `11`).
* **B)** Najpierw przesuwa wskaźnik `w` na `tab[1]`, a następnie zwraca `20`.
* **C)** Zwraca wartość `tab[0]` (`10`), a następnie przesuwa wskaźnik `w` na `tab[1]`.
* **D)** Powoduje błąd kompilacji bez dodatkowych nawiasów.

> [!tip]- Rozwiązanie Pytania 8
> **Poprawna odpowiedź: C.** Zarówno `++` przyrostkowy, jak i `*` jednoargumentowy mają łączność prawostronną. Operator `w++` zwraca stary adres (`&tab[0]`) dla operatora `*`, a jako efekt uboczny inkrementuje wskaźnik `w` o `sizeof(int)`.

---

## 9. Fiszki — Spaced Repetition (`#flashcards/jezyk-c`)

> [!info] Konfiguracja wtyczki Spaced Repetition w Obsidianie
> Fiszki poniżej używają domyślnego separatora jednoliniowego `::` oraz wieloliniowego `?` wtyczki **Obsidian Spaced Repetition** (tag w YAML: `#flashcards/jezyk-c`). Możesz od razu rozpocząć powtórki z bocznego panelu wtyczki.

### Fiszki jednoliniowe (`::`)
Co w języku C oznacza wartość logiczna wyrażenia równa `0`, a co wartość niezerowa? :: `0` oznacza **fałsz**, natomiast dowolna wartość **niezerowa** oznacza **prawdę**.
Jakie wartości zwracają operatory relacji (`>`, `<`, `==`, `!=`) oraz logiczne (`!`, `&&`, `||`) w języku C? :: Zawsze `1` (prawda) albo `0` (fałsz).
Jaki typ ma wyrażenie zawierające instrukcję przypisania, np. `a = b * c` (gdzie `int a; double b, c;`)? :: Typ zmiennej po lewej stronie przypisania (w tym przypadku `int`).
Wymień wszystkie grupy operatorów w języku C posiadające **łączność prawostronną**. :: 1. Jednoargumentowe (`! ~ ++ -- + - * & (typ) sizeof`), 2. Operator warunkowy (`?:`), 3. Operatory przypisania (`= += -= *= /= %= ^= |= <<= >>=`).
Dlaczego wyrażenie `printf("%d %f\n", ++n, pow(2, n));` zawiera błąd związany z efektami ubocznymi? :: Ponieważ język C **nie określa kolejności obliczania argumentów funkcji** — nie wiadomo, czy `pow(2, n)` otrzyma wartość `n` przed czy po inkrementacji.
Wymień wszystkie kwalifikatory, które można zastosować z typem `float` w języku C. :: Wyłącznie `const` oraz `volatile` (nie wolno używać `signed`, `unsigned`, `short`, `long`).
Czym różni się kwalifikator `volatile` od `const`? :: `const` zabrania modyfikacji obiektu (stała), a `volatile` informuje kompilator, że wartość obiektu może zmieniać się niezależnie od kodu (np. sprzętowo) i musi być za każdym razem odczytywana z pamięci.
<!--SR:!2026-12-09,0,230-->
Co oznaczają zapisy `int f(void);` oraz `void f(int);`? :: `int f(void);` — funkcja **nie przyjmuje parametrów**; `void f(int);` — funkcja **nie zwraca żadnej wartości**.
Jaki rozmiar w bajtach ma tablica `char s[] = {"Tatry"};` i dlaczego? :: **6 bajtów** — oprócz 5 znaków słowa `"Tatry"` kompilator automatycznie dopisuje na końcu znak `'\0'`.
Które wymiary można pominąć podczas inicjalizacji tablicy wielowymiarowej w języku C? :: Wyłącznie **pierwszy** (skrajnie lewy) wymiar; wszystkie kolejne wymiary muszą być podane jawnie.
Z którym `if` wiąże się klauzula `else` przy braku nawiasów klamrowych `{}`? :: Zawsze z **najbliższym poprzedzającym `if`**, który nie ma jeszcze własnego `else`.
Czym różni się instrukcja `break` od `continue` wewnątrz pętli? :: `break` całkowicie przerywa działanie pętli (lub `switch`), natomiast `continue` kończy tylko bieżącą iterację i przechodzi do następnego kroku pętli.
Jaka jest zasadnicza różnica między **deklaracją** a **definicją** w języku C? :: **Deklaracja** określa nazwę, typ i klasę obiektu bez rezerwacji pamięci, natomiast **definicja** dodatkowo przydziela obiektowi miejsce w pamięci.
Czego **nie wolno** umieszczać w plikach nagłówkowych (`.h`)? :: **Definicji zmiennych** (wolno umieszczać m.in. prototypy funkcji oraz deklaracje zmiennych zewnętrznych `extern`).
Wymień cztery klasy pamięci w języku C. :: `auto`, `register`, `static`, `extern`.
Jak zachowuje się zmienna lokalna zdefiniowana ze słowem kluczowym `static`? :: Jest inicjalizowana tylko raz i **zachowuje swoją wartość pomiędzy kolejnymi wywołaniami funkcji** (zachowując zasięg lokalny).
Co zwraca odejmowanie dwóch wskaźników `lp - cp` wskazujących na elementy tej samej tablicy? :: **Liczbę elementów** znajdujących się pomiędzy tymi wskaźnikami (a nie różnicę bajtów).
Jaką niezmienniczą własność ma sortowanie bąbelkowe po $k$ przebiegach? :: Na **ostatnich $k$ pozycjach** tablicy znajdują się już właściwe (docelowe) elementy ciągu.
Kiedy szczególnie zaleca się stosowanie algorytmu sortowania bąbelkowego? :: Do sprawdzania, czy ciąg jest uporządkowany, oraz gdy spodziewamy się niewielkiej liczby przestawień (ciąg prawie posortowany).

### Fiszki wieloliniowe (`?`)
Prześledź krok po kroku wartości zmiennej `x` dla poniższego kodu:
```c
int x, a = 1, b = 2;
int *p;
p = &a;  x = *p;
*p = 0;  x = a;
p = &b;  x *= *p;
x = *p / 2;
```
?
1. `p = &a; x = *p;` $\rightarrow$ `x = 1`
2. `*p = 0; x = a;` $\rightarrow$ `x = 0` (modyfikacja przez wskaźnik zmienia `a` na `0`)
3. `p = &b; x *= *p;` $\rightarrow$ `x = 0 * 2 = 0`
4. `x = *p / 2;` $\rightarrow$ `x = 2 / 2 = 1`

Jaka jest równoważna postać pętli `for (wyrażenie1; wyrażenie2; wyrażenie3) instrukcja` zapisana za pomocą pętli `while`?
?
```c
wyrażenie1;
while (wyrażenie2) {
    instrukcja
    wyrażenie3;
}
```
*(Uwaga: jeśli w `instrukcja` wystąpi `continue`, `wyrażenie3` nadal zostanie wykonane przed ponownym sprawdzeniem `wyrażenie2`).*

Jak działa algorytm potęgowania binarnego `potega1(int x, int n)` z wykładu?
?
Inicjalizuje `z = x; y = 1; m = n;` i w pętli `while (m != 0)` wykonuje:
1. `if (m % 2 == 1) y = y * z;` (gdy wykładnik nieparzysty, domnaża aktualną potęgę podstawy),
2. `m = m / 2;` (dzielenie całkowite wykładnika przez 2),
3. `z = z * z;` (podniesienie podstawy do kwadratu).
Po zakończeniu pętli zwraca `y`.