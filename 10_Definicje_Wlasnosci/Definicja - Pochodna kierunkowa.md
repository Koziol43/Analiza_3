---
typ: definicja
tags:
  - analiza3
  - definicja
  - pochodna_kierunkowa
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Schemat - Obliczanie pochodnych kierunkowych z definicji]]"
---
# Definicja - Pochodna kierunkowa

> [!abstract] Pochodna kierunkowa funkcji $f: U \to \mathbb{R}$
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $x_0 \in U$, a $h \in \mathbb{R}^N \setminus \{0\}$ niezerowym wektorem kierunkowym. **Pochodną kierunkową** funkcji $f$ w punkcie $x_0$ w kierunku wektora $h$ nazywamy granicę skończoną (o ile istnieje):
> $$\frac{\partial f}{\partial h}(x_0) = \lim_{t \to 0} \frac{f(x_0 + t h) - f(x_0)}{t}$$
> *(Stosuje się również oznaczenie $D_h f(x_0)$).*

<svg viewBox="0 0 340 165" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-pk-ax" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
    <marker id="arr-pk-h" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#f97316"/>
    </marker>
  </defs>
  <line x1="25" y1="138" x2="315" y2="138" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pk-ax)"/>
  <line x1="50" y1="152" x2="50" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pk-ax)"/>
  <ellipse cx="175" cy="82" rx="95" ry="48" fill="#4ea8de" fill-opacity="0.14" stroke="#4ea8de" stroke-width="1.8" stroke-dasharray="5,4"/>
  <line x1="95" y1="114" x2="265" y2="46" stroke="currentColor" stroke-width="1.3" stroke-dasharray="4,3" opacity="0.7"/>
  <line x1="165" y1="86" x2="235" y2="58" stroke="#f97316" stroke-width="2.6" marker-end="url(#arr-pk-h)"/>
  <circle cx="165" cy="86" r="4" fill="#22c55e"/>
  <circle cx="212" cy="67" r="3" fill="#f97316"/>
  <text x="308" y="132" fill="currentColor" font-size="11">x</text>
  <text x="56" y="23" fill="currentColor" font-size="11">y</text>
  <text x="92" y="54" fill="#4ea8de" font-size="12" font-weight="bold">U</text>
  <text x="152" y="104" fill="#22c55e" font-size="12">x₀</text>
  <text x="200" y="52" fill="#f97316" font-size="12" font-weight="bold">h</text>
  <text x="216" y="84" fill="#f97316" font-size="11">x₀ + th</text>
</svg>

> [!info] Własności użytkowe i skrót przez gradient
> - **Związek z różniczkowalnością:** jeżeli funkcja $f$ jest [[Definicja - Różniczkowalność funkcji w punkcie|różniczkowalna]] w punkcie $x_0$, to pochodna kierunkowa istnieje w **każdym** kierunku $h$ i wynosi:
>   $$\frac{\partial f}{\partial h}(x_0) = f'(x_0)(h) = \langle \nabla f(x_0), \, h \rangle$$
> - **Przypadek szczególny:** dla $i$-tego wersora bazy kanonicznej $h = e_i$ pochodna kierunkowa redukuje się do [[Definicja - Pochodna cząstkowa|pochodnej cząstkowej]] $\dfrac{\partial f}{\partial x_i}(x_0)$.

> [!warning] Pułapki kolokwialne
> - **Granica musi być skończona i obustronna:** dla $t \to 0^+$ i $t \to 0^-$ muszą wyjść równe liczby rzeczywiste (granica $\pm\infty$ oznacza **brak** pochodnej).
> - **Konwencja długości wektora $h$:** niektóre podręczniki wymagają $\Vert{}h\Vert{} = 1$. Na zadaniach z Listy 2 (np. zad. 1a dla $h = (3, 2)$) liczymy wprost dla podanego $h$ — jeśli prowadzący wymaga unormowania, podstaw $\hat{h} = \dfrac{h}{\Vert{}h\Vert{}}$.
> - **Implikacja tylko w jedną stronę:** istnienie pochodnych kierunkowych we wszystkich kierunkach **nie implikuje** różniczkowalności (ani nawet ciągłości) funkcji w punkcie $x_0$.

> [!tip]- Intuicja
> Pochodna kierunkowa mierzy tempo zmiany (nachylenie stycznej) funkcji $f$ w momencie, gdy stoimy w punkcie $x_0$ i poruszamy się po prostej wyznaczonej przez wektor $h$.

> [!example]- Lista 2, zad. 1 – Istnienie pochodnej kierunkowej z definicji (1a i 1b)
> - **1a) $f(x, y) = x^2 + xy + y^2$, $(x_0, y_0) = (1, 1)$, $h = (3, 2)$:**
>   - $f(1, 1) = 3$, oraz $f(1 + 3t, 1 + 2t) = (1 + 6t + 9t^2) + (1 + 5t + 6t^2) + (1 + 4t + 4t^2) = 3 + 15t + 19t^2$.
>   - $\dfrac{\partial f}{\partial h}(1, 1) = \lim_{t \to 0} \dfrac{(3 + 15t + 19t^2) - 3}{t} = \lim_{t \to 0} (15 + 19t) = \mathbf{15}$.
>   *(Dla wektora unormowanego $\hat{h} = \frac{h}{\sqrt{13}}$ wynik wynosi $\frac{15}{\sqrt{13}}$).*
> - **1b) $f(x, y) = \sqrt{x^2 + y^2}$, $(x_0, y_0) = (0, 0)$, $h = \left(\dfrac{\sqrt{2}}{2}, \dfrac{\sqrt{2}}{2}\right)$:**
>   - $f(0, 0) = 0$ oraz $f\!\left(\frac{\sqrt{2}}{2}t, \frac{\sqrt{2}}{2}t\right) = \sqrt{\frac{1}{2}t^2 + \frac{1}{2}t^2} = \sqrt{t^2} = \lvert t \rvert$.
>   - $\lim_{t \to 0^+} \dfrac{\lvert t \rvert}{t} = 1 \neq -1 = \lim_{t \to 0^-} \dfrac{\lvert t \rvert}{t} \implies$ pochodna kierunkowa **nie istnieje**.

---

← [[Schemat - Badanie ciągłości funkcji|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Pochodna cząstkowa|Następna]] →
