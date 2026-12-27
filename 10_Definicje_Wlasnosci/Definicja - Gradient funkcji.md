---
typ: definicja
tags:
  - analiza3
  - definicja
  - gradient
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Definicja - Pochodna kierunkowa]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Definicja - Poziomica wykresu]]"
  - "[[Definicja - Iloczyn skalarny]]"
---
# Definicja - Gradient funkcji

> [!abstract] Gradient funkcji i ujęcie w przestrzeni dualnej $(\mathbb{R}^N)^*$
> Niech $f: U \to \mathbb{R}$ ($U \subseteq \mathbb{R}^N$ otwarty) posiada w punkcie $x_0 \in U$ wszystkie pochodne cząstkowe pierwszego rzędu. **Gradientem** funkcji $f$ w punkcie $x_0$ nazywamy wektor w $\mathbb{R}^N$:
> $$\nabla f(x_0) = \operatorname{grad} f(x_0) = \left(\frac{\partial f}{\partial x_1}(x_0), \, \frac{\partial f}{\partial x_2}(x_0), \, \dots, \, \frac{\partial f}{\partial x_N}(x_0)\right) \in \mathbb{R}^N$$
>
> **Ujęcie jako funkcjonał liniowy ($(\mathbb{R}^N)^*$):** jeśli $f$ jest różniczkowalna w $x_0$, to jej pochodna $f'(x_0) \in (\mathbb{R}^N)^*$ (funkcjonał liniowy $\mathbb{R}^N \to \mathbb{R}$) jednoznacznie utożsamia się z wektorem $\nabla f(x_0)$ poprzez iloczyn skalarny:
> $$f'(x_0)(h) = \langle \nabla f(x_0), \, h \rangle = \sum_{i=1}^{N} \frac{\partial f}{\partial x_i}(x_0) \cdot h_i$$

<svg viewBox="0 0 340 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-gr-b" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#ef4444"/>
    </marker>
    <marker id="arr-gr-g" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#22c55e"/>
    </marker>
  </defs>
  <path d="M 45 148 Q 140 105 245 135" fill="none" stroke="#4ea8de" stroke-width="1.6" opacity="0.6"/>
  <path d="M 65 112 Q 160 68 270 98" fill="none" stroke="#4ea8de" stroke-width="2.4"/>
  <path d="M 88 72 Q 180 32 292 60" fill="none" stroke="#4ea8de" stroke-width="1.6" opacity="0.6"/>
  <line x1="110" y1="97" x2="232" y2="75" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <line x1="170" y1="86" x2="225" y2="76" stroke="#22c55e" stroke-width="2.2" marker-end="url(#arr-gr-g)"/>
  <line x1="170" y1="86" x2="158" y2="22" stroke="#ef4444" stroke-width="2.6" marker-end="url(#arr-gr-b)"/>
  <path d="M 168 74 L 180 72 L 182 84" fill="none" stroke="currentColor" stroke-width="1.2"/>
  <circle cx="170" cy="86" r="4" fill="currentColor"/>
  <text x="252" y="138" fill="#4ea8de" font-size="11">f = c₁</text>
  <text x="275" y="102" fill="#4ea8de" font-size="11" font-weight="bold">f = c₂</text>
  <text x="296" y="63" fill="#4ea8de" font-size="11">f = c₃</text>
  <text x="26" y="34" fill="currentColor" font-size="11">(c₁ &lt; c₂ &lt; c₃)</text>
  <text x="176" y="102" fill="currentColor" font-size="12">x₀</text>
  <text x="108" y="34" fill="#ef4444" font-size="12" font-weight="bold">∇f(x₀)</text>
  <text x="226" y="70" fill="#22c55e" font-size="11">styczna</text>
</svg>

> [!info] Własności geometryczne (dla różniczkowalnej $f$ i $\nabla f(x_0) \neq 0$)
> - **Kierunek najszybszego wzrostu:** spośród wszystkich kierunków jednostkowych ($\|h\| = 1$) pochodna kierunkowa jest największa dla $\hat{h} = \dfrac{\nabla f(x_0)}{\|\nabla f(x_0)\|}$ i wynosi $\|\nabla f(x_0)\|$.
> - **Kierunek najszybszego spadku:** wektor $-\hat{h}$ (tempo zmiany $-\|\nabla f(x_0)\|$).
> - **Prostopadłość do poziomicy:** wektor $\nabla f(x_0)$ jest **ortogonalny** do przestrzeni stycznej do poziomicy (hiperpowierzchni) $\{x \in U : f(x) = f(x_0)\}$ w punkcie $x_0$.
> - **Punkty stacjonarne (krytyczne):** warunek konieczny istnienia ekstremum lokalnego to $\nabla f(x_0) = 0$.

