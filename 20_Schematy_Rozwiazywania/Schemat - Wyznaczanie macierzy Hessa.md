---
typ: schemat
tags:
  - analiza3
  - schemat
  - macierz_hessa
  - pochodne_czastkowe
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Schemat - Wyznaczanie pochodnych cząstkowych pierwszego i drugiego rzędu]]"
  - "[[Definicja - Ekstremum lokalne]]"
---
# Algorytm: Wyznaczanie macierzy Hessa

```mermaid
flowchart TD
    A["Oblicz pochodne cząstkowe<br/>I rzędu ($$f_x, f_y$$ lub $$f_x, f_y, f_z$$)"] --> B["Uprość otrzymane wzory<br/>przed dalszym różniczkowaniem"]
    B --> C["Oblicz pochodne cząstkowe II rzędu:<br/>czyste (przekątna) i mieszane"]
    C --> D{"Kontrola symetrii Schwarza:<br/>czy $$f_{xy} = f_{yx}$$ (dla $$f \in C^2$$)?"}
    D -->|Nie| E["BŁĄD RACHUNKOWY!<br/>Sprawdź pochodne II rzędu"]
    D -->|Tak| F["Złóż ogólną macierz $$H_f(x)$$<br/>i podstaw współrzędne punktu $$P_0$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,C,F start
    class D dec
    class E warn
```

> [!abstract] Postać macierzy Hessa w 2D i 3D

| Liczba zmiennych | Wymiar | Postać macierzy $H_f$ |
| :--- | :--- | :--- |
| **2 zmienne** $f(x, y)$ | $2 \times 2$ | $H_f(x, y) = \begin{bmatrix} f_{xx} & f_{xy} \\ f_{yx} & f_{yy} \end{bmatrix}$ |
| **3 zmienne** $f(x, y, z)$ | $3 \times 3$ | $H_f(x, y, z) = \begin{bmatrix} f_{xx} & f_{xy} & f_{xz} \\ f_{yx} & f_{yy} & f_{yz} \\ f_{zx} & f_{zy} & f_{zz} \end{bmatrix}$ |

> [!warning] Pułapki kolokwialne
> - **Upraszczaj przed drugim różniczkowaniem:** w zad. 7 ($\operatorname{arctg}\frac{x}{y}$) najpierw uprość $\frac{1}{1 + (x/y)^2} \cdot \frac{1}{y}$ do $\frac{y}{x^2 + y^2}$, zanim policzysz drugie pochodne — unikniesz piętrowych ułamków.
> - **Podstawienie punktu $P_0$ dopiero na końcu:** nigdy nie wstawiaj współrzędnych punktu $(1, 1)$ przed policzeniem drugich pochodnych (wyjdzie macierz samych zer!).
> - **Obowiązkowy test symetrii:** zawsze policz $f_{xy}$ i $f_{yx}$ niezależnie jako kontrolę obliczeń.

> [!example]- Lista 2, zad. 7 – Wyznaczenie macierzy Hessa $f(x, y) = \operatorname{arctg}\dfrac{x}{y}$ w punkcie $(1, 1)$
> 1. **Pochodne pierwszego rzędu (z uproszczeniem):**
>    $$\frac{\partial f}{\partial x} = \frac{1}{1 + \left(\frac{x}{y}\right)^2} \cdot \frac{1}{y} = \frac{y^2}{x^2 + y^2} \cdot \frac{1}{y} = \frac{y}{x^2 + y^2}$$
>    $$\frac{\partial f}{\partial y} = \frac{1}{1 + \left(\frac{x}{y}\right)^2} \cdot \left(-\frac{x}{y^2}\right) = \frac{y^2}{x^2 + y^2} \cdot \left(-\frac{x}{y^2}\right) = \frac{-x}{x^2 + y^2}$$
> 2. **Pochodne drugiego rzędu:**
>    - czyste:
>      $$f_{xx} = y \cdot \frac{-2x}{(x^2 + y^2)^2} = \frac{-2xy}{(x^2 + y^2)^2}, \qquad f_{yy} = -x \cdot \frac{-2y}{(x^2 + y^2)^2} = \frac{2xy}{(x^2 + y^2)^2}$$
>    - mieszane (kontrola symetrii):
>      $$f_{xy} = \frac{1\cdot(x^2 + y^2) - y\cdot 2y}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}, \qquad f_{yx} = \frac{-1\cdot(x^2 + y^2) - (-x)\cdot 2x}{(x^2 + y^2)^2} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$$
> 3. **Ogólna macierz Hessa i podstawienie $P_0 = (1, 1)$:**
>    $$H_f(x, y) = \frac{1}{(x^2 + y^2)^2} \begin{bmatrix} -2xy & x^2 - y^2 \\ x^2 - y^2 & 2xy \end{bmatrix} \implies H_f(1, 1) = \begin{bmatrix} -\dfrac{1}{2} & 0 \\[8pt] 0 & \dfrac{1}{2} \end{bmatrix}$$

---

← [[Schemat - Badanie różniczkowalności funkcji w punkcie|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Wyznaczanie macierzy Hessa dla zadanej funkcji|Następna]] →
