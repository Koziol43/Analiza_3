---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - twierdzenie_stokesa
  - rotacja
  - cyrkulacja
  - analiza_wektorowa
aliases:
  - "Stokes"
  - "Cyrkulacja i rotacja"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Twierdzenie - Greena]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Twierdzenie - Stokesa

> [!abstract] Twierdzenie Stokesa (związek cyrkulacji po brzegu płata ze strumieniem rotacji)
> Niech $\Sigma \subseteq \mathbb{R}^3$ będzie zorientowanym, kawałkami gładkim płatem powierzchniowym z polem jednostkowych wektorów normalnych $\vec{n}$, ograniczonym kawałkami gładką, zamkniętą krzywą brzegową $\partial \Sigma$ zorientowaną **zgodnie (dodatnio)** z orientacją płata $\Sigma$ (reguła prawej dłoni: gdy kciuk wskazuje kierunek $\vec{n}$, zgięte palce wskazują kierunek obiegu $\partial \Sigma$).
>
> Jeżeli pole wektorowe $F = (P, Q, R): U \to \mathbb{R}^3$ jest klasy $C^1(U)$ na pewnym otwartym otoczeniu $U \supseteq \Sigma$, to zachodzi równość:
> $$\oint_{\partial \Sigma} \langle F, d\gamma \rangle = \iint_{\Sigma} \langle \operatorname{rot} F, \, \vec{n} \rangle \, dS$$
> W zapisie współrzędnym:
> $$\oint_{\partial \Sigma} P \, dx + Q \, dy + R \, dz = \iint_{\Sigma} \left(\frac{\partial R}{\partial y} - \frac{\partial Q}{\partial z}\right) dy \wedge dz + \left(\frac{\partial P}{\partial z} - \frac{\partial R}{\partial x}\right) dz \wedge dx + \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx \wedge dy$$

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-st-r" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#ef4444"/>
    </marker>
    <marker id="arr-st-g" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#22c55e"/>
    </marker>
  </defs>
  <path d="M 80 116 C 95 28, 265 28, 280 116" fill="#4ea8de" fill-opacity="0.22" stroke="#4ea8de" stroke-width="2.2"/>
  <ellipse cx="180" cy="116" rx="100" ry="26" fill="#4ea8de" fill-opacity="0.1" stroke="#22c55e" stroke-width="2.6"/>
  <path d="M 164 142 L 200 142" fill="none" stroke="#22c55e" stroke-width="2.8" marker-end="url(#arr-st-g)"/>
  <line x1="180" y1="50" x2="180" y2="14" stroke="#ef4444" stroke-width="2.6" marker-end="url(#arr-st-r)"/>
  <circle cx="180" cy="50" r="3.5" fill="#ef4444"/>
  <text x="190" y="26" fill="#ef4444" font-size="12" font-weight="bold">n (kciuk)</text>
  <text x="120" y="84" fill="#4ea8de" font-size="13" font-weight="bold">Σ (rot F)</text>
  <text x="208" y="156" fill="#22c55e" font-size="11" font-weight="bold">∂Σ (palce prawej dłoni)</text>
  <text x="66" y="172" fill="currentColor" font-size="11">Cyrkulacja po brzegu ∂Σ = strumień rot F przez płat Σ</text>
</svg>

> [!info] Kluczowe własności i związki z innymi twierdzeniami
> - **Uogólnienie twierdzenia Greena:** gdy płat $\Sigma = D$ leży płasko na płaszczyźnie $OXY$ z orientacją w górę $\vec{n} = (0, 0, 1)$ oraz $F = (P, Q, 0)$, to $\langle \operatorname{rot} F, \vec{n} \rangle = \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}$, a twierdzenie Stokesa redukuje się dokładnie do [[Twierdzenie - Greena|twierdzenia Greena]].
> - **Niezależność strumienia rotacji od wyboru płata o tym samym brzegu:** dla dowolnych dwóch zorientowanych płatów $\Sigma_1$ i $\Sigma_2$ mających ten sam zorientowany brzeg $\partial \Sigma_1 = \partial \Sigma_2 = L$:
>   $$\iint_{\Sigma_1} \langle \operatorname{rot} F, \vec{n}_1 \rangle \, dS = \iint_{\Sigma_2} \langle \operatorname{rot} F, \vec{n}_2 \rangle \, dS = \oint_L \langle F, d\gamma \rangle$$
>   *(Można więc zamienić trudną czaszę, np. paraboloidę, na płaski dysk leżący w płaszczyźnie jej brzegu!)*
> - **Powierzchnia zamknięta ($\partial \Sigma = \emptyset$):** strumień rotacji $\iint_\Sigma \langle \operatorname{rot} F, \vec{n} \rangle \, dS = 0$ (zgodne z $\operatorname{div}(\operatorname{rot} F) = 0$ w twierdzeniu Gaussa-Ostrogradskiego).

