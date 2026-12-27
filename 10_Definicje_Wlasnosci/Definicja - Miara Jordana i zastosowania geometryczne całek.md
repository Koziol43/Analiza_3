---
typ: definicja
tags:
  - analiza3
  - definicja
  - miara_jordana
  - pole_obszaru
  - objetosc
  - pole_powierzchni
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana]]"
  - "[[Definicja - Zbiór normalny i regularny]]"
  - "[[Schemat - Wyznaczanie pól, objętości i pól powierzchni całkowaniem]]"
---
# Definicja - Miara Jordana i zastosowania geometryczne całek

> [!abstract] Miara Jordana oraz wzory na pole, objętość i pole powierzchni
> Niech $A \subset \mathbb{R}^N$ będzie zbiorem mierzalnym w sensie Jordana. **Miarą Jordana** zbioru $A$ nazywamy całkę:
> $$\lvert A \rvert = \int_A 1\,dx$$
> *(dla $N = 2$ jest to **pole obszaru** $P(D) = \iint_D 1\,dx\,dy$, a dla $N = 3$ — **objętość bryły** $V(W) = \iiint_W 1\,dx\,dy\,dz$)*.
>
> **1. Pole obszaru płaskiego $D \subset \mathbb{R}^2$:**
> $$P(D) = \iint_D 1\,dx\,dy$$
>
> **2. Objętość bryły $W \subset \mathbb{R}^3$:**
> - ogólna: $V(W) = \iiint_W 1\,dx\,dy\,dz$,
> - dla bryły ograniczonej od góry wykresem $z = \varphi_2(x, y)$ i od dołu $z = \varphi_1(x, y)$ nad rzutem $D_{xy}$:
>   $$V(W) = \iint_{D_{xy}} \big(\varphi_2(x, y) - \varphi_1(x, y)\big)\,dx\,dy$$
>
> **3. Pole płata powierzchni $S : z = f(x, y)$ dla $(x, y) \in D$ ($f \in C^1(D)$):**
> $$|S| = \iint_D \sqrt{1 + \left(\frac{\partial f}{\partial x}(x, y)\right)^2 + \left(\frac{\partial f}{\partial y}(x, y)\right)^2}\,dx\,dy$$

> [!info] Własności i przypadki szczególne
> - **Addytywność:** dla zbiorów mierzalnych o rozłącznych wnętrzach zachodzi $\lvert A_1 \cup A_2 \rvert = \lvert A_1 \rvert + \lvert A_2 \rvert$.
> - **Niezmienniczość względem brzegu:** zmiana obszaru o zbiór miary Jordana zero (np. włączenie lub wyłączenie brzegu) nie zmienia wartości miary Jordana.
> - **Stożek $z^2 = x^2 + y^2$ (Lista 3, zad. 8):** rozdzielamy na górną powłokę $z = \sqrt{x^2 + y^2}$ (gdzie $f_x^2 + f_y^2 = \frac{x^2 + y^2}{x^2 + y^2} = 1$, więc element powierzchni to $\sqrt{2}\,dx\,dy$) oraz dolną $z = -\sqrt{x^2 + y^2}$.

> [!warning] Pułapki kolokwialne
> - **Nie myl objętości bryły z polem powierzchni:** objętość liczymy z całki $\iiint_W 1\,dx\,dy\,dz$ (lub $\iint (\varphi_2 - \varphi_1)\,dx\,dy$), natomiast pole powierzchni — z całki $\iint_D \sqrt{1 + f_x^2 + f_y^2}\,dx\,dy$.
> - **Wykres podany w innej postaci niż $z = f(x, y)$:** jeśli powierzchnia jest zadana w postaci $z^2 = x^2 + y^2$, najpierw wyznacz jawną funkcję $z = f(x, y)$ (zwracając uwagę na przedział $z$, np. $z \in [1, 5]$ w zad. 8).

> [!tip]- Intuicja
> Dzieląc obszar lub bryłę na nieskończenie małe kosteczki o wymiarach $dx\,dy$ lub $dx\,dy\,dz$, całka z funkcji stałej $1$ po prostu **zlicza** ich łączną miarę (pole lub objętość), a pierwiastek $\sqrt{1 + f_x^2 + f_y^2}$ uwzględnia pochylenie powierzchni w obu kierunkach.

> [!example]- Lista 3, zad. 8 – Pole powierzchni stożka $z^2 = x^2 + y^2$ dla $1 \leqslant z \leqslant 5$
> 1. Dla $z \in [1, 5]$ bierzemy górną powłokę $f(x, y) = \sqrt{x^2 + y^2}$ nad pierścieniem $D = \{1 \leqslant x^2 + y^2 \leqslant 25\}$.
> 2. Pochodne cząstkowe: $f_x = \dfrac{x}{\sqrt{x^2 + y^2}}$, $f_y = \dfrac{y}{\sqrt{x^2 + y^2}}$, więc $\sqrt{1 + f_x^2 + f_y^2} = \sqrt{1 + 1} = \sqrt{2}$.
> 3. Pole powierzchni jako iloczyn $\sqrt{2}$ i miary Jordana pierścienia $D$ ($\lvert D \rvert = \pi(5^2 - 1^2) = 24\pi$):
>    $$|S| = \iint_D \sqrt{2}\,dx\,dy = \sqrt{2}\cdot 24\pi = \mathbf{24\sqrt{2}\pi}$$
