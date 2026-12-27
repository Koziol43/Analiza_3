---
typ: schemat
tags:
  - analiza3
  - schemat
  - ekstrema
  - ekstrema_lokalne
  - kryterium_sylvestera
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Ekstremum lokalne]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Schemat - Wyznaczanie macierzy Hessa]]"
---
# Algorytm: Znajdowanie ekstremów lokalnych funkcji

```mermaid
flowchart TD
    A["Wyznacz dziedzinę otwartą $$U$$<br/>i oblicz pochodne I rzędu"] --> B["Rozwiąż układ $$\nabla f(x) = \vec{0}$$<br/>i odrzuć punkty spoza $$U$$"]
    B --> C["Oblicz pochodne II rzędu<br/>i zbuduj ogólną macierz $$H_f(x)$$"]
    C --> D["Dla każdego punktu $$P_k \in U$$<br/>podstaw współrzędne do $$H_f(P_k)$$"]
    D --> E{"Policz minory wiodące<br/>$$M_1, M_2, \dots, M_N$$"}
    E -->|"Wszystkie $$\gt 0$$"| F["MINIMUM lokalne właściwe"]
    E -->|"Naprzemiennie od $$-$$:<br/>$$M_1 \lt 0,\, M_2 \gt 0,\, \dots$$"| G["MAKSIMUM lokalne właściwe"]
    E -->|"Znaki inne i wszystkie $$\neq 0$$"| H["BRAK ekstremum<br/>(punkt siodłowy)"]
    E -->|"Którykolwiek $$M_i = 0$$"| I["Nierozstrzygalne!<br/>Zbadaj znak $$f(x) - f(P_k)$$<br/>z definicji w otoczeniu $$P_k$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,C,D start
    class E dec
    class F,G ok
    class H,I warn
```

> [!abstract] Procedura 5 kroków (2D i 3D)
> 1. **Dziedzina:** wypisz otwartą dziedzinę $U$ (szczególnie gdy są logarytmy lub ułamki, jak w zad. 8e i 8f).
> 2. **Punkty stacjonarne:** rozwiąż układ $\nabla f(x) = \vec{0}$. Rozkładaj wyrażenia na czynniki (nie dziel przez zmienną, która może być równa $0$!) i odrzuć rozwiązania spoza $U$.
> 3. **Macierz Hessa:** oblicz wszystkie pochodne II rzędu i zapisz $H_f(x)$ (sprawdź symetrię $f_{xy} = f_{yx}$).
> 4. **Kryterium Sylvestera:** dla każdego punktu stacjonarnego osobno oblicz minory wiodące $M_1, M_2$ (w 3D także $M_3 = \det H_f$) i oceń określoność macierzy.
> 5. **Odpowiedź końcowa:** podaj współrzędne punktów, typ ekstremum oraz obliczoną **wartość** funkcji w każdym ekstremum.

> [!warning] Pułapki kolokwialne
> - **Dzielenie równania przez zmienną:** z równania $x^4 - x = 0$ zapisz $x(x^3 - 1) = 0$ (dwa rozwiązania: $x = 0$ oraz $x = 1$), zamiast dzielić przez $x$ i gubić punkt $(0, 0)$.
> - **Funkcje z czynnikiem wykładniczym $e^{-(x^2+y^2)}$ (zad. 8d):** ponieważ $e^{-(x^2+y^2)} > 0$ dla wszystkich $(x, y) \in \mathbb{R}^2$, przy przyrównywaniu gradientu do zera możesz od razu wyłączyć $e^{-(x^2+y^2)}$ przed nawias i podzielić przez niego równania.
> - **Błędna kolejność znaków w 3D (zad. 8g):** dla maksimum lokalnego w $\mathbb{R}^3$ musi zachodzić $M_1 < 0, \; M_2 > 0, \; M_3 < 0$. Jeśli wyjdzie $M_1 < 0, \; M_2 < 0, \; M_3 > 0$, macierz jest **nieokreślona** i ekstremum nie ma!

> [!example]- Lista 2, zad. 8c i 8g – Rozwiązania wzorcowe (2D oraz 3D)
> - **Zad. 8c) $f(x, y) = 3xy - x^3 - y^3$ ($U = \mathbb{R}^2$):**
>   1. **Punkty stacjonarne:**
>      $$\begin{cases} f_x = 3y - 3x^2 = 0 \implies y = x^2 \\ f_y = 3x - 3y^2 = 0 \implies x = y^2 \end{cases} \implies x = x^4 \implies x(x^3 - 1) = 0$$
>      Otrzymujemy dwa punkty: $P_1 = (0, 0)$ oraz $P_2 = (1, 1)$.
>   2. **Macierz Hessa:**
>      $$H_f(x, y) = \begin{bmatrix} -6x & 3 \\ 3 & -6y \end{bmatrix}$$
>   3. **Badanie punktów:**
>      - W $P_1(0, 0)$: $H_f(0, 0) = \begin{bmatrix} 0 & 3 \\ 3 & 0 \end{bmatrix}$, $\det H_f(0, 0) = -9 < 0 \implies$ **brak ekstremum** (punkt siodłowy).
>      - W $P_2(1, 1)$: $H_f(1, 1) = \begin{bmatrix} -6 & 3 \\ 3 & -6 \end{bmatrix}$, $M_1 = -6 < 0$, $M_2 = 36 - 9 = 27 > 0 \implies$ **maksimum lokalne właściwe**, $f(1, 1) = 1$.
>
> - **Zad. 8g) $f(x, y, z) = -2x^2 - y^2 - z^2 + 4xy + x - 4z + 1$ ($U = \mathbb{R}^3$):**
>   1. **Punkt stacjonarny:**
>      $$\begin{cases} f_x = -4x + 4y + 1 = 0 \\ f_y = 4x - 2y = 0 \implies y = 2x \\ f_z = -2z - 4 = 0 \implies z = -2 \end{cases} \implies 4x + 1 = 0 \implies x = -\frac{1}{4}, \; y = -\frac{1}{2}, \; z = -2$$
>      Jedyny kandydat: $P_0 = \left(-\dfrac{1}{4}, -\dfrac{1}{2}, -2\right)$.
>   2. **Macierz Hessa (stała):**
>      $$H_f(P_0) = \begin{bmatrix} -4 & 4 & 0 \\ 4 & -2 & 0 \\ 0 & 0 & -2 \end{bmatrix}$$
>   3. **Minory wiodące:**
>      $$M_1 = -4 < 0, \qquad M_2 = \det\begin{bmatrix} -4 & 4 \\ 4 & -2 \end{bmatrix} = 8 - 16 = -8 < 0, \qquad M_3 = (-8)\cdot(-2) = 16 > 0$$
>      Układ znaków $(-, -, +)$ oznacza macierz **nieokreśloną** $\implies$ funkcja **nie ma ekstremów lokalnych**.

---

← [[Definicja - Wartość najmniejsza i największa funkcji na zbiorze|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie wartości najmniejszej i największej na obszarze domkniętym|Następna]] →
