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

<svg viewBox="0 0 390 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-mj" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="currentColor"/>
    </marker>
    <marker id="arr-mj-o" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="#f97316"/>
    </marker>
  </defs>
  <line x1="65" y1="138" x2="315" y2="138" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-mj)"/>
  <line x1="65" y1="138" x2="65" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-mj)"/>
  <line x1="65" y1="138" x2="22" y2="166" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-mj)"/>
  <ellipse cx="180" cy="144" rx="64" ry="18" fill="#22c55e" fill-opacity="0.22" stroke="#22c55e" stroke-width="2"/>
  <path d="M 116 56 Q 180 18 244 56 Q 180 74 116 56 Z" fill="#4ea8de" fill-opacity="0.28" stroke="#4ea8de" stroke-width="2"/>
  <path d="M 116 100 Q 180 82 244 100 Q 180 118 116 100 Z" fill="#4ea8de" fill-opacity="0.18" stroke="#4ea8de" stroke-width="2"/>
  <line x1="116" y1="56" x2="116" y2="144" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="244" y1="56" x2="244" y2="144" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="180" y1="104" x2="180" y2="48" stroke="#f97316" stroke-width="2.4" marker-end="url(#arr-mj-o)"/>
  <text x="71" y="21" fill="currentColor" font-size="11">z</text>
  <text x="310" y="131" fill="currentColor" font-size="11">y</text>
  <text x="14" y="168" fill="currentColor" font-size="11">x</text>
  <text x="252" y="54" fill="#4ea8de" font-size="11" font-weight="bold">z = φ₂(x, y) (sufit)</text>
  <text x="252" y="102" fill="#4ea8de" font-size="11">z = φ₁(x, y) (podłoga)</text>
  <text x="168" y="149" fill="#22c55e" font-size="11" font-weight="bold">D_xy</text>
  <text x="187" y="78" fill="#f97316" font-size="11" font-weight="bold">φ₂ − φ₁</text>
</svg>

> [!info] Własności i przypadki szczególne
> - **Addytywność:** dla zbiorów mierzalnych o rozłącznych wnętrzach zachodzi $\lvert A_1 \cup A_2 \rvert = \lvert A_1 \rvert + \lvert A_2 \rvert$.
> - **Niezmienniczość względem brzegu:** zmiana obszaru o zbiór miary Jordana zero (np. włączenie lub wyłączenie brzegu) nie zmienia wartości miary Jordana.
> - **Stożek $z^2 = x^2 + y^2$ (Lista 3, zad. 8):** rozdzielamy na górną powłokę $z = \sqrt{x^2 + y^2}$ (gdzie $f_x^2 + f_y^2 = \frac{x^2 + y^2}{x^2 + y^2} = 1$, więc element powierzchni to $\sqrt{2}\,dx\,dy$) oraz dolną $z = -\sqrt{x^2 + y^2}$.

> [!tip]- Po ludzku (intuicja)
> Dzieląc obszar lub bryłę na nieskończenie małe kosteczki o wymiarach $dx\,dy$ lub $dx\,dy\,dz$, całka z funkcji stałej $1$ po prostu **zlicza** ich łączną miarę (pole lub objętość), a pierwiastek $\sqrt{1 + f_x^2 + f_y^2}$ uwzględnia pochylenie powierzchni w obu kierunkach.

> [!example]- Lista 3, zad. 8 – Pole powierzchni stożka $z^2 = x^2 + y^2$ dla $1 \leqslant z \leqslant 5$
> 1. Dla $z \in [1, 5]$ bierzemy górną powłokę $f(x, y) = \sqrt{x^2 + y^2}$ nad pierścieniem $D = \{1 \leqslant x^2 + y^2 \leqslant 25\}$.
> 2. Pochodne cząstkowe: $f_x = \dfrac{x}{\sqrt{x^2 + y^2}}$, $f_y = \dfrac{y}{\sqrt{x^2 + y^2}}$, więc $\sqrt{1 + f_x^2 + f_y^2} = \sqrt{1 + 1} = \sqrt{2}$.
> 3. Pole powierzchni jako iloczyn $\sqrt{2}$ i miary Jordana pierścienia $D$ ($\lvert D \rvert = \pi(5^2 - 1^2) = 24\pi$):
>    $$|S| = \iint_D \sqrt{2}\,dx\,dy = \sqrt{2}\cdot 24\pi = \mathbf{24\sqrt{2}\pi}$$

---

← [[Definicja - Zbiór normalny i regularny|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności|Następna]] →
