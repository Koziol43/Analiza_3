---
typ: definicja
tags:
  - analiza3
  - definicja
  - funkcje_wielu_zmiennych
  - wykresy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
  - "[[Schemat - Szkicowanie wykresów na podstawie poziomic]]"
  - "[[Definicja - Gradient funkcji]]"
---
# Definicja - Poziomica wykresu

> [!abstract] Poziomica (warstwica) funkcji dwóch zmiennych
> **Poziomicą** wykresu funkcji $f: D \to \mathbb{R}$ ($D \subseteq \mathbb{R}^2$) odpowiadającą stałej $c \in \mathbb{R}$ nazywamy zbiór wszystkich punktów dziedziny, w których funkcja przyjmuje wartość $c$:
> $$P_c = \{(x, y) \in D : f(x, y) = c\}$$
>
> **Interpretacja geometryczna:** Poziomica $P_c$ to rzut prostokątny na płaszczyznę $OXY$ krzywej powstałej z przecięcia powierzchni $z = f(x, y)$ płaszczyzną poziomą $z = c$.

<svg viewBox="0 0 360 185" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-p" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="85" y1="155" x2="85" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-p)"/>
  <line x1="85" y1="155" x2="165" y2="155" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-p)"/>
  <line x1="85" y1="155" x2="32" y2="180" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-p)"/>
  <path d="M 35 42 Q 85 245 135 42" fill="none" stroke="#4ea8de" stroke-width="2.2"/>
  <ellipse cx="85" cy="52" rx="46" ry="11" fill="#4ea8de" fill-opacity="0.14" stroke="#4ea8de" stroke-width="1.8"/>
  <ellipse cx="85" cy="105" rx="31" ry="8" fill="#f97316" fill-opacity="0.18" stroke="#f97316" stroke-width="1.8"/>
  <text x="91" y="24" fill="currentColor" font-size="11">z</text>
  <text x="158" y="149" fill="currentColor" font-size="11">y</text>
  <text x="23" y="177" fill="currentColor" font-size="11">x</text>
  <text x="135" y="55" fill="#4ea8de" font-size="11">z = c₂</text>
  <text x="120" y="108" fill="#f97316" font-size="11">z = c₁</text>

  <line x1="168" y1="95" x2="205" y2="95" stroke="currentColor" stroke-width="1.4" stroke-dasharray="4,3" marker-end="url(#arr-p)"/>
  <text x="172" y="86" fill="currentColor" font-size="10">rzut</text>

  <line x1="215" y1="95" x2="345" y2="95" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-p)"/>
  <line x1="280" y1="165" x2="280" y2="25" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-p)"/>
  <circle cx="280" cy="95" r="46" fill="none" stroke="#4ea8de" stroke-width="2"/>
  <circle cx="280" cy="95" r="27" fill="none" stroke="#f97316" stroke-width="2"/>
  <circle cx="280" cy="95" r="2.5" fill="currentColor"/>
  <text x="339" y="89" fill="currentColor" font-size="11">x</text>
  <text x="286" y="31" fill="currentColor" font-size="11">y</text>
  <text x="315" y="54" fill="#4ea8de" font-size="11">c₂</text>
  <text x="301" y="75" fill="#f97316" font-size="11">c₁</text>
</svg>

> [!info] Własności użytkowe
> - **Rozłączność:** poziomice odpowiadające różnym wysokościom $c_1 \neq c_2$ nigdy się nie przecinają ($P_{c_1} \cap P_{c_2} = \emptyset$).
> - **Związek z gradientem:** w każdym punkcie różniczkowalności, gdzie $\nabla f(x_0, y_0) \neq \vec{0}$, wektor [[Definicja - Gradient funkcji|gradientu]] jest **prostopadły** do stycznej do poziomicy przechodzącej przez $(x_0, y_0)$.
> - **Gęstość warstwie:** im bliżej siebie leżą poziomice (dla stałego kroku $\Delta c$), tym bardziej stromy jest wykres.

> [!warning] Pułapki kolokwialne
> - Zawsze określaj **dopuszczalny zakres parametru $c$** (dla $c$ spoza zbioru wartości funkcji poziomica jest zbiorem pustym $P_c = \emptyset$).
> - Poziomice rysuje się **na płaszczyźnie $OXY$ (2D)** linią ciągłą, podpisując każdą krzywą odpowiednią wartością $c$.

> [!tip]- Intuicja
> Poziomica działa dokładnie tak samo jak warstwica na mapie topograficznej: łączy wszystkie punkty terenu leżące na tej samej wysokości nad poziomem morza.

> [!example]- Lista 1, zad. 3 – Równania poziomic i zakresy parametru $c$ (3a–3g)
> - **3a) $f(x, y) = x^2 + y^2$:** $x^2 + y^2 = c$ $\implies$ okręgi o promieniu $\sqrt{c}$ dla $c > 0$, punkt $(0, 0)$ dla $c = 0$, $\emptyset$ dla $c < 0$.
> - **3b) $f(x, y) = 2 - x^2 - y^2$:** $x^2 + y^2 = 2 - c$ $\implies$ okręgi o promieniu $\sqrt{2 - c}$ dla $c < 2$, punkt $(0, 0)$ dla $c = 2$, $\emptyset$ dla $c > 2$.
> - **3c) $f(x, y) = x + y - 1$:** $y = -x + c + 1$ $\implies$ rodzina prostych równoległych dla każdego $c \in \mathbb{R}$.
> - **3d) $f(x, y) = \dfrac{1}{1 + x^2 + y^2}$:** $x^2 + y^2 = \dfrac{1 - c}{c}$ $\implies$ okręgi dla $c \in (0, 1)$, punkt $(0, 0)$ dla $c = 1$, $\emptyset$ dla $c \leqslant 0$ lub $c > 1$.
> - **3e) $f(x, y) = -\sqrt{9 - y^2}$:** $y = \pm\sqrt{9 - c^2}$ $\implies$ pary prostych równoległych do $OX$ dla $c \in (-3, 0]$, prosta $y = 0$ dla $c = -3$, $\emptyset$ poza $[-3, 0]$.
> - **3f) $f(x, y) = x^2 - y^2$:** $x^2 - y^2 = c$ $\implies$ dwie proste $y = \pm x$ dla $c = 0$, hiperbole dla $c \neq 0$.
> - **3g) $z = -\sqrt{x^2 + y^2}$:** $x^2 + y^2 = c^2$ $\implies$ okręgi o promieniu $\vert{}c\vert{}$ dla $c < 0$, punkt $(0, 0)$ dla $c = 0$, $\emptyset$ dla $c > 0$.

---

← [[Definicja - Dziedzina funkcji wielu zmiennych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zestawienie - Popularne wykresy, powierzchnie i bryły|Następna]] →
