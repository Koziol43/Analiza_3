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
# Zadanie z treścią - Maksymalizacja pola trójkąta

> [!abstract] Treść zadania (Lista 2, zad. 14)
> Spośród wszystkich trójkątów o danym obwodzie $2p$ ($p > 0$) znaleźć ten, który ma największe pole.
> *Wskazówka: skorzystaj ze wzoru Herona $P = \sqrt{p(p - a)(p - b)(p - c)}$*.

> [!info] Model matematyczny i dziedzina (nierówność trójkąta)
> - **Eliminacja pierwiastka i stałej $p > 0$:** ponieważ funkcja $u \mapsto \sqrt{pu}$ jest ściśle rosnąca dla $u \geqslant 0$, pole $P$ osiąga maksimum w tym samym punkcie co funkcja:
>   $$f(a, b) = (p - a)(p - b)(p - c)$$
> - **Eliminacja trzeciego boku:** z warunku $a + b + c = 2p$ mamy $c = 2p - a - b$, czyli $p - c = a + b - p$, stąd:
>   $$f(a, b) = (p - a)(p - b)(a + b - p)$$
> - **Dziedzina otwarta (trójkąt w $\mathbb{R}^2$):** z nierówności trójkąta każdy z czynników jest ostro dodatni ($p - a > 0$, $p - b > 0$, $a + b - p > 0$):
>   $$D = \{(a, b) \in \mathbb{R}^2 : a < p, \; b < p, \; a + b > p\}$$

> [!warning] Pułapki kolokwialne
> - **Nie rozpisuj iloczynu $(p - a)(p - b)(a + b - p)$ na wielomian sześciu wyrazów:** liczenie pochodnych wprost ze wzoru na pochodną iloczynu daje od razu postać czynnikową $(p - b)(2p - 2a - b) = 0$, z której natychmiast odczytujesz rozwiązanie.
> - **Uzasadnienie maksimum globalnego:** domknij trójkąt $D$ do zbioru zwartego $\overline{D} = \{a \leqslant p, \; b \leqslant p, \; a + b \geqslant p\}$ — na całym brzegu $\partial \overline{D}$ (trójkąt zdegenerowany) zachodzi $f = 0$, a we wnętrzu $f > 0$.

> [!tip]- Dwa krótsze sposoby (AM-GM oraz skrót z Twierdzenia Weierstrassa)
> - **Skrót bez macierzy Hessa (Tw. Weierstrassa):** na zwartym trójkącie $\overline{D}$ ciągła funkcja $f$ osiąga wartość największą; ponieważ $f = 0$ na całym brzegu i $f > 0$ we wnętrzu, maksimum globalne musi leżeć w jedynym punkcie stacjonarnym $P_0 = \left(\frac{2}{3}p, \frac{2}{3}p\right)$.
> - **Nierówność AM-GM (3 linijki):** dla dodatnich liczb $p - a, p - b, p - c$ o sumie $(p - a) + (p - b) + (p - c) = 3p - 2p = p$ zachodzi:
>   $$\sqrt[3]{(p - a)(p - b)(p - c)} \leqslant \frac{p}{3} \implies P = \sqrt{p(p-a)(p-b)(p-c)} \leqslant \frac{\sqrt{3}}{9}p^2$$
>   z równością wtedy i tylko wtedy, gdy $p - a = p - b = p - c \iff a = b = c = \frac{2}{3}p$.

> [!example]- Pełne rozwiązanie krok po kroku (rachunek różniczkowy + macierz Hessa)
> **1. Ułożenie funkcji celu i dziedziny:**
> Podstawiając $c = 2p - a - b$ do podpierwiastkowej części wzoru Herona (pomijając stały czynnik $p > 0$), maksymalizujemy:
> $$f(a, b) = (p - a)(p - b)(a + b - p)$$
> na otwartym trójkącie $D = \{(a, b) \in \mathbb{R}^2 : a < p, \; b < p, \; a + b > p\}$.
>
> **2. Warunek konieczny (punkty stacjonarne w $D$):**
> $$\frac{\partial f}{\partial a} = (p - b)\big[(-1)(a + b - p) + (p - a)\cdot 1\big] = (p - b)(2p - 2a - b)$$
> $$\frac{\partial f}{\partial b} = (p - a)\big[(-1)(a + b - p) + (p - b)\cdot 1\big] = (p - a)(2p - a - 2b)$$
> Ponieważ w $D$ mamy $p - a > 0$ oraz $p - b > 0$, układ $\nabla f(a, b) = \vec{0}$ sprowadza się do:
> $$\begin{cases} 2p - 2a - b = 0 \\ 2p - a - 2b = 0 \end{cases} \implies a = b = \frac{2}{3}p$$
> Punkt $P_0 = \left(\dfrac{2}{3}p, \dfrac{2}{3}p\right)$ spełnia nierówności dziedziny ($\frac{2}{3}p < p$ oraz $\frac{4}{3}p > p$), a trzeci bok wynosi $c = 2p - \frac{4}{3}p = \frac{2}{3}p$.
>
> **3. Warunek wystarczający (macierz Hessa i Kryterium Sylvestera):**
> $$\frac{\partial^2 f}{\partial a^2} = -2(p - b), \qquad \frac{\partial^2 f}{\partial b^2} = -2(p - a), \qquad \frac{\partial^2 f}{\partial a \partial b} = -3p + 2a + 2b$$
> W punkcie $P_0 = \left(\frac{2}{3}p, \frac{2}{3}p\right)$ otrzymujemy (dla $p > 0$):
> $$H_f(P_0) = \begin{bmatrix} -\frac{2}{3}p & -\frac{1}{3}p \\[4pt] -\frac{1}{3}p & -\frac{2}{3}p \end{bmatrix} \implies M_1 = -\frac{2}{3}p < 0, \quad M_2 = \frac{4}{9}p^2 - \frac{1}{9}p^2 = \frac{1}{3}p^2 > 0$$
> Macierz jest ujemnie określona, więc $P_0$ jest **maksimum lokalnym właściwym**.
>
> **4. Uzasadnienie maksimum globalnego:**
> Rozważamy $f$ na domkniętym trójkącie $\overline{D} = \{(a, b) \in \mathbb{R}^2 : a \leqslant p, \; b \leqslant p, \; a + b \geqslant p\}$. Ponieważ $\overline{D}$ jest zwarty, a $f$ ciągła, z Twierdzenia Weierstrassa osiąga na $\overline{D}$ wartość największą. Na całym brzegu $\partial \overline{D}$ zachodzi $f = 0$, a we wnętrzu $f > 0$, więc maksimum globalne osiągane jest w jedynym punkcie stacjonarnym $P_0$.
>
> **Odpowiedź:** Spośród wszystkich trójkątów o obwodzie $2p$ największe pole ma **trójkąt równoboczny** o boku długości **$a = b = c = \dfrac{2}{3}p$** (jego pole wynosi $P_{\max} = \dfrac{\sqrt{3}}{9}p^2$).

---

← [[Zadanie z treścią - Minimalna odległość|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Kostka N-wymiarowa i jej objętość|Następna]] →
