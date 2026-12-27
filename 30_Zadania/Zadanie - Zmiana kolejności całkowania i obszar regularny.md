---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - calka_podwojna
  - obszar_normalny
  - fubiniego
  - lista3
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiór normalny i regularny]]"
  - "[[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
  - "[[Listy zadań]]"
---
# Zadanie - Zmiana kolejności całkowania i obszar regularny

> [!abstract] Treść zadania (klasyk egzaminacyjny + Lista 3, zad. 2.4)
> 1. Obliczyć całkę iterowaną przez zmianę kolejności całkowania:
>    $$I = \int_0^1 \left( \int_y^1 e^{x^2} \, dx \right) dy$$
> 2. Obliczyć całkę $\displaystyle\iint_D (x + 2y)\,dx\,dy$, gdzie $D$ jest trójkątem o wierzchołkach $A(0, 0)$, $B(4, 2)$, $C(2, 4)$ *(Lista 3, zad. 2.4)*.

> [!info] Narzędzia i strategia
> - **Zadanie 1:** funkcja $e^{x^2}$ nie ma elementarnej funkcji pierwotnej względem $x$ — musimy odczytać obszar $D$ z granic całkowania, opisać go jako obszar normalny względem $OX$ (zamiast $OY$) i skorzystać z [[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności|Twierdzenia Fubiniego]].
> - **Zadanie 2:** trójkąt $ABC$ nie jest prostokątem ani nie ma boków równoległych do osi — jest obszarem **regularnym**, który rozbijamy na dwa obszary normalne względem $OX$ w punkcie $x = 2$.

> [!warning] Pułapki rachunkowe
> - **Nie wolno zamienić tylko samych symboli granic** ($\int_0^1 \int_y^1 \neq \int_y^1 \int_0^1$) — granice całki zewnętrznej muszą być zawsze **stałymi liczbami**, więc obszar trzeba najpierw narysować i opisać na nowo!
> - W trójkącie $ABC$ wyznacz dokładne równania wszystkich trzech boków i sprawdź, który bok leży wyżej na przedziale $[0, 2]$, a który na $[2, 4]$.

> [!tip]- Wskazówka
> W zadaniu 1 nierówności $0 \leqslant y \leqslant 1$ oraz $y \leqslant x \leqslant 1$ opisują trójkąt $0 \leqslant y \leqslant x \leqslant 1$. Po odwróceniu kolejności dostajesz $0 \leqslant x \leqslant 1$ oraz $0 \leqslant y \leqslant x$, dzięki czemu w całce zewnętrznej pojawi się czynnik $x \cdot e^{x^2}$!

> [!example]- Pełne rozwiązanie krok po kroku
> **Zadanie 1:**
> 1. **Odczytanie obszaru $D$:** z granic $0 \leqslant y \leqslant 1$ i $y \leqslant x \leqslant 1$ mamy trójkąt ograniczony prostymi $y = 0$, $x = 1$ oraz $y = x$.
> 2. **Nowy opis (normalny względem $OX$):** $D = \{(x, y) : 0 \leqslant x \leqslant 1, \; 0 \leqslant y \leqslant x\}$.
> 3. **Całkowanie (Tw. Fubiniego):**
>    $$I = \int_0^1 \left(\int_0^x e^{x^2}\,dy\right) dx = \int_0^1 x e^{x^2}\,dx = \left[\frac{1}{2} e^{x^2}\right]_0^1 = \mathbf{\frac{e - 1}{2}}$$
>
> **Zadanie 2 (Lista 3, zad. 2.4):**
> 1. **Równania boków trójkąta $A(0,0), \; B(4,2), \; C(2,4)$:**
>    - bok $AB$: $y = \frac{1}{2}x$,
>    - bok $AC$: $y = 2x$,
>    - bok $BC$: $y = -x + 6$.
> 2. **Podział na dwa obszary normalne względem $OX$:**
>    - $D_1 = \left\{0 \leqslant x \leqslant 2, \; \frac{1}{2}x \leqslant y \leqslant 2x\right\}$,
>    - $D_2 = \left\{2 \leqslant x \leqslant 4, \; \frac{1}{2}x \leqslant y \leqslant 6 - x\right\}$.
> 3. **Obliczenie całki po $D_1$:**
>    $$\iint_{D_1} (x + 2y)\,dx\,dy = \int_0^2 \Big[xy + y^2\Big]_{\frac{1}{2}x}^{2x}\,dx = \int_0^2 \left((2x^2 + 4x^2) - \left(\frac{1}{2}x^2 + \frac{1}{4}x^2\right)\right) dx = \int_0^2 \frac{21}{4}x^2\,dx = \left[\frac{7}{4}x^3\right]_0^2 = 14$$
> 4. **Obliczenie całki po $D_2$:**
>    $$\begin{aligned}
>    \iint_{D_2} (x + 2y)\,dx\,dy &= \int_2^4 \Big[xy + y^2\Big]_{\frac{1}{2}x}^{6-x}\,dx = \int_2^4 \left(x(6 - x) + (6 - x)^2 - \frac{3}{4}x^2\right) dx \\
>    &= \int_2^4 \left(36 - 6x - \frac{3}{4}x^2\right) dx = \left[36x - 3x^2 - \frac{1}{4}x^3\right]_2^4 \\
>    &= (144 - 48 - 16) - (72 - 12 - 2) = 80 - 58 = 22
>    \end{aligned}$$
> 5. **Suma po obszarze regularnym:** $14 + 22 = \mathbf{36}$.

> [!success]- Odpowiedź końcowa
> 1. $I = \dfrac{e - 1}{2}$, $\qquad$ 2. $\displaystyle\iint_D (x + 2y)\,dx\,dy = 36$.

---

← [[Schemat - Wyznaczanie pól, objętości i pól powierzchni całkowaniem|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Objętość bryły we współrzędnych walcowych i sferycznych|Następna]] →
