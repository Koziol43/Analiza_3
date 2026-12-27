---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - optymalizacja
  - ekstrema
  - lista2
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Ekstremum lokalne]]"
  - "[[Definicja - Wartość najmniejsza i największa funkcji na zbiorze]]"
  - "[[Schemat - Wyznaczanie wartości najmniejszej i największej na obszarze domkniętym]]"
---
# Zadanie z treścią - Podział liczby

> [!abstract] Treść zadania (Lista 2, zad. 10)
> Rozłożyć liczbę $8$ na sumę czterech liczb nieujemnych tak, aby suma ich kwadratów była najmniejsza.

> [!info] Model matematyczny i strategia
> - **Zmienne:** niech $x, y, z, t \geqslant 0$ oznaczają szukane liczby. Z warunku $x + y + z + t = 8$ wyznaczamy czwartą zmienną: $t = 8 - x - y - z$.
> - **Funkcja celu (3 zmienne):**
>   $$f(x, y, z) = x^2 + y^2 + z^2 + (8 - x - y - z)^2$$
> - **Dziedzina zwarta (czworościan domknięty w $\mathbb{R}^3$):**
>   $$D = \{(x, y, z) \in \mathbb{R}^3 : x \geqslant 0, \; y \geqslant 0, \; z \geqslant 0, \; x + y + z \leqslant 8\}$$
> - **Gwarancja istnienia minimum globalnego:** zbiór $D$ jest domknięty i ograniczony (zwarty), a wielomian $f$ jest ciągły — z [[Definicja - Wartość najmniejsza i największa funkcji na zbiorze|Twierdzenia Weierstrassa]] $f$ osiąga na $D$ swoją wartość najmniejszą.

> [!warning] Pułapki kolokwialne
> - **Nie zapominaj o warunku nieujemności ($x, y, z, t \geqslant 0$):** formalnie ogranicza on dziedzinę do zwartego czworościanu $D$ (a nie całego $\mathbb{R}^3$), dzięki czemu samo wykazanie minimum lokalnego nie wystarcza bez uzasadnienia minimum globalnego (lub porównania z brzegiem).
> - **Odpowiedź ma podać wszystkie cztery liczby**, a nie tylko $(x, y, z) = (2, 2, 2)$ — dopisz jawnie $t = 2$ oraz najmniejszą wartość sumy kwadratów ($16$).

> [!tip]- Szybki skrót bez rachunku różniczkowego (nierówność między średnimi)
> Z nierówności między średnią kwadratową a arytmetyczną dla liczb $x, y, z, t$:
> $$\sqrt{\frac{x^2 + y^2 + z^2 + t^2}{4}} \geqslant \frac{x + y + z + t}{4} = \frac{8}{4} = 2 \implies x^2 + y^2 + z^2 + t^2 \geqslant 16$$
> Równość zachodzi wtedy i tylko wtedy, gdy $x = y = z = t = 2$. *(Na kolokwium z Analizy 3 stosuj jednak pełny rachunek różniczkowy poniżej).*

> [!example]- Pełne rozwiązanie krok po kroku (gotowe na kolokwium)
> **1. Sformułowanie zadania na zbiorze zwartym:**
> Szukamy minimum funkcji $f(x, y, z) = x^2 + y^2 + z^2 + (8 - x - y - z)^2$ na zwartym czworościanie $D = \{(x, y, z) \in \mathbb{R}^3 : x \geqslant 0, \; y \geqslant 0, \; z \geqslant 0, \; x + y + z \leqslant 8\}$. Z Twierdzenia Weierstrassa funkcja $f$ osiąga na $D$ wartość najmniejszą.
>
> **2. Punkt stacjonarny we wnętrzu $\operatorname{int} D$ ($x, y, z > 0, \; x + y + z < 8$):**
> Przyrównujemy pierwsze pochodne cząstkowe do zera:
> $$\begin{cases} f_x = 2x - 2(8 - x - y - z) = 0 \implies 2x + y + z = 8 \\ f_y = 2y - 2(8 - x - y - z) = 0 \implies x + 2y + z = 8 \\ f_z = 2z - 2(8 - x - y - z) = 0 \implies x + y + 2z = 8 \end{cases}$$
> Odejmując drugie równanie od pierwszego, dostajemy $x - y = 0 \implies x = y$. Odejmując trzecie od drugiego, dostajemy $y = z$. Podstawiając $y = x$ i $z = x$ do pierwszego równania:
> $$4x = 8 \implies x = 2, \quad y = 2, \quad z = 2$$
> Punkt $P_0 = (2, 2, 2)$ należy do wnętrza $\operatorname{int} D$, a czwarta liczba wynosi $t = 8 - 2 - 2 - 2 = 2$. Wartość funkcji: $f(2, 2, 2) = 2^2 + 2^2 + 2^2 + 2^2 = \mathbf{16}$.
>
> **3. Macierz Hessa i Kryterium Sylvestera:**
> $$H_f(2, 2, 2) = \begin{bmatrix} 4 & 2 & 2 \\ 2 & 4 & 2 \\ 2 & 2 & 4 \end{bmatrix}$$
> Minory wiodące:
> $$M_1 = 4 > 0, \qquad M_2 = \det\begin{bmatrix} 4 & 2 \\ 2 & 4 \end{bmatrix} = 12 > 0, \qquad M_3 = \det H_f = 32 > 0$$
> Macierz jest dodatnio określona, więc w $P_0$ funkcja ma **minimum lokalne właściwe**.
>
> **4. Weryfikacja brzegu $\partial D$ (minimum globalne):**
> Jeśli którakolwiek z czterech liczb (np. $t$) jest równa $0$, to suma trzech pozostałych wynosi $8$, a suma ich kwadratów jest z nierówności między średnimi nie mniejsza niż $\frac{8^2}{3} = 21\frac{1}{3} > 16$ (lub równoważnie: $f$ jest funkcją ściśle wypukłą, więc jedyne minimum lokalne we wnętrzu jest minimum globalnym).
>
> **Odpowiedź:** Liczbę $8$ należy rozłożyć na sumę czterech równych liczb: **$2 + 2 + 2 + 2$** (najmniejsza suma kwadratów wynosi **$16$**).

---

← [[Schemat - Wyznaczanie ekstremów warunkowych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie z treścią - Paczka kurierska|Następna]] →
