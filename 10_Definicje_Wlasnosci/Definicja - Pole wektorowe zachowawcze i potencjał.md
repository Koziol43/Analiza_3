---
typ: definicja
tags:
  - analiza3
  - definicja
  - pole_zachowawcze
  - potencjal
  - analiza_wektorowa
aliases:
  - "Potencjał pola"
  - "Pole potencjalne"
  - "Niezależność od drogi"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Schemat - Badanie zachowawczości pola i wyznaczanie potencjału]]"
---
# Definicja - Pole wektorowe zachowawcze i potencjał

> [!abstract] Pole zachowawcze (potencjalne) i podstawowe twierdzenie o całce krzywoliniowej
> Niech $U \subseteq \mathbb{R}^N$ będzie obszarem (zbiorem otwartym i spójnym), a $F: U \to \mathbb{R}^N$ ciągłym polem wektorowym.
>
> **Definicja:** Pole wektorowe $F$ nazywamy **zachowawczym (potencjalnym)** w obszarze $U$, jeżeli istnieje funkcja skalarna $U_{\text{pot}}: U \to \mathbb{R}$ klasy $C^1(U)$ (zwana **potencjałem** pola $F$) taka, że:
> $$F(x) = \nabla U_{\text{pot}}(x) \qquad \forall x \in U$$
> *(W fizyce często stosuje się konwencję ze znakiem minus $F = -\nabla V$; w analizie matematycznej standardowo piszemy $F = \nabla \varphi$ lub $F = \nabla U$.)*
>
> **Charakteryzacja równoważna (dla ciągłego pola $F$ na obszarze $U$):**
> Następujące trzy warunki są równoważne:
> 1. Pole $F$ jest **zachowawcze** w $U$ (istnieje potencjał $\varphi \in C^1(U)$ taki, że $\nabla \varphi = F$).
> 2. Całka krzywoliniowa $\int_L \langle F, d\gamma \rangle$ **nie zależy od drogi całkowania** w $U$ (zależy wyłącznie od punktu początkowego $A$ i końcowego $B$).
> 3. Całka krzywoliniowa po **każdej krzywej zamkniętej** $L \subseteq U$ wynosi zero: $\oint_L \langle F, d\gamma \rangle = 0$.
>
> **Wzór Newtona-Leibniza dla pola zachowawczego ($F = \nabla \varphi$):**
> Dla dowolnej krzywej kawałkami gładkiej $L \subseteq U$ o początku $A$ i końcu $B$:
> $$\int_L \langle F, d\gamma \rangle = \varphi(B) - \varphi(A)$$

> [!info] Warunek konieczny i wystarczający zachowawczości (dla $F \in C^1(U)$)
> - **Warunek konieczny (zawsze dla $F \in C^1(U)$):** jeśli $F$ jest zachowawcze, to jego macierz Jacobiego jest symetryczna ($\frac{\partial F_i}{\partial x_j} = \frac{\partial F_j}{\partial x_i}$):
>   - w $\mathbb{R}^2$ dla $F = (P, Q)$: $\quad \dfrac{\partial P}{\partial y} = \dfrac{\partial Q}{\partial x}$,
>   - w $\mathbb{R}^3$ dla $F = (P, Q, R)$: $\quad \operatorname{rot} F = \vec{0}$ (czyli $R_y = Q_z, \; P_z = R_x, \; Q_x = P_y$).
> - **Warunek wystarczający (Twierdzenie Poincarégo):** jeżeli $U$ jest obszarem **jednospójnym** (w $\mathbb{R}^2$: bez „dziur”; ogólniej: każdą pętlę w $U$ można ciągle ściągnąć do punktu w $U$, np. całe $\mathbb{R}^N$, kula, obszar gwiaździsty) oraz $F \in C^1(U)$ spełnia warunek $\frac{\partial F_i}{\partial x_j} = \frac{\partial F_j}{\partial x_i}$ (w $\mathbb{R}^3$: $\operatorname{rot} F = \vec{0}$), to pole $F$ **jest zachowawcze** w $U$.

