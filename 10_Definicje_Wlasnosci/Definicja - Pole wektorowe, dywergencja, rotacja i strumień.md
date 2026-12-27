---
typ: definicja
tags:
  - analiza3
  - definicja
  - pole_wektorowe
  - dywergencja
  - rotacja
  - strumien_pola
  - analiza_wektorowa
aliases:
  - "Dywergencja"
  - "Rotacja"
  - "Strumień pola"
  - "div i rot"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Twierdzenie - Stokesa]]"
---
# Definicja - Pole wektorowe, dywergencja, rotacja i strumień

> [!abstract] Pole wektorowe oraz operatory $\operatorname{div}$, $\operatorname{rot}$ i strumień pola
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym. **Polem wektorowym** na $U$ nazywamy odwzorowanie $F: U \to \mathbb{R}^N$, które każdemu punktowi $x \in U$ przypisuje wektor $F(x) = (F_1(x), F_2(x), \dots, F_N(x)) \in \mathbb{R}^N$.
> W $\mathbb{R}^3$ zapisujemy najczęściej $F(x, y, z) = \big(P(x, y, z), \, Q(x, y, z), \, R(x, y, z)\big)$ klasy $C^1(U)$.
>
> - **Dywergencja pola wektorowego** (funkcja **skalarna** $U \to \mathbb{R}$):
>   $$\operatorname{div} F = \nabla \cdot F = \sum_{i=1}^{N} \frac{\partial F_i}{\partial x_i} \qquad \text{(w } \mathbb{R}^3\text{: } \operatorname{div} F = \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z}\text{)}$$
> - **Rotacja pola wektorowego** w $\mathbb{R}^3$ (pole **wektorowe** $U \to \mathbb{R}^3$):
>   $$\operatorname{rot} F = \nabla \times F = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ \dfrac{\partial}{\partial x} & \dfrac{\partial}{\partial y} & \dfrac{\partial}{\partial z} \\ P & Q & R \end{vmatrix} = \left( \frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}, \; \frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}, \; \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \right)$$
> - **Strumień pola wektorowego** $F$ przez zorientowaną powierzchnię $\Sigma \subseteq \mathbb{R}^3$ z polem wektorów normalnych jednostkowych $\vec{n}$:
>   $$\Phi = \iint_{\Sigma} \langle F, \vec{n} \rangle \, dS = \iint_{\Sigma} P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy$$

> [!info] Własności, interpretacja fizyczna i tożsamości operatorowe
> - **Pole bezźródłowe (solenoidalne):** $\operatorname{div} F \equiv 0$ (lokalnie tyle samo cieczy wpływa do otoczenia punktu, ile wypływa). Dodatnia dywergencja oznacza **źródło**, ujemna — **upust (ściek)**.
> - **Pole bezwirowe:** $\operatorname{rot} F \equiv \vec{0}$ (brak lokalnego zawirowania). Wektor $\operatorname{rot} F$ wskazuje oś i zwrot lokalnego obrotu (reguła śruby prawoskrętnej).
> - **Dwie fundamentalne tożsamości (dla pól klasy $C^2$):**
>   1. **Rotacja gradientu znika:** $\operatorname{rot}(\nabla f) = \vec{0}$ (każde pole potencjalne jest bezwirowe — konsekwencja [[Twierdzenie - Schwarza o pochodnych mieszanych|twierdzenia Schwarza]]).
>   2. **Dywergencja rotacji znika:** $\operatorname{div}(\operatorname{rot} F) = 0$ (każde pole będące rotacją innego pola jest bezźródłowe).
> - **Strumień na płaszczyźnie (2D):** dla pola $F = (P, Q)$ i krzywej $L$ z normalną zewnętrzną $\vec{n}$ strumień przez krzywą wyraża się wzorem $\int_L \langle F, \vec{n} \rangle \, ds = \int_L P \, dy - Q \, dx$.