> [!warning] Pułapki kolokwialne
> - **Wymiar gradientu:** dla funkcji dwóch zmiennych $f(x, y)$ gradient $\nabla f(x_0, y_0)$ jest wektorem w **$\mathbb{R}^2$** (leży na płaszczyźnie $OXY$), a nie wektorem 3D na wykresie.
> - **Kiedy wolno użyć $\langle \nabla f(x_0), h \rangle$:** wyłącznie wtedy, gdy funkcja jest **różniczkowalna** w $x_0$ (np. klasy $C^1$ w otoczeniu $x_0$) — samo istnienie gradientu nie wystarcza.

> [!tip]- Po ludzku (intuicja)
> Wyobraź sobie, że stoisz na zboczu góry opisanej wysokością $z = f(x, y)$: gradient $\nabla f(x_0, y_0)$ to strzałka narysowana na mapie (na płaszczyźnie $OXY$), która wskazuje kierunek **najbardziej stromego podejścia pod górę**, a jej długość mówi, jak bardzo jest stromo. Zawsze ustawia się dokładnie pod kątem prostym do linii poziomicy (ścieżki idącej na stałej wysokości).

> [!tip]- Idea dowodu kierunku najszybszego wzrostu i prostopadłości do poziomicy
> - **Najszybszy wzrost:** z nierówności Cauchy'ego-Schwarza dla $\|h\| = 1$ mamy $\frac{\partial f}{\partial h}(x_0) = \langle \nabla f(x_0), h \rangle = \|\nabla f(x_0)\| \cos\alpha$, co osiąga maksimum dla $\cos\alpha = 1$ (kierunek zgodny z $\nabla f(x_0)$).
> - **Prostopadłość do poziomicy:** dla dowolnej krzywej $r(t)$ leżącej na poziomicy ($f(r(t)) = c$, $r(0) = x_0$) różniczkujemy złożenie z reguły łańcucha: $0 = (f \circ r)'(0) = \langle \nabla f(x_0), r'(0) \rangle \implies \nabla f(x_0) \perp r'(0)$.

> [!example]- Lista 2, zad. 6 – Pochodne kierunkowe z wykorzystaniem gradientu (6a i 6b)
> - **6a) $f(x, y) = \sin x \cos y$, $p_0 = (0, \pi)$, $h = \left(-\dfrac{1}{2}, \dfrac{\sqrt{3}}{2}\right)$:**
>   - $f \in C^1(\mathbb{R}^2) \implies$ różniczkowalna w $p_0$.
>   - $\nabla f(x, y) = (\cos x \cos y, \; -\sin x \sin y) \implies \nabla f(0, \pi) = (-1, 0)$.
>   - $\dfrac{\partial f}{\partial h}(0, \pi) = \langle (-1, 0), (-\frac{1}{2}, \frac{\sqrt{3}}{2}) \rangle = \mathbf{\dfrac{1}{2}}$.
> - **6b) $f(x, y, z) = \dfrac{z - x}{z + y}$, $p_0 = (1, 0, -3)$, $h = \left(-\dfrac{6}{7}, \dfrac{3}{7}, -\dfrac{2}{7}\right)$:**
>   - Mianownik $z + y = -3 \neq 0$, więc $f \in C^1$ w otoczeniu $p_0$.
>   - $\nabla f(x, y, z) = \left(\dfrac{-1}{z + y}, \; \dfrac{x - z}{(z + y)^2}, \; \dfrac{x + y}{(z + y)^2}\right) \implies \nabla f(1, 0, -3) = \left(\dfrac{3}{9}, \dfrac{4}{9}, \dfrac{1}{9}\right)$.
>   - $\dfrac{\partial f}{\partial h}(1, 0, -3) = \dfrac{3}{9}\!\left(-\dfrac{6}{7}\right) + \dfrac{4}{9}\cdot\dfrac{3}{7} + \dfrac{1}{9}\!\left(-\dfrac{2}{7}\right) = \mathbf{-\dfrac{8}{63}}$.

---

← [[Twierdzenie - Schwarza o pochodnych mieszanych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Różniczkowalność funkcji w punkcie|Następna]] →