> [!warning] Pułapki egzaminacyjne
> - **Zgodność orientacji $\partial \Sigma$ i $\vec{n}$:** zawsze sprawdź regułą prawej dłoni! Jeśli brzeg $L$ jest zorientowany przeciwnie do orientacji indukowanej przez $\vec{n}$, wynik ma przeciwny znak.
> - **Dwie strony zastosowania Stokesa:**
>   1. **Krzywa 3D $\to$ Płat (najczęstsze):** gdy krzywa $L$ leży na przecięciu płaszczyzny z walcem/sferą, zamiast parametryzować elipsę w 3D, rozepnij na $L$ płaski fragment tej płaszczyzny (ma stały wektor normalny $\vec{n}$!).
>   2. **Skomplikowany płat $\to$ Brzeg (lub prostszy płat):** gdy całka powierzchniowa ma postać $\iint_\Sigma \langle \operatorname{rot} F, \vec{n} \rangle \, dS$, przejdź od razu do pojedynczej całki krzywoliniowej po brzegu $\partial \Sigma$.

> [!tip]- Po ludzku (intuicja)
> Twierdzenie Stokesa to dokładnie **twierdzenie Greena wygięte w przestrzeni 3D**: wyobraź sobie siatkę na motyle $\Sigma$ rozpiętą na metalowej obręczy $\partial \Sigma$. Suma wszystkich drobnych zawirowań pola ($\operatorname{rot} F$) przechodzących przez materiał siatki jest zawsze równa cyrkulacji pola wzdłuż samej obręczy — i w ogóle nie zależy od tego, jak głęboka ani wygięta jest sama siatka!

> [!tip]- Unifikacja wszystkich trzech wielkich twierdzeń analizy wektorowej
> Wszystkie trzy twierdzenia są szczególnymi przypadkami jednego ogólnego wzoru Stokesa dla form różniczkowych $\int_{\partial M} \omega = \int_M d\omega$:
>
> | Twierdzenie | Obszar $M$ $\to$ Brzeg $\partial M$ | Operator różniczkowy |
> | :--- | :--- | :--- |
> | **Greena** (2D) | Obszar płaski $D$ $\to$ krzywa $\partial D$ | $\dfrac{\partial Q}{\partial x} - \dfrac{\partial P}{\partial y}$ |
> | **Stokesa** (3D) | Płat otwarty $\Sigma$ $\to$ krzywa $\partial \Sigma$ | $\operatorname{rot} F$ |
> | **Gaussa-Ostrogradskiego** (3D) | Bryła $V$ $\to$ powierzchnia zamknięta $\partial V$ | $\operatorname{div} F$ |

> [!example]- Obliczenie cyrkulacji $\oint_L y \, dx + z \, dy + x \, dz$ po przecięciu walca $x^2 + y^2 = 1$ i płaszczyzny $x + y + z = 1$
> Niech $L$ będzie zorientowana przeciwnie do wskazówek zegara patrząc z góry (z dodatniej półosi $OZ$).
> 1. Rozpinamy na $L$ płaski płat $\Sigma$: fragment płaszczyzny $z = 1 - x - y$ nad kołem $D = \{x^2 + y^2 \leqslant 1\}$.
> 2. Zgodny wektor normalny (w górę): $\vec{N} = (-g_x, -g_y, 1) = (1, 1, 1)$.
> 3. Rotacja pola $F = (y, z, x)$:
>    $$\operatorname{rot} F = \left( \frac{\partial x}{\partial y} - \frac{\partial z}{\partial z}, \; \frac{\partial y}{\partial z} - \frac{\partial x}{\partial x}, \; \frac{\partial z}{\partial x} - \frac{\partial y}{\partial y} \right) = (-1, -1, -1)$$
> 4. Z twierdzenia Stokesa:
>    $$\oint_L \langle F, d\gamma \rangle = \iint_D \langle (-1, -1, -1), (1, 1, 1) \rangle \, dx \, dy = \iint_D (-3) \, dx \, dy = -3 \cdot |D| = \mathbf{-3\pi}$$

---

← [[Twierdzenie - Gaussa-Ostrogradskiego|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Obliczanie całek krzywoliniowych pierwszego i drugiego rodzaju|Następna]] →
