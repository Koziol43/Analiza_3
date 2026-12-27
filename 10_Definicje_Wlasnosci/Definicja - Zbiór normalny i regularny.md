---
typ: definicja
tags:
  - analiza3
  - definicja
  - zbior_normalny
  - zbior_regularny
  - calka_wielokrotna
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
---
# Definicja - Zbiór normalny i regularny

> [!abstract] Obszary normalne (w $\mathbb{R}^2$ i $\mathbb{R}^3$) oraz obszar regularny
> 1. **Zbiór normalny względem osi $OX$ (w $\mathbb{R}^2$):** zbiór postaci:
>    $$D = \{(x, y) \in \mathbb{R}^2 : a \leqslant x \leqslant b, \;\; \varphi(x) \leqslant y \leqslant \psi(x)\}$$
>    gdzie funkcje $\varphi, \psi: [a, b] \to \mathbb{R}$ są **ciągłe** oraz $\varphi(x) \leqslant \psi(x)$ dla każdego $x \in [a, b]$.
> 2. **Zbiór normalny względem osi $OY$ (w $\mathbb{R}^2$):** zbiór postaci:
>    $$D = \{(x, y) \in \mathbb{R}^2 : c \leqslant y \leqslant d, \;\; \alpha(y) \leqslant x \leqslant \beta(y)\}$$
>    gdzie funkcje $\alpha, \beta: [c, d] \to \mathbb{R}$ są **ciągłe** oraz $\alpha(y) \leqslant \beta(y)$ dla każdego $y \in [c, d]$.
> 3. **Zbiór normalny w $\mathbb{R}^3$ (np. względem płaszczyzny $OXY$):** zbiór postaci:
>    $$D = \{(x, y, z) \in \mathbb{R}^3 : (x, y) \in D_{xy}, \;\; \varphi(x, y) \leqslant z \leqslant \psi(x, y)\}$$
>    gdzie $D_{xy} \subset \mathbb{R}^2$ jest obszarem normalnym na płaszczyźnie, a $\varphi, \psi: D_{xy} \to \mathbb{R}$ są ciągłe ($\varphi \leqslant \psi$).
> 4. **Zbiór regularny:** zbiór $D \subset \mathbb{R}^2$, który jest sumą **skończonej** liczby zbiorów normalnych $D = D_1 \cup D_2 \cup \dots \cup D_k$ o **rozłącznych wnętrzach** ($\operatorname{int} D_i \cap \operatorname{int} D_j = \emptyset$ dla $i \neq j$).

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-nm" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
    <marker id="arr-nm-o" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#f97316"/>
    </marker>
  </defs>
  <line x1="15" y1="145" x2="170" y2="145" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-nm)"/>
  <line x1="30" y1="160" x2="30" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-nm)"/>
  <path d="M 52 52 Q 95 22 142 46 L 142 112 Q 95 132 52 116 Z" fill="#4ea8de" fill-opacity="0.2" stroke="#4ea8de" stroke-width="2"/>
  <line x1="52" y1="116" x2="52" y2="145" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="142" y1="112" x2="142" y2="145" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="96" y1="122" x2="96" y2="38" stroke="#f97316" stroke-width="2.2" marker-end="url(#arr-nm-o)"/>
  <text x="163" y="139" fill="currentColor" font-size="11">x</text>
  <text x="36" y="23" fill="currentColor" font-size="11">y</text>
  <text x="48" y="158" fill="currentColor" font-size="11">a</text>
  <text x="139" y="158" fill="currentColor" font-size="11">b</text>
  <text x="76" y="27" fill="#4ea8de" font-size="11">y = ψ(x)</text>
  <text x="76" y="136" fill="#4ea8de" font-size="11">y = φ(x)</text>
  <text x="52" y="172" fill="#f97316" font-size="10">Normalny wzgl. OX</text>
  <line x1="195" y1="145" x2="348" y2="145" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-nm)"/>
  <line x1="212" y1="160" x2="212" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-nm)"/>
  <path d="M 244 42 Q 222 85 248 122 L 318 122 Q 344 85 312 42 Z" fill="#22c55e" fill-opacity="0.2" stroke="#22c55e" stroke-width="2"/>
  <line x1="212" y1="42" x2="244" y2="42" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="212" y1="122" x2="248" y2="122" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <line x1="236" y1="84" x2="328" y2="84" stroke="#f97316" stroke-width="2.2" marker-end="url(#arr-nm-o)"/>
  <text x="341" y="139" fill="currentColor" font-size="11">x</text>
  <text x="218" y="23" fill="currentColor" font-size="11">y</text>
  <text x="198" y="46" fill="currentColor" font-size="11">d</text>
  <text x="198" y="126" fill="currentColor" font-size="11">c</text>
  <text x="218" y="75" fill="#22c55e" font-size="10">α(y)</text>
  <text x="322" y="75" fill="#22c55e" font-size="10">β(y)</text>
  <text x="235" y="172" fill="#f97316" font-size="10">Normalny wzgl. OY</text>
