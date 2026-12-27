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
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Ekstremum lokalne]]"
  - "[[Definicja - Ekstremum warunkowe]]"
---
# Zadanie z treścią - Minimalna odległość

> [!abstract] Treść zadania (Lista 2, zad. 12)
> Znaleźć punkt na płaszczyźnie $3x + 2y + z = 6$, który jest najbliżej początku układu współrzędnych.

> [!info] Model matematyczny i sprytne uproszczenie
> - **Trik z kwadratem odległości:** odległość punktu $P(x, y, z)$ od $(0, 0, 0)$ wynosi $d = \sqrt{x^2 + y^2 + z^2} \geqslant 0$. Ponieważ funkcja $u \mapsto u^2$ jest ściśle rosnąca dla $u \geqslant 0$, minimum odległości $d$ jest osiągane w tym samym punkcie co minimum **kwadratu odległości**:
>   $$F(x, y, z) = x^2 + y^2 + z^2$$
>   *(Dzięki temu unikasz pierwiastków przy liczeniu pochodnych!)*
> - **Dwie równoważne metody:**
>   1. **Metoda podstawienia** (wyznacz $z = 6 - 3x - 2y$ i szukaj minimum bezwarunkowego na $\mathbb{R}^2$).
>   2. **Mnożniki Lagrange'a** dla $F(x, y, z) = x^2 + y^2 + z^2$ przy warunku $g(x, y, z) = 3x + 2y + z - 6 = 0$.

> [!warning] Pułapki kolokwialne
> - **Uzasadnienie minimum globalnego (dziedzina nieograniczona $\mathbb{R}^2$):** płaszczyzna $3x + 2y + z = 6$ nie jest zwarta, więc nie można użyć wprost Twierdzenia Weierstrassa na całym $\mathbb{R}^2$. Pokaż w jednym zdaniu, że poza kołem $x^2 + y^2 \leqslant 36$ zachodzi $f(x, y) \geqslant x^2 + y^2 > 36 = f(0, 0)$, więc minimum globalne musi leżeć wewnątrz zwartego koła $\overline{B}(0, 6)$.
> - **Współrzędna $z$ w odpowiedzi:** po wyznaczeniu $(x_0, y_0)$ nie zapomnij doliczyć $z_0 = 6 - 3x_0 - 2y_0$.

> [!tip]- Szybka kontrola geometryczna (rzut ortogonalny na płaszczyznę)
> Odcinek łączący $(0, 0, 0)$ z najbliższym punktem $P_0$ płaszczyzny $3x + 2y + z = 6$ jest prostopadły do tej płaszczyzny, więc wektor $\vec{OP_0}$ jest równoległy do wektora normalnego $\vec{n} = (3, 2, 1)$:
> $$P_0 = (3t, 2t, t) \implies 3(3t) + 2(2t) + t = 6 \implies 14t = 6 \implies t = \frac{3}{7}$$
> Stąd natychmiast $P_0 = \left(\frac{9}{7}, \frac{6}{7}, \frac{3}{7}\right)$.

> [!example]- Pełne rozwiązanie krok po kroku (metoda podstawienia + macierz Hessa)
> **1. Sprowadzenie do funkcji dwóch zmiennych:**
> Minimalizujemy kwadrat odległości $d^2 = x^2 + y^2 + z^2$ na płaszczyźnie $z = 6 - 3x - 2y$:
> $$f(x, y) = x^2 + y^2 + (6 - 3x - 2y)^2, \qquad (x, y) \in \mathbb{R}^2$$
>
> **2. Punkt stacjonarny ($\nabla f = \vec{0}$):**
> $$\begin{cases} f_x = 2x - 6(6 - 3x - 2y) = 20x + 12y - 36 = 0 \implies 5x + 3y = 9 \\ f_y = 2y - 4(6 - 3x - 2y) = 12x + 10y - 24 = 0 \implies 6x + 5y = 12 \end{cases}$$
> Mnożymy pierwsze równanie przez $5$, a drugie przez $3$ i odejmujemy stronami:
> $$(25x + 15y) - (18x + 15y) = 45 - 36 \implies 7x = 9 \implies x = \frac{9}{7}$$
> Podstawiając do $5x + 3y = 9$:
> $$3y = 9 - \frac{45}{7} = \frac{18}{7} \implies y = \frac{6}{7}, \qquad z = 6 - 3\cdot\frac{9}{7} - 2\cdot\frac{6}{7} = \frac{42 - 27 - 12}{7} = \frac{3}{7}$$
>
> **3. Macierz Hessa i Kryterium Sylvestera:**
> $$H_f(x, y) = \begin{bmatrix} 20 & 12 \\ 12 & 10 \end{bmatrix} \implies M_1 = 20 > 0, \quad M_2 = 200 - 144 = 56 > 0$$
> Macierz jest dodatnio określona, więc w $\left(\frac{9}{7}, \frac{6}{7}\right)$ funkcja $f$ ma **minimum lokalne właściwe**.
>
> **4. Uzasadnienie minimum globalnego:**
> Ponieważ $f(0, 0) = 36$, a dla każdego punktu spoza zwartego koła $K = \{(x, y) \in \mathbb{R}^2 : x^2 + y^2 \leqslant 36\}$ zachodzi $f(x, y) \geqslant x^2 + y^2 > 36$, minimum globalne na $\mathbb{R}^2$ jest równe minimum globalnemu na zwartym kole $K$ (istniejącemu z Twierdzenia Weierstrassa) i jest osiągane w jedynym punkcie stacjonarnym.
>
> **Odpowiedź:** Szukanym punktem na płaszczyźnie jest **$P_0 = \left(\dfrac{9}{7}, \; \dfrac{6}{7}, \; \dfrac{3}{7}\right)$** *(a minimalna odległość od $(0, 0, 0)$ wynosi $d_{\min} = \sqrt{\frac{81 + 36 + 9}{49}} = \frac{6}{\sqrt{14}}$)*.

---

← [[Zadanie z treścią - Paczka kurierska|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie z treścią - Maksymalizacja pola trójkąta|Następna]] →
