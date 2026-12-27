---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - macierz_hessa
  - pochodne_czastkowe
  - lista2
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Twierdzenie - Schwarza o pochodnych mieszanych]]"
  - "[[Schemat - Wyznaczanie macierzy Hessa]]"
  - "[[Listy zadań]]"
---
# Zadanie - Wyznaczanie macierzy Hessa dla zadanej funkcji

> [!abstract] Treść zadania (Lista 2, zad. 7 oraz przykład 3D)
> 1. Wyznaczyć macierz Hessa funkcji $f(x, y) = \operatorname{arctg}\dfrac{x}{y}$ w punkcie $P_0 = (1, 1)$.
> 2. Wyznaczyć macierz Hessa funkcji trzech zmiennych $g(x, y, z) = -2x^2 - y^2 - z^2 + 4xy + x - 4z + 1$ w dowolnym punkcie $(x, y, z) \in \mathbb{R}^3$.

> [!info] Narzędzia i kontrola poprawności
> - Dla $f(x, y) \in C^2$ macierz Hessa ma wymiar $2 \times 2$ i jest symetryczna ($f_{xy} = f_{yx}$ z [[Twierdzenie - Schwarza o pochodnych mieszanych|twierdzenia Schwarza]]).
> - Dla $g(x, y, z) \in C^2$ macierz Hessa ma wymiar $3 \times 3$ ($g_{xy} = g_{yx}$, $g_{xz} = g_{zx}$, $g_{yz} = g_{zy}$).
> - W zadaniu o hesjan **w punkcie** $P_0$ najpierw wyznaczamy ogólne wzory na pochodne II rzędu, a dopiero na końcu podstawiamy współrzędne punktu $P_0$.

> [!warning] Pułapki rachunkowe
> - Nie podstawiaj współrzędnych punktu $(1, 1)$ przed wyznaczeniem pochodnych drugiego rzędu — zróżniczkowanie stałej dałoby same zera!
> - Przy różniczkowaniu $\operatorname{arctg}\frac{x}{y}$ uprość ułamek $\dfrac{1}{1 + (x/y)^2} = \dfrac{y^2}{x^2 + y^2}$ przed liczeniem pochodnych II rzędu — oszczędza to mnóstwo błędów!

> [!example]- Pełne rozwiązanie krok po kroku
> **Zadanie 1:** $f(x, y) = \operatorname{arctg}\dfrac{x}{y}$ w punkcie $(1, 1)$ (dziedzina $y \neq 0$, w otoczeniu $(1, 1)$ funkcja jest klasy $C^\infty$):
> 1. **Pochodne I rzędu:**
>    $$f_x(x, y) = \frac{1}{1 + \frac{x^2}{y^2}} \cdot \frac{1}{y} = \frac{y}{x^2 + y^2}, \qquad f_y(x, y) = \frac{1}{1 + \frac{x^2}{y^2}} \cdot \left(-\frac{x}{y^2}\right) = \frac{-x}{x^2 + y^2}$$
> 2. **Pochodne II rzędu:**
>    $$f_{xx}(x, y) = \frac{-2xy}{(x^2 + y^2)^2}, \qquad f_{yy}(x, y) = \frac{2xy}{(x^2 + y^2)^2}$$
>    $$f_{xy}(x, y) = \frac{1\cdot(x^2 + y^2) - y\cdot 2y}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}, \qquad f_{yx}(x, y) = \frac{-1\cdot(x^2 + y^2) - (-x)\cdot 2x}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$$
>    *(Kontrola Schwarza: $f_{xy} = f_{yx}$.)*
> 3. **Podstawienie punktu $(1, 1)$** ($(1^2 + 1^2)^2 = 4$):
>    $$f_{xx}(1, 1) = -\frac{2}{4} = -\frac{1}{2}, \qquad f_{yy}(1, 1) = \frac{2}{4} = \frac{1}{2}, \qquad f_{xy}(1, 1) = f_{yx}(1, 1) = 0$$
>
> **Zadanie 2:** $g(x, y, z) = -2x^2 - y^2 - z^2 + 4xy + x - 4z + 1$:
> 1. **Pochodne I rzędu:** $g_x = -4x + 4y + 1$, $\; g_y = -2y + 4x$, $\; g_z = -2z - 4$.
> 2. **Pochodne II rzędu:** $g_{xx} = -4$, $g_{yy} = -2$, $g_{zz} = -2$, $g_{xy} = g_{yx} = 4$, $g_{xz} = g_{zx} = 0$, $g_{yz} = g_{zy} = 0$.

> [!success]- Odpowiedź końcowa
> $$H_f(1, 1) = \begin{bmatrix} -\dfrac{1}{2} & 0 \\[8pt] 0 & \dfrac{1}{2} \end{bmatrix}, \qquad H_g(x, y, z) = \begin{bmatrix} -4 & 4 & 0 \\ 4 & -2 & 0 \\ 0 & 0 & -2 \end{bmatrix}$$

---

← [[Schemat - Wyznaczanie macierzy Hessa|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Ekstremum lokalne|Następna]] →
