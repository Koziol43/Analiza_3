---
typ: definicja
tags:
  - analiza3
  - definicja
  - granice
  - funkcje_wielu_zmiennych
  - cauchy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Granica funkcji w sensie Heinego]]"
  - "[[Definicja - Ciągłość funkcji w punkcie]]"
  - "[[Schemat - Badanie istnienia granicy funkcji wielu zmiennych]]"
---
# Definicja - Granica funkcji w sensie Cauchy'ego

> [!abstract] Definicja epsilonowo-deltowa ($\varepsilon$-$\delta$) granicy w $\mathbb{R}^N$
> Niech $P_0 \in \mathbb{R}^N$ będzie punktem skupienia dziedziny $D \subseteq \mathbb{R}^N$. Funkcja $f: D \to \mathbb{R}$ ma w punkcie $P_0$ **granicę właściwą** $L \in \mathbb{R}$, co zapisujemy $\lim_{P \to P_0} f(P) = L$, jeżeli:
> $$\forall \varepsilon > 0 \; \exists \delta > 0 \; \forall P \in D : \big( 0 < \|P - P_0\| < \delta \implies |f(P) - L| < \varepsilon \big)$$
> *(gdzie $\|P - P_0\| = d(P, P_0)$ to odległość euklidesowa w $\mathbb{R}^N$, a warunek $0 < \|P - P_0\| < \delta$ oznacza nakłutą kulę $B(P_0, \delta) \setminus \{P_0\}$).*

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-c" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="20" y1="92" x2="170" y2="92" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-c)"/>
  <line x1="95" y1="160" x2="95" y2="20" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-c)"/>
  <circle cx="95" cy="92" r="44" fill="#4ea8de" fill-opacity="0.16" stroke="#4ea8de" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="95" cy="92" r="4" fill="none" stroke="#ef4444" stroke-width="2"/>
  <circle cx="116" cy="74" r="3.5" fill="#22c55e"/>
  <text x="163" y="86" fill="currentColor" font-size="11">x</text>
  <text x="101" y="27" fill="currentColor" font-size="11">y</text>
  <text x="64" y="108" fill="#ef4444" font-size="11">P₀ ∉ kuli</text>
  <text x="121" y="72" fill="#22c55e" font-size="11">P</text>
  <text x="45" y="44" fill="#4ea8de" font-size="11">B(P₀, δ) \ {P₀}</text>

  <path d="M 178 82 Q 210 62 242 82" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr-c)"/>
  <text x="206" y="65" fill="currentColor" font-size="12" font-style="italic">f</text>

  <line x1="285" y1="160" x2="285" y2="20" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-c)"/>
  <line x1="285" y1="52" x2="285" y2="132" stroke="#22c55e" stroke-width="4" opacity="0.5"/>
  <line x1="277" y1="52" x2="293" y2="52" stroke="#22c55e" stroke-width="1.8"/>
  <line x1="277" y1="132" x2="293" y2="132" stroke="#22c55e" stroke-width="1.8"/>
  <circle cx="285" cy="92" r="4" fill="none" stroke="#ef4444" stroke-width="2"/>
  <circle cx="285" cy="70" r="3.5" fill="#22c55e"/>
  <text x="291" y="27" fill="currentColor" font-size="11">ℝ</text>
  <text x="298" y="56" fill="#22c55e" font-size="11">L + ε</text>
  <text x="298" y="96" fill="#ef4444" font-size="11">L</text>
  <text x="298" y="136" fill="#22c55e" font-size="11">L − ε</text>
  <text x="252" y="74" fill="#22c55e" font-size="11">f(P)</text>
</svg>

> [!info] Równoważność i zastosowanie
> - Definicja Cauchy'ego jest **w pełni równoważna** [[Definicja - Granica funkcji w sensie Heinego|definicji Heinego]].
> - Jest formalną podstawą twierdzenia o trzech funkcjach oraz bezpośrednich dowodów z nierówności typu $|f(P) - L| \leqslant C \cdot \|P - P_0\|^\alpha$ (wtedy dobieramy $\delta = (\varepsilon / C)^{1/\alpha}$).

> [!warning] Pułapki kolokwialne
> - **Musi stać $0 < \|P - P_0\|$:** granica bada otoczenie wokół $P_0$, a nie sam punkt $P_0$ (funkcja w $P_0$ może przyjmować inną wartość albo nie istnieć).
> - **Kolejność kwantyfikatorów:** $\delta$ zależy od $\varepsilon$ ($\forall \varepsilon > 0 \; \exists \delta > 0$) — nigdy nie uzależniaj $\varepsilon$ od $\delta$.

> [!tip]- Intuicja
> Przeciwnik narzuca dowolnie wąski margines błędu $\varepsilon > 0$ wokół liczby $L$, a Ty musisz dobrać tak mały promień $\delta > 0$ wokół $P_0$, aby dla każdego punktu z nakłutej kuli $B(P_0, \delta) \setminus \{P_0\}$ wartość funkcji zmieściła się w przedziale $(L - \varepsilon, L + \varepsilon)$.

> [!example]- Lista 1, zad. 9c – Granica w $(0, 0)$ z oszacowaniem $\varepsilon$-$\delta$
> **Polecenie:** Zbadać istnienie granicy $f(x, y) = (x + y)\sin\dfrac{1}{x}\sin\dfrac{1}{y}$ w punkcie $(0, 0)$.
> - Dziedziną funkcji jest $D = \{(x, y) \in \mathbb{R}^2 : x \neq 0 \;\land\; y \neq 0\}$, a $(0, 0)$ jest jej punktem skupienia.
> - Korzystamy z ograniczeń $|\sin u| \leqslant 1$ oraz $|x| \leqslant \|(x, y)\|$, $|y| \leqslant \|(x, y)\|$:
>   $$0 \leqslant \left|(x + y)\sin\frac{1}{x}\sin\frac{1}{y} - 0\right| \leqslant |x + y| \cdot 1 \cdot 1 \leqslant |x| + |y| \leqslant 2\|(x, y) - (0, 0)\|$$
> - Dla dowolnego $\varepsilon > 0$ wystarczy przyjąć $\delta = \dfrac{\varepsilon}{2} > 0$: wówczas z $0 < \|(x, y) - (0, 0)\| < \delta$ wynika $|f(x, y) - 0| \leqslant 2\delta = \varepsilon$.
> - **Odpowiedź:** $\lim_{(x, y) \to (0, 0)} f(x, y) = 0$.

---

← [[Definicja - Granica funkcji w sensie Heinego|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Ciągłość funkcji w punkcie|Następna]] →
