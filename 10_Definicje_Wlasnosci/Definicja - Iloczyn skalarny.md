---
typ: definicja
tags:
  - analiza3
  - definicja
  - przestrzen_Rn
  - geometria
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Gradient funkcji]]"
---
# Definicja - Iloczyn skalarny

> [!abstract] Iloczyn skalarny i kąt między wektorami w $\mathbb{R}^N$
> Dla wektorów $x = (x_1, \dots, x_N)$ i $y = (y_1, \dots, y_N)$ z $\mathbb{R}^N$ **standardowy iloczyn skalarny** definiujemy wzorem:
> $$\langle x, y \rangle = x_1 y_1 + x_2 y_2 + \dots + x_N y_N = \sum_{k=1}^{N} x_k y_k$$
>
> Jeżeli $x, y \in \mathbb{R}^N \setminus \{0\}$ oraz $\alpha \in [0, \pi]$ jest kątem między nimi, to:
> $$\cos \alpha = \frac{\langle x, y \rangle}{\Vert{}x\Vert{} \cdot \Vert{}y\Vert{}}$$

<svg viewBox="0 0 320 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-cur" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="currentColor"/>
    </marker>
    <marker id="arr-blue" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#4ea8de"/>
    </marker>
    <marker id="arr-org" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
      <path d="M0,0 L0,6 L7,3 z" fill="#f97316"/>
    </marker>
  </defs>
  <line x1="55" y1="145" x2="245" y2="145" stroke="#4ea8de" stroke-width="2.5" marker-end="url(#arr-blue)"/>
  <line x1="55" y1="145" x2="175" y2="35" stroke="#f97316" stroke-width="2.5" marker-end="url(#arr-org)"/>
  <line x1="178" y1="32" x2="247" y2="142" stroke="currentColor" stroke-width="1.6" stroke-dasharray="5,4"/>
  <path d="M 98 145 A 43 43 0 0 0 86 116" fill="none" stroke="#22c55e" stroke-width="2"/>
  <circle cx="55" cy="145" r="3.5" fill="currentColor"/>
  <text x="148" y="164" fill="#4ea8de" font-size="14" font-weight="bold">x</text>
  <text x="102" y="82" fill="#f97316" font-size="14" font-weight="bold">y</text>
  <text x="218" y="82" fill="currentColor" font-size="13">‖x − y‖</text>
  <text x="102" y="133" fill="#22c55e" font-size="14" font-weight="bold">α</text>
  <text x="38" y="158" fill="currentColor" font-size="12">0</text>
</svg>

> [!info] Kluczowe własności i tożsamości
> - **Symetria i dwuliniowość:** $\langle x, y \rangle = \langle y, x \rangle$, $\langle x_1 + x_2, y \rangle = \langle x_1, y \rangle + \langle x_2, y \rangle$, $\langle ax, y \rangle = a\langle x, y \rangle$.
> - **Kryterium prostopadłości (ortogonalności):** $x \perp y \iff \langle x, y \rangle = 0$.
> - **Tożsamość polaryzacyjna:** $\langle x, y \rangle = \dfrac{\Vert{}x + y\Vert{}^2 - \Vert{}x - y\Vert{}^2}{4}$.
> - **Nierówność Cauchy'ego-Schwarza:** $\vert{}\langle x, y \rangle\vert{} \leqslant \Vert{}x\Vert{} \cdot \Vert{}y\Vert{}$.

> [!warning] Pułapki kolokwialne
> - Pod znakiem sumy $\sum_{k=1}^N$ mnożymy konkretne **współrzędne** ($x_k y_k$), a nie cały wektor $y$ — pilnuj indeksów przy dowodzie rozdzielności.
> - Wzór na $\cos \alpha$ wymaga założenia, że oba wektory są **niezerowe** ($\Vert{}x\Vert{} > 0, \; \Vert{}y\Vert{} > 0$).

