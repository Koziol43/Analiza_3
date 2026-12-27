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
# Zadanie z treścią - Paczka kurierska

> [!abstract] Treść zadania (Lista 2, zad. 11)
> Firma kurierska akceptuje tylko opakowania prostopadłościenne, których suma długości wszystkich krawędzi nie przekracza $270\text{ cm}$. Wyznaczyć takie wymiary opakowania, aby ich suma wynosiła dokładnie $270\text{ cm}$, a objętość była możliwie największa. Podać tę objętość. Uzasadnić, że jest to maksymalna możliwa objętość spośród wszystkich opakowań dopuszczanych przez tę firmę.

> [!info] Model matematyczny i kluczowa obserwacja
> - **Liczba krawędzi prostopadłościanu:** prostopadłościan ma po **4 krawędzie** każdej długości $x, y, z > 0$, więc warunek $4x + 4y + 4z = 270$ daje:
>   $$x + y + z = \frac{270}{4} = \frac{135}{2} = 67{,}5\text{ cm} \implies z = \frac{135}{2} - x - y$$
> - **Funkcja objętości (2 zmienne) na trójkącie otwartym $D$:**
>   $$V(x, y) = xy\left(\frac{135}{2} - x - y\right), \qquad D = \left\{(x, y) \in \mathbb{R}^2 : x > 0, \; y > 0, \; x + y < \frac{135}{2}\right\}$$
> - **Dlaczego $4x + 4y + 4z < 270$ nie da większej objętości?** Jeśli suma krawędzi wynosi $S < 270$, to wydłużając dowolny bok (np. $z$), ściśle zwiększamy objętość $V = xyz$ — zatem maksimum dla wszystkich dopuszczanych paczek ($S \leqslant 270$) musi zostać osiągnięte na granicy $S = 270$.

> [!warning] Pułapki kolokwialne
> - **4 krawędzie każdego wymiaru:** najczęstszy błąd to zapisanie $x + y + z = 270$ zamiast $4(x + y + z) = 270$.
> - **Brak kwadratu w symbolach pochodnych mieszanych:** pisz $\dfrac{\partial^2 V}{\partial x \partial y}$, nigdy $\dfrac{\partial V}{\partial x \partial y}$.
> - **Uzasadnienie maksimum globalnego (druga część polecenia):** nie kończ zadania na kryterium Sylvestera! Domknij trójkąt $D$ do zbioru zwartego $\overline{D}$ i pokaż, że na całym brzegu $\partial D$ objętość wynosi $0$, a wewnątrz jest dodatnia.

> [!tip]- Skrót bez macierzy Hessa (Twierdzenie Weierstrassa)
> Rozważ funkcję $V(x, y) = xy\left(\frac{135}{2} - x - y\right)$ na domkniętym trójkącie $\overline{D} = \{x \geqslant 0, \; y \geqslant 0, \; x + y \leqslant \frac{135}{2}\}$. Ponieważ $\overline{D}$ jest zwarty, a wielomian $V$ ciągły, z Twierdzenia Weierstrassa osiąga na $\overline{D}$ wartość największą. Na całym brzegu $\partial D$ mamy $V = 0$, a we wnętrzu $V > 0$, więc maksimum globalne musi leżeć we wnętrzu — a jedynym punktem stacjonarnym w $D$ jest $\left(\frac{45}{2}, \frac{45}{2}\right)$.

