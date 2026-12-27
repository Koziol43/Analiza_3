---
typ: definicja
tags:
  - analiza3
  - definicja
  - ekstrema
  - ekstrema_warunkowe
  - mnozniki_lagrangea
aliases:
  - "Mnożniki Lagrange'a"
  - "Ekstrema związane"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Ekstremum lokalne]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Schemat - Wyznaczanie ekstremów warunkowych]]"
---
# Definicja - Ekstremum warunkowe

> [!abstract] Ekstremum warunkowe i Twierdzenie o mnożnikach Lagrange'a
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $f: U \to \mathbb{R}$ funkcją celu, a $g = (g_1, \dots, g_M): U \to \mathbb{R}^M$ ($M < N$) odwzorowaniem wyznaczającym zbiór ograniczeń:
> $$H = \{x \in U : g(x) = \vec{0}\}$$
>
> Funkcja $f$ ma w punkcie $x_0 \in H$ **minimum (odp. maksimum) warunkowe** przy warunku $g(x) = \vec{0}$, jeżeli istnieje kula otwarta $B(x_0, r) \subseteq U$ taka, że:
> $$\forall x \in B(x_0, r) \cap H : f(x) \geqslant f(x_0) \qquad \big(\text{maksimum: } f(x) \leqslant f(x_0)\big)$$
>
> **Twierdzenie o mnożnikach Lagrange'a (warunek konieczny):**
> Załóżmy, że $f, g \in C^1(U)$, punkt $x_0 \in H$ jest ekstremum warunkowym oraz macierz Jacobiego ograniczeń ma **pełną rangę**:
> $$\operatorname{rk}\big(J_g(x_0)\big) = M$$
> Wówczas istnieją skalary $\lambda_1, \dots, \lambda_M \in \mathbb{R}$ (**mnożniki Lagrange'a**) takie, że dla **funkcji Lagrange'a**:
> $$L(x, \lambda) = f(x) + \sum_{k=1}^{M} \lambda_k g_k(x)$$
> zachodzi $\nabla_x L(x_0, \lambda) = \vec{0}$, czyli:
> $$\nabla f(x_0) + \sum_{k=1}^{M} \lambda_k \nabla g_k(x_0) = \vec{0} \quad \land \quad g(x_0) = \vec{0}$$

<svg viewBox="0 0 340 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-lg-b" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#4ea8de"/>
    </marker>
    <marker id="arr-lg-o" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#f97316"/>
    </marker>
  </defs>
  <ellipse cx="145" cy="95" rx="95" ry="52" fill="none" stroke="#4ea8de" stroke-width="1.5" opacity="0.45"/>
  <ellipse cx="145" cy="95" rx="68" ry="37" fill="none" stroke="#4ea8de" stroke-width="2.2"/>
  <ellipse cx="145" cy="95" rx="38" ry="20" fill="none" stroke="#4ea8de" stroke-width="1.5" opacity="0.45"/>
  <path d="M 110 158 Q 185 88 265 36" fill="none" stroke="#f97316" stroke-width="2.8"/>
  <line x1="158" y1="115" x2="228" y2="39" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3"/>
  <circle cx="193" cy="77" r="4.5" fill="#22c55e"/>
  <line x1="193" y1="77" x2="233" y2="112" stroke="#4ea8de" stroke-width="2.4" marker-end="url(#arr-lg-b)"/>
  <line x1="193" y1="77" x2="167" y2="54" stroke="#f97316" stroke-width="2.4" marker-end="url(#arr-lg-o)"/>
  <text x="58" y="64" fill="#4ea8de" font-size="11">poziomice f = c</text>
  <text x="252" y="30" fill="#f97316" font-size="11" font-weight="bold">warunek g = 0</text>
  <text x="199" y="75" fill="#22c55e" font-size="12" font-weight="bold">x₀</text>
  <text x="236" y="120" fill="#4ea8de" font-size="11" font-weight="bold">∇f(x₀)</text>
  <text x="128" y="49" fill="#f97316" font-size="11" font-weight="bold">∇g(x₀)</text>
</svg>

> [!info] Warunek wystarczający II rzędu ($f, g \in C^2$)
> Dla wyznaczonego punktu $(x_0, \lambda)$ badamy określenie drugiej różniczki funkcji Lagrange'a $L''_{xx}(x_0, \lambda)(h, h) = h^T H_{xx} L(x_0, \lambda) h$ ograniczonej wyłącznie do wektorów $h \neq \vec{0}$ z **przestrzeni stycznej**:
> $$T_{x_0} H = \ker J_g(x_0) = \{h \in \mathbb{R}^N : J_g(x_0) \cdot h = \vec{0}\}$$
> - $h^T H_{xx} L(x_0, \lambda) h > 0$ dla każdego $h \in T_{x_0} H \setminus \{\vec{0}\}$ $\implies$ **minimum warunkowe właściwe**,
> - $h^T H_{xx} L(x_0, \lambda) h < 0$ dla każdego $h \in T_{x_0} H \setminus \{\vec{0}\}$ $\implies$ **maksimum warunkowe właściwe**,
> - forma przyjmuje oba znaki na $T_{x_0} H$ $\implies$ **brak ekstremum warunkowego**.

> [!warning] Pułapki kolokwialne
> - **Obowiązkowe sprawdzenie rangi $\operatorname{rk}(J_g(x)) = M$:** dla pojedynczego warunku ($M = 1$) sprawdź, czy na zbiorze $H$ nie istnieją punkty, w których $\nabla g(x) = \vec{0}$. Jeśli takie punkty istnieją, metoda Lagrange'a jest na nich „ślepa” i trzeba zbadać je osobno.
> - **Nie badaj $H_{xx} L(x_0, \lambda)$ na całym $\mathbb{R}^N$:** druga różniczka $L''_{xx}$ nie musi być określona w całym $\mathbb{R}^N$ — ma być dodatnio lub ujemnie określona tylko dla wektorów $h$ spełniających $J_g(x_0) h = \vec{0}$!

> [!tip]- Intuicja geometryczna (równoległość gradientów)
> Szukając najwyższej poziomicy $f = c$, która jeszcze dotyka krzywej ograniczeń $g = 0$, trafiamy na punkt **styczności** obu krzywych. W punkcie styczności obie krzywe mają wspólną prostą styczną, a więc ich wektory normalne ($\nabla f(x_0)$ oraz $\nabla g(x_0)$) muszą być **równoległe**: $\nabla f(x_0) = -\lambda \nabla g(x_0)$.

> [!example]- Ekstrema warunkowe $f(x, y) = x + y$ na okręgu $x^2 + y^2 = 2$
> 1. **Warunek rangi:** $g(x, y) = x^2 + y^2 - 2$, $\nabla g = (2x, 2y) = \vec{0} \iff (0, 0) \notin H \implies \operatorname{rk}(J_g) = 1$ na całym okręgu $H$.
> 2. **Funkcja Lagrange'a:** $L(x, y, \lambda) = x + y + \lambda(x^2 + y^2 - 2)$.
>    $$\begin{cases} 1 + 2\lambda x = 0 \implies x = -\frac{1}{2\lambda} \\ 1 + 2\lambda y = 0 \implies y = -\frac{1}{2\lambda} \\ x^2 + y^2 = 2 \end{cases} \implies \frac{1}{4\lambda^2} + \frac{1}{4\lambda^2} = 2 \implies \lambda = \pm\frac{1}{2}$$
> 3. **Kandydaci i rozstrzygnięcie:** dla $\lambda = -\frac{1}{2}$ mamy $P_1(1, 1)$ ($f = 2$, maksimum warunkowe), a dla $\lambda = \frac{1}{2}$ mamy $P_2(-1, -1)$ ($f = -2$, minimum warunkowe — okrąg $H$ jest zwarty, więc z Tw. Weierstrassa to ekstrema globalne na $H$).

---

← [[Definicja - Ekstremum lokalne|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Wartość najmniejsza i największa funkcji na zbiorze|Następna]] →