> [!warning] Pułapki egzaminacyjne (klasyczny kontrprzykład z dziurą!)
> **Warunek $\frac{\partial P}{\partial y} = \frac{\partial Q}{\partial x}$ NIE wystarcza na obszarze niejednospójnym!**
> Rozważ pole na płaszczyźnie z wyciętym początkiem $U = \mathbb{R}^2 \setminus \{(0, 0)\}$:
> $$F(x, y) = \left( \frac{-y}{x^2 + y^2}, \; \frac{x}{x^2 + y^2} \right)$$
> Bezpośredni rachunek daje $\dfrac{\partial P}{\partial y} = \dfrac{y^2 - x^2}{(x^2 + y^2)^2} = \dfrac{\partial Q}{\partial x}$ w całym $U$, lecz całka po okręgu jednostkowym $x^2 + y^2 = 1$ wynosi $\oint_L \langle F, d\gamma \rangle = 2\pi \neq 0$! Pole **nie ma** globalnego potencjału na $\mathbb{R}^2 \setminus \{(0, 0)\}$ (obszar nie jest jednospójny), choć ma potencjał lokalny $\varphi(x, y) = \operatorname{arctg}\frac{y}{x}$ np. na półpłaszczyźnie $x > 0$.

> [!tip]- Po ludzku (intuicja)
> Pole zachowawcze działa jak pole grawitacyjne w górach: praca potrzebna na wejście ze schroniska $A$ na szczyt $B$ zależy **wyłącznie od różnicy wysokości** (potencjału $\varphi(B) - \varphi(A)$), a w ogóle nie zależy od tego, czy wybierzesz krótką, stromą ścieżkę, czy długie serpentyny. W szczególności po zrobieniu dowolnej pętli i powrocie do punktu startu całkowita praca wynosi zawsze $0$.

> [!tip]- Dowód wzoru $\int_L \langle \nabla \varphi, d\gamma \rangle = \varphi(B) - \varphi(A)$
> Niech $\gamma: [a, b] \to U$ będzie parametryzacją gładkiej krzywej od $A = \gamma(a)$ do $B = \gamma(b)$. Z [[Twierdzenie - Reguła łańcucha (pochodna złożenia)|reguły łańcucha]] zachodzi $\dfrac{d}{dt}\big(\varphi(\gamma(t))\big) = \langle \nabla \varphi(\gamma(t)), \gamma'(t) \rangle$. Zatem:
> $$\int_L \langle F, d\gamma \rangle = \int_a^b \langle \nabla \varphi(\gamma(t)), \gamma'(t) \rangle \, dt = \int_a^b \frac{d}{dt}\big(\varphi(\gamma(t))\big) \, dt = \varphi(\gamma(b)) - \varphi(\gamma(a)) = \varphi(B) - \varphi(A)$$

> [!example]- Obliczenie całki krzywoliniowej za pomocą potencjału
> Oblicz $\int_L (2xy + z^3) \, dx + x^2 \, dy + 3xz^2 \, dz$ po dowolnej krzywej z $A(1, 0, 2)$ do $B(2, 3, 1)$:
> 1. Dziedzina $U = \mathbb{R}^3$ jest jednospójna, a $\operatorname{rot} F = (0 - 0, \; 3z^2 - 3z^2, \; 2x - 2x) = \vec{0} \implies$ pole jest zachowawcze.
> 2. Szukamy potencjału $\varphi$:
>    - $\varphi_x = 2xy + z^3 \implies \varphi(x, y, z) = x^2 y + xz^3 + C(y, z)$,
>    - $\varphi_y = x^2 + C_y = x^2 \implies C_y = 0 \implies C = C(z)$,
>    - $\varphi_z = 3xz^2 + C'(z) = 3xz^2 \implies C'(z) = 0 \implies \varphi(x, y, z) = x^2 y + xz^3$.
> 3. Wynik: $\varphi(2, 3, 1) - \varphi(1, 0, 2) = (4 \cdot 3 + 2 \cdot 1) - (0 + 1 \cdot 8) = 14 - 8 = \mathbf{6}$.

---

← [[Definicja - Całka krzywoliniowa drugiego rodzaju|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Greena|Następna]] →
