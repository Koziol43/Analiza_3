---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - twierdzenie_fubiniego
  - twierdzenie_lebesguea
  - calka_riemanna
aliases:
  - "Twierdzenie Fubiniego"
  - "Całki iterowane"
  - "Twierdzenie Lebesgue'a"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Kostka N-wymiarowa i jej objętość]]"
  - "[[Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana]]"
  - "[[Definicja - Zbiór normalny i regularny]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
---
# Twierdzenie - Fubiniego i Lebesgue'a o całkowalności

> [!abstract] Twierdzenie Lebesgue'a oraz Twierdzenie Fubiniego (kostka i zbiory normalne)
> **1. Twierdzenie Lebesgue'a (kryterium całkowalności Riemanna):**
> Niech $C \subset \mathbb{R}^N$ będzie kostką domkniętą, a $f: C \to \mathbb{R}$ funkcją **ograniczoną**. Funkcja $f$ jest całkowalna w sensie Riemanna na $C$ **wtedy i tylko wtedy**, gdy zbiór jej punktów nieciągłości jest **zbiorem nieistotnym** (miary zero w sensie Lebesgue'a).
>
> **2. Twierdzenie Fubiniego na kostce $C = X \times Y$ ($X \subset \mathbb{R}^m, \; Y \subset \mathbb{R}^{N-m}$):**
> Jeśli $f: C \to \mathbb{R}$ jest całkowalna na $C$, to dla cięć $f_x(y) = f(x, y)$ zachodzą równości z całkami dolnymi i górnymi:
> $$\int_C f(z)\,dz = \int_X \left(\underline{\int_Y} f_x(y)\,dy\right) dx = \int_X \left(\overline{\int_Y} f_x(y)\,dy\right) dx$$
> **Wniosek dla funkcji ciągłej $f \in C(C)$:** kolejność całkowania jest dowolna:
> $$\int_{X \times Y} f(x, y)\,d(x, y) = \int_X \left(\int_Y f(x, y)\,dy\right) dx = \int_Y \left(\int_X f(x, y)\,dx\right) dy$$

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-fub" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="78" y1="132" x2="78" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-fub)"/>
  <line x1="78" y1="132" x2="318" y2="132" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-fub)"/>
  <line x1="78" y1="132" x2="28" y2="164" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-fub)"/>
  <polygon points="104,142 252,142 288,118 140,118" fill="#4ea8de" fill-opacity="0.16" stroke="#4ea8de" stroke-width="1.8"/>
  <path d="M 104,76 Q 178,42 252,66 L 288,42 Q 214,18 140,52 Z" fill="#4ea8de" fill-opacity="0.22" stroke="#4ea8de" stroke-width="1.8"/>
  <line x1="104" y1="142" x2="104" y2="76" stroke="#4ea8de" stroke-width="1.4"/>
  <line x1="252" y1="142" x2="252" y2="66" stroke="#4ea8de" stroke-width="1.4"/>
  <line x1="288" y1="118" x2="288" y2="42" stroke="#4ea8de" stroke-width="1.4"/>
  <polygon points="172,142 208,118 208,40 172,62" fill="#f97316" fill-opacity="0.34" stroke="#f97316" stroke-width="2.2"/>
  <text x="84" y="23" fill="currentColor" font-size="11">z</text>
  <text x="313" y="125" fill="currentColor" font-size="11">x</text>
  <text x="20" y="166" fill="currentColor" font-size="11">y</text>
  <text x="166" y="158" fill="#f97316" font-size="11" font-weight="bold">ustalone x</text>
  <text x="214" y="76" fill="#f97316" font-size="11" font-weight="bold">plaster A(x)</text>
  <text x="148" y="26" fill="#4ea8de" font-size="11">z = f(x, y)</text>
</svg>

> [!info]- Rozszerzenie: zbiory mierzalne i zbiory normalne ($OX$ oraz $OY$)
> **1. Twierdzenie Fubiniego na zbiorze mierzalnym $A \subseteq X \times Y$:**
> Niech $A$ będzie mierzalny w sensie Jordana, $f: A \to \mathbb{R}$ całkowalna (w szczególności **ciągła i ograniczona** na $A$), cięcie $A_x = \{y \in Y : (x, y) \in A\}$ oraz rzut $A_1 = \{x \in X : A_x \neq \emptyset\}$. Jeśli $A_x$ i $A_1$ są mierzalne, to:
> $$\int_A f(z)\,dz = \int_{A_1} \left(\int_{A_x} f(x, y)\,dy\right) dx$$
>
> **2. Wzory dla zbiorów normalnych w $\mathbb{R}^2$ ($f \in C(D)$):**
> - **Normalny względem $OX$** ($a \leqslant x \leqslant b, \; \varphi(x) \leqslant y \leqslant \psi(x)$):
>   $$\iint_D f(x, y)\,dx\,dy = \int_a^b \left(\int_{\varphi(x)}^{\psi(x)} f(x, y)\,dy\right) dx$$
> - **Normalny względem $OY$** ($c \leqslant y \leqslant d, \; \alpha(y) \leqslant x \leqslant \beta(y)$):
>   $$\iint_D f(x, y)\,dx\,dy = \int_c^d \left(\int_{\alpha(y)}^{\beta(y)} f(x, y)\,dx\right) dy$$

> [!info] Własność rozdzielania zmiennych na kostce (szybki skrót)
> Jeśli $C = [a, b] \times [c, d]$, a funkcja podcałkowa jest iloczynem $f(x, y) = g(x)\cdot h(y)$, całka podwójna rozpada się na iloczyn dwóch całek pojedynczych:
> $$\iint_{[a,b]\times[c,d]} g(x)h(y)\,dx\,dy = \left(\int_a^b g(x)\,dx\right)\cdot\left(\int_c^d h(y)\,dy\right)$$

> [!tip]- Po ludzku (intuicja)
> **Twierdzenie Lebesgue'a** mówi, że całka Riemanna „wybacza” nieciągłości funkcji, o ile pojawiają się one tylko na cienkim zbiorze miary zero (np. wzdłuż kilku krzywych). **Twierdzenie Fubiniego** to z kolei zasada krojenia chleba na kromki: zamiast liczyć objętość całej bryły naraz, możesz pokroić ją na cienkie plastry wzdłuż osi $x$, policzyć pole każdego plastra (całka wewnętrzna po $y$), a potem zsumować wszystkie plastry (całka zewnętrzna po $x$).

> [!example]- Przykład z wykładu – Całka iterowana na kostce $C = [0, \pi] \times \left[0, \frac{\pi}{2}\right]$
> Obliczyć $\iint_C (x^2 y - \sin x \cos y)\,dx\,dy$ dla $C = [0, \pi] \times \left[0, \frac{\pi}{2}\right]$:
> $$\begin{aligned}
> \iint_C (x^2 y - \sin x \cos y)\,dx\,dy &= \int_0^{\pi/2} \left( \int_0^{\pi} (x^2 y - \sin x \cos y)\,dx \right) dy \\
> &= \int_0^{\pi/2} \left[ \frac{x^3}{3}y + \cos x \cos y \right]_{x=0}^{x=\pi} dy \\
> &= \int_0^{\pi/2} \left( \frac{\pi^3}{3}y - 2\cos y \right) dy = \left[ \frac{\pi^3}{6}y^2 - 2\sin y \right]_0^{\pi/2} = \frac{\pi^5}{24} - 2
> \end{aligned}$$

---

← [[Definicja - Miara Jordana i zastosowania geometryczne całek|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - O zamianie zmiennych w całce wielokrotnej|Następna]] →