| Operator | Wejście $\to$ Wyjście | Związek z twierdzeniem całkowym |
| :--- | :--- | :--- |
| **Gradient** $\nabla f$ | Skalar $\to$ Wektor | Niezależność całki krzywoliniowej od drogi |
| **Rotacja** $\operatorname{rot} F$ | Wektor (3D) $\to$ Wektor (3D) | [[Twierdzenie - Stokesa]] i [[Twierdzenie - Greena]] |
| **Dywergencja** $\operatorname{div} F$ | Wektor $\to$ Skalar | [[Twierdzenie - Gaussa-Ostrogradskiego]] |

> [!warning] Pułapki egzaminacyjne
> - **Typy wyników:** $\operatorname{div} F$ jest **liczbą (funkcją skalarną)**, a $\operatorname{rot} F$ jest **wektorem (polem wektorowym)** — nigdy nie zapisuj dywergencji w nawiasie jako wektora!
> - **Znak środkowej składowej rotacji:** w rozwinięciu wyznacznika $3 \times 3$ względem pierwszego wiersza przy $\vec{j}$ stoi minus, więc druga współrzędna to $\dfrac{\partial P}{\partial z} - \dfrac{\partial R}{\partial x}$ (a nie odwrotnie!).
> - **Wymiar dla rotacji:** klasyczna wektorowa rotacja $\operatorname{rot} F$ jest zdefiniowana w $\mathbb{R}^3$. Dla pola płaskiego $F = (P(x, y), Q(x, y))$ utożsamiamy je z $(P, Q, 0)$ i bierzemy trzecią składową $\dfrac{\partial Q}{\partial x} - \dfrac{\partial P}{\partial y}$ (tzw. rotacja skalarna z twierdzenia Greena).

> [!tip]- Po ludzku (intuicja)
> Wyobraź sobie pole wektorowe $F$ jako prąd płynącej wody w rzece: **dywergencja** ($\operatorname{div} F$) mówi, czy w danym punkcie jest źródełko dolewające wodę ($+$), czy odpływ ($-$); **rotacja** ($\operatorname{rot} F$) pokazuje, jak szybko i wokół jakiej osi kręciłoby się małe kółko młyńskie wrzucone w ten punkt; a **strumień** mierzy, ile litrów wody przepływa na sekundę przez ustawioną w nurcie siatkę.

> [!tip]- Jak szybko zapamiętać znaki w rotacji (cykl $x \to y \to z \to x$)?
> Składowe wektora $\operatorname{rot} F$ układają się cyklicznie:
> - **1. składowa ($x$):** używa pozostałych dwóch zmiennych $(y, z)$ $\implies R_y - Q_z$,
> - **2. składowa ($y$):** przesuwamy cykl o 1: $(z, x)$ $\implies P_z - R_x$,
> - **3. składowa ($z$):** przesuwamy cykl o 1: $(x, y)$ $\implies Q_x - P_y$.

> [!example]- Obliczenie $\operatorname{div} F$ i $\operatorname{rot} F$ dla przykładowego pola
> Niech $F(x, y, z) = (x^2 y, \; yz^2, \; xz - y^2)$.
> - **Dywergencja:**
>   $$\operatorname{div} F = \frac{\partial (x^2 y)}{\partial x} + \frac{\partial (yz^2)}{\partial y} + \frac{\partial (xz - y^2)}{\partial z} = 2xy + z^2 + x$$
> - **Rotacja:**
>   $$\operatorname{rot} F = \left( \frac{\partial (xz - y^2)}{\partial y} - \frac{\partial (yz^2)}{\partial z}, \; \frac{\partial (x^2 y)}{\partial z} - \frac{\partial (xz - y^2)}{\partial x}, \; \frac{\partial (yz^2)}{\partial x} - \frac{\partial (x^2 y)}{\partial y} \right) = \left( -2y - 2yz, \; -z, \; -x^2 \right)$$
> - **Kontrola $\operatorname{div}(\operatorname{rot} F) = 0$:** $\dfrac{\partial(-2y - 2yz)}{\partial x} + \dfrac{\partial(-z)}{\partial y} + \dfrac{\partial(-x^2)}{\partial z} = 0 + 0 + 0 = 0$.

---

← [[Definicja - Całka krzywoliniowa pierwszego rodzaju|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Całka krzywoliniowa drugiego rodzaju|Następna]] →