</svg>

> [!info] Własności użytkowe
> - **Mierzalność:** każdy zbiór normalny (oraz każdy zbiór regularny) jest **mierzalny w sensie Jordana** (ponieważ wykres funkcji ciągłej ma miarę Jordana zero).
> - **Addytywność na obszarze regularnym $D = D_1 \cup \dots \cup D_k$:** ponieważ części wspólne $D_i \cap D_j$ leżą na krzywych brzegowych (miary zero), zachodzi:
>   $$\iint_D f(x, y)\,dx\,dy = \sum_{i=1}^{k} \iint_{D_i} f(x, y)\,dx\,dy$$

> [!warning] Pułapki kolokwialne
> - **Stałe granice zawsze w całce zewnętrznej:** w opisie normalnym względem $OX$ liczby $a, b$ dotyczą zmiennej $x$, a funkcje $\varphi(x), \psi(x)$ zmiennej $y$ — nigdy nie wstawiaj zmiennych do granic zewnętrznej całki!
> - **Pierścień kołowy $1 \leqslant x^2 + y^2 \leqslant 4$:** nie jest zbiorem normalnym jako całość (pionowa prosta przecina go w dwóch rozłącznych odcinkach), ale jest **obszarem regularnym** (można go podzielić prostymi na 4 obszary normalne lub policzyć we współrzędnych biegunowych).

> [!tip]- Po ludzku (intuicja)
> Obszar **normalny** względem osi $OX$ to figura, przez którą każda pionowa kreska przechodzi dokładnie raz: wchodzi jedną „podłogą” $y = \varphi(x)$ i wychodzi jednym „sufitem” $y = \psi(x)$ bez żadnych wcięć po drodze. Jeśli figura ma bardziej skomplikowany kształt (np. pierścień albo serce), tniemy ją prostymi na kilka prostych kawałków normalnych — tak właśnie powstaje zbiór **regularny**.

> [!example]- Lista 3, zad. 2.3 – Wybór osi normalności (jeden obszar wzgl. $OY$ zamiast dwóch wzgl. $OX$)
> Obszar $D$ ograniczony krzywymi $y = \sqrt{x}$, $y = 2 - x$ oraz osią $OX$ ($y = 0$):
> - **Względem $OX$** wymaga rozbicia na dwa obszary ($x \in [0, 1]$ pod $y = \sqrt{x}$ oraz $x \in [1, 2]$ pod $y = 2 - x$).
> - **Względem $OY$** jest jednym obszarem normalnym: $0 \leqslant y \leqslant 1$ oraz $y^2 \leqslant x \leqslant 2 - y$:
>   $$\iint_D 15x\,dx\,dy = \int_0^1 \left(\int_{y^2}^{2-y} 15x\,dx\right) dy = \frac{15}{2}\int_0^1 \big((2 - y)^2 - y^4\big)\,dy = \frac{15}{2}\left(\frac{7}{3} - \frac{1}{5}\right) = \mathbf{16}$$

---

← [[Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Miara Jordana i zastosowania geometryczne całek|Następna]] →