> [!tip]- Po ludzku (intuicja)
> Iloczyn skalarny $\langle x, y \rangle$ mierzy, jak bardzo dwa wektory „współpracują” ze sobą kierunkowo: jest dodatni, gdy tworzą kąt ostry, równy $0$, gdy są prostopadłe, i ujemny, gdy wskazują w przeciwne strony. W fizyce to gotowy przepis na pracę siły działającej pod kątem, a w Analizie 3 — podstawa definicji gradientu i pochodnej kierunkowej.

> [!tip]- Idea dowodu wzoru na kąt i tożsamości polaryzacyjnej
> - **Kąt $\alpha$:** przyrównaj dwa wzory na $\Vert{}x - y\Vert{}^2$: z twierdzenia cosinusów ($\Vert{}x\Vert{}^2 + \Vert{}y\Vert{}^2 - 2\Vert{}x\Vert{}\Vert{}y\Vert{}\cos\alpha$) oraz z rozwinięcia $\langle x - y, x - y \rangle$.
> - **Tożsamość polaryzacyjna:** rozpisz $\Vert{}x + y\Vert{}^2 = \Vert{}x\Vert{}^2 + 2\langle x, y \rangle + \Vert{}y\Vert{}^2$ oraz $\Vert{}x - y\Vert{}^2 = \Vert{}x\Vert{}^2 - 2\langle x, y \rangle + \Vert{}y\Vert{}^2$, a następnie odejmij stronami.

> [!example]- Lista 1, zad. 6 – Dowody własności iloczynu skalarnego
> Niech $x_1 = (a_1, \dots, a_N)$, $x_2 = (b_1, \dots, b_N)$, $y = (y_1, \dots, y_N) \in \mathbb{R}^N$.
>
> **a) Rozdzielność:**
> $$\langle x_1 + x_2, y \rangle = \sum_{k=1}^N (a_k + b_k) y_k = \sum_{k=1}^N (a_k y_k + b_k y_k) = \sum_{k=1}^N a_k y_k + \sum_{k=1}^N b_k y_k = \langle x_1, y \rangle + \langle x_2, y \rangle$$
>
> **b) Wzór na $\cos \alpha$ ($x, y \neq 0$):**
> Z twierdzenia cosinusów dla trójkąta o bokach $\Vert{}x\Vert{}, \Vert{}y\Vert{}, \Vert{}x - y\Vert{}$:
> $$\Vert{}x - y\Vert{}^2 = \Vert{}x\Vert{}^2 + \Vert{}y\Vert{}^2 - 2\Vert{}x\Vert{}\cdot\Vert{}y\Vert{}\cos\alpha$$
> Z definicji normy i dwuliniowości iloczynu skalarnego:
> $$\Vert{}x - y\Vert{}^2 = \langle x - y, x - y \rangle = \Vert{}x\Vert{}^2 - 2\langle x, y \rangle + \Vert{}y\Vert{}^2$$
> Porównując prawe strony i dzieląc przez $-2\Vert{}x\Vert{}\cdot\Vert{}y\Vert{} \neq 0$, otrzymujemy $\cos\alpha = \dfrac{\langle x, y \rangle}{\Vert{}x\Vert{}\cdot\Vert{}y\Vert{}}$.
>
> **c) Tożsamość polaryzacyjna:**
> $$\Vert{}x + y\Vert{}^2 - \Vert{}x - y\Vert{}^2 = \big(\Vert{}x\Vert{}^2 + 2\langle x, y \rangle + \Vert{}y\Vert{}^2\big) - \big(\Vert{}x\Vert{}^2 - 2\langle x, y \rangle + \Vert{}y\Vert{}^2\big) = 4\langle x, y \rangle$$
> Dzieląc stronami przez $4$, dostajemy $\langle x, y \rangle = \dfrac{\Vert{}x + y\Vert{}^2 - \Vert{}x - y\Vert{}^2}{4}$.

---

← [[Definicja - Norma wektora i jej własności|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Zbieżność ciągów w przestrzeni euklidesowej|Następna]] →
