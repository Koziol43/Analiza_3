---
typ: definicja
tags:
  - analiza3
  - definicja
  - ekstrema
  - ekstrema_lokalne
  - rachunek_rozniczkowy
aliases:
  - "Kryterium Sylvestera"
  - "Warunek Fermata"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Schemat - Znajdowanie ekstremów lokalnych funkcji]]"
---
# Definicja - Ekstremum lokalne

> [!abstract] Definicja ekstremum lokalnego i warunki istnienia
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $f: U \to \mathbb{R}$ oraz $x_0 \in U$. Funkcja $f$ ma w punkcie $x_0$:
> - **maksimum lokalne** (odp. **właściwe**), jeżeli istnieje kula otwarta $B(x_0, r) \subseteq U$ taka, że:
>   $$\forall x \in B(x_0, r) : f(x) \leqslant f(x_0) \qquad \big(\text{właściwe: } \forall x \in B(x_0, r) \setminus \{x_0\} : f(x) < f(x_0)\big)$$
> - **minimum lokalne** (odp. **właściwe**), jeżeli istnieje kula otwarta $B(x_0, r) \subseteq U$ taka, że:
>   $$\forall x \in B(x_0, r) : f(x) \geqslant f(x_0) \qquad \big(\text{właściwe: } \forall x \in B(x_0, r) \setminus \{x_0\} : f(x) > f(x_0)\big)$$
>
> **1. Warunek konieczny (Twierdzenie Fermata):** Jeśli $f$ ma w punkcie $x_0$ ekstremum lokalne i jest w nim różniczkowalna (np. $f \in C^1$), to $x_0$ jest **punktem stacjonarnym (krytycznym)**:
> $$\nabla f(x_0) = \vec{0} \iff \forall_{i \in \{1,\dots,N\}} \; \frac{\partial f}{\partial x_i}(x_0) = 0$$
>
> **2. Warunek wystarczający (Kryterium Sylvestera dla $f \in C^2$):** Niech $\nabla f(x_0) = \vec{0}$ oraz $M_1, M_2, \dots, M_N$ oznaczają główne minory wiodące [[Definicja - Macierz Hessa|macierzy Hessa]] $H_f(x_0)$ (wyznaczniki podmacierzy lewych górnych wymiaru $1\times 1, 2\times 2, \dots, N\times N$).

> [!info] Rozstrzyganie z Kryterium Sylvestera

| Znaki minorów wiodących $M_1, \dots, M_N$ | Określoność macierzy $H_f(x_0)$ | Wniosek dla punktu $x_0$ |
| :--- | :--- | :--- |
| $M_1 > 0, \; M_2 > 0, \; M_3 > 0, \dots$ *(wszystkie $> 0$)* | **Dodatnio określona** | **Minimum lokalne właściwe** |
| $M_1 < 0, \; M_2 > 0, \; M_3 < 0, \dots$ *(naprzemiennie od $-$)* | **Ujemnie określona** | **Maksimum lokalne właściwe** |
| Wszystkie minory $\neq 0$, ale inny układ znaków<br/>*(w 2D po prostu: $\det H_f(x_0) < 0$)* | **Nieokreślona** | **Brak ekstremum** (punkt siodłowy) |
| Którykolwiek minor $M_k = 0$ *(w 2D: $\det H_f(x_0) = 0$)* | Półokreślona lub nieokreślona | **Kryterium nie rozstrzyga** — badaj z definicji |

> [!warning] Pułapki kolokwialne
> - **Punkt stacjonarny $\neq$ ekstremum:** warunek $\nabla f(x_0) = \vec{0}$ wyznacza wyłącznie **kandydatów** na ekstrema (np. w zad. 8c punkt $(0, 0)$ jest punktem siodłowym).
> - **Ujemna określoność w 3D:** kolejność znaków zaczyna się od **minusa**: $M_1 < 0$, $M_2 > 0$, $M_3 < 0$ (częsty błąd: wymaganie samych minusów).
> - **Przypadek $\det H_f(x_0) = 0$:** nie oznacza braku ekstremum! Np. $f(x, y) = x^4 + y^4$ ma minimum w $(0, 0)$ mimo zerowej macierzy Hessa — trzeba zbadać znak różnicy $f(x, y) - f(x_0, y_0)$ w otoczeniu $x_0$.

> [!tip]- Intuicja (rozwinięcie Taylora II rzędu)
> W punkcie stacjonarnym ($\nabla f(x_0) = \vec{0}$) znika część liniowa przyrostu funkcji, więc o zachowaniu wykresu decyduje wyraz kwadratowy:
> $$f(x_0 + h) - f(x_0) \approx \frac{1}{2} h^T H_f(x_0) h$$
> Jeśli forma kwadratowa $h^T H_f(x_0) h$ jest stale dodatnia dla każdego $h \neq 0$, powierzchnia wygina się w każdym kierunku w górę (minimum); jeśli stale ujemna — w dół (maksimum).

> [!example]- Lista 2, zad. 8b – Przypadek nierozstrzygalny ($\det H = 0$) zbadany z definicji
> Dla funkcji $f(x, y) = x^4 + y^4 - 2x^2 - 2y^2 + 4xy$ punktem stacjonarnym jest m.in. $P_1 = (0, 0)$, w którym:
> $$H_f(0, 0) = \begin{bmatrix} -4 & 4 \\ 4 & -4 \end{bmatrix} \implies M_1 = -4 < 0, \quad M_2 = \det H_f(0, 0) = 16 - 16 = 0$$
> Kryterium Sylvestera **nie rozstrzyga**, więc badamy znak różnicy $f(x, y) - f(0, 0) = x^4 + y^4 - 2(x - y)^2$ w dowolnie małym otoczeniu $(0, 0)$:
> - wzdłuż prostej $y = x$ ($x \neq 0$): $f(x, x) = 2x^4 > 0$,
> - wzdłuż prostej $y = -x$ ($x \neq 0$): $f(x, -x) = 2x^4 - 8x^2 = 2x^2(x^2 - 4) < 0$ dla $0 < \lvert x \rvert < 2$.
>
> Ponieważ różnica przyjmuje zarówno wartości dodatnie, jak i ujemne w każdej kuli wokół $(0, 0)$, w punkcie $(0, 0)$ **nie ma ekstremum lokalnego**.