> [!example]- Pełne rozwiązanie krok po kroku (gotowe na kolokwium)
> **1. Ułożenie funkcji celu i dziedziny:**
> Niech $x, y, z > 0$ oznaczają długości krawędzi prostopadłościanu (w cm). Z warunku $4x + 4y + 4z = 270$ wyznaczamy $z = \frac{135}{2} - x - y$. Objętość wyraża się wzorem:
> $$V(x, y) = xy\left(\frac{135}{2} - x - y\right) = \frac{135}{2}xy - x^2 y - x y^2$$
> na otwartym trójkącie $D = \left\{(x, y) \in \mathbb{R}^2 : x > 0, \; y > 0, \; x + y < \frac{135}{2}\right\}$.
>
> **2. Warunek konieczny (punkty stacjonarne w $D$):**
> $$\begin{cases} \dfrac{\partial V}{\partial x} = \dfrac{135}{2}y - 2xy - y^2 = y\left(\dfrac{135}{2} - 2x - y\right) = 0 \\[8pt] \dfrac{\partial V}{\partial y} = \dfrac{135}{2}x - x^2 - 2xy = x\left(\dfrac{135}{2} - x - 2y\right) = 0 \end{cases}$$
> Ponieważ w dziedzinie $D$ mamy $x > 0$ oraz $y > 0$, dzielimy równania przez $y$ i $x$:
> $$\begin{cases} 2x + y = \dfrac{135}{2} \\[6pt] x + 2y = \dfrac{135}{2} \end{cases} \implies x = y = \frac{45}{2} = 22{,}5\text{ cm}$$
> Jedyny punkt stacjonarny w $D$ to $P_0 = \left(\dfrac{45}{2}, \dfrac{45}{2}\right)$, a trzeci wymiar wynosi $z = \dfrac{135}{2} - 45 = \dfrac{45}{2}\text{ cm}$.
>
> **3. Warunek wystarczający (macierz Hessa i Kryterium Sylvestera):**
> $$\frac{\partial^2 V}{\partial x^2} = -2y, \qquad \frac{\partial^2 V}{\partial y^2} = -2x, \qquad \frac{\partial^2 V}{\partial x \partial y} = \frac{\partial^2 V}{\partial y \partial x} = \frac{135}{2} - 2x - 2y$$
> Dla $P_0 = \left(\frac{45}{2}, \frac{45}{2}\right)$ otrzymujemy:
> $$H_V(P_0) = \begin{bmatrix} -45 & -\frac{45}{2} \\[4pt] -\frac{45}{2} & -45 \end{bmatrix} \implies M_1 = -45 < 0, \quad M_2 = 45^2 - \left(\frac{45}{2}\right)^2 = \frac{3}{4} \cdot 45^2 > 0$$
> Macierz jest ujemnie określona, więc w $P_0$ funkcja $V$ ma **maksimum lokalne właściwe**.
>
> **4. Uzasadnienie maksimum globalnego (dla wszystkich paczek o sumie krawędzi $\leqslant 270\text{ cm}$):**
> - Dla paczek o sumie krawędzi równej $270\text{ cm}$: domykamy $D$ do zwartego trójkąta $\overline{D} = \left\{x \geqslant 0, \; y \geqslant 0, \; x + y \leqslant \frac{135}{2}\right\}$. Z Twierdzenia Weierstrassa ciągła funkcja $V$ osiąga na $\overline{D}$ maksimum globalne. Ponieważ na całym brzegu $\partial D$ zachodzi $V = 0$, a wewnątrz $V > 0$, maksimum globalne osiągane jest w jedynym punkcie stacjonarnym $P_0$.
> - Dla paczek o mniejszej sumie krawędzi $4(x + y + z) = S < 270$: wydłużając krawędź $z$ do $\tilde{z} = \frac{270}{4} - x - y > z$, dostajemy opakowanie o sumie krawędzi $270\text{ cm}$ i ściśle większej objętości $xy\tilde{z} > xyz$, która nie przekracza $V_{\max}$.
>
> **Odpowiedź:** Optymalne opakowanie jest **sześcianem** o wymiarach **$22{,}5\text{ cm} \times 22{,}5\text{ cm} \times 22{,}5\text{ cm}$** ($\frac{45}{2}\text{ cm}$), a jego maksymalna objętość wynosi:
> $$V_{\max} = \left(\frac{45}{2}\right)^3 = \frac{91\,125}{8} = \mathbf{11\,390{,}625\text{ cm}^3}$$

---

← [[Zadanie z treścią - Podział liczby|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie z treścią - Minimalna odległość|Następna]] →
