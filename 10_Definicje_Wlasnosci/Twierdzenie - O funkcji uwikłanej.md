---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - funkcja_uwiklana
  - rachunek_rozniczkowy
aliases:
  - "Funkcja uwikłana"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Twierdzenie - Reguła łańcucha (pochodna złożenia)]]"
  - "[[Twierdzenie - O lokalnym odwracaniu odwzorowań]]"
---
# Twierdzenie - O funkcji uwikłanej

> [!abstract] Twierdzenie o funkcji uwikłanej (wersja 2D oraz ogólna)
> **1. Przypadek skalarny ($F: U \to \mathbb{R}$, $U \subseteq \mathbb{R}^2$ otwarty):**
> Załóżmy, że $F \in C^1(U)$, punkt $(a, b) \in U$ spełnia równanie $F(a, b) = 0$ oraz:
> $$\frac{\partial F}{\partial y}(a, b) \neq 0$$
> Wówczas istnieją otoczenia otwarte $I = (a - \delta, a + \delta)$ oraz $J = (b - \varepsilon, b + \varepsilon)$ ($I \times J \subseteq U$) i **jedyna** funkcja $g: I \to J$ klasy $C^1(I)$ taka, że:
> 1. $g(a) = b$,
> 2. $\forall x \in I : F\big(x, g(x)\big) = 0$,
> 3. dla każdego $x \in I$ zachodzi wzór na pochodną:
>    $$g'(x) = -\frac{\dfrac{\partial F}{\partial x}\big(x, g(x)\big)}{\dfrac{\partial F}{\partial y}\big(x, g(x)\big)}$$
>
> **2. Wersja ogólna ($F: U \to \mathbb{R}^M$, $U \subseteq \mathbb{R}^N \times \mathbb{R}^M$ otwarty):**
> Jeśli $F \in C^1(U)$, $F(a, b) = 0$ dla $(a, b) \in U$ oraz kwadratowa podmacierz pochodnych względem $y$ jest odwracalna ($\det D_y F(a, b) \neq 0$), to lokalnie w otoczeniu $a$ istnieje jedyna funkcja $y = g(x)$ klasy $C^1$ taka, że $g(a) = b$, $F(x, g(x)) = 0$ oraz:
> $$g'(x) = -\big[D_y F\big(x, g(x)\big)\big]^{-1} \cdot D_x F\big(x, g(x)\big)$$

<svg viewBox="0 0 340 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-uw" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="55" y1="90" x2="285" y2="90" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-uw)"/>
  <line x1="170" y1="162" x2="170" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-uw)"/>
  <circle cx="170" cy="90" r="54" fill="none" stroke="currentColor" stroke-width="1.5" opacity="0.55"/>
  <path d="M 136 48 A 54 54 0 0 1 204 48" fill="none" stroke="#22c55e" stroke-width="3.2"/>
  <rect x="136" y="26" width="68" height="32" fill="#22c55e" fill-opacity="0.14" stroke="#22c55e" stroke-width="1.2" stroke-dasharray="3,3"/>
  <circle cx="170" cy="36" r="4" fill="#22c55e"/>
  <circle cx="224" cy="90" r="4" fill="#ef4444"/>
  <circle cx="116" cy="90" r="4" fill="#ef4444"/>
  <line x1="224" y1="58" x2="224" y2="122" stroke="#ef4444" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="278" y="84" fill="currentColor" font-size="11">x</text>
  <text x="176" y="23" fill="currentColor" font-size="11">y</text>
  <text x="176" y="33" fill="#22c55e" font-size="11" font-weight="bold">(0, 1): F_y ≠ 0</text>
  <text x="230" y="76" fill="#ef4444" font-size="11">(1, 0): F_y = 0</text>
  <text x="26" y="76" fill="#ef4444" font-size="11">(−1, 0): F_y = 0</text>
  <text x="122" y="156" fill="#22c55e" font-size="11">lokalnie y = g(x)</text>
</svg>

> [!info] Co gwarantuje twierdzenie?
> - **Istnienie i jednoznaczność:** mimo że równanie $F(x, y) = 0$ nie da się rozwiązać algebraicznie (np. $y + \sin y - x = 0$), lokalnie wokół $(a, b)$ wyznacza ono jednoznaczną funkcję $y = g(x)$.
> - **Gładkość ($C^1$):** funkcja uwikłana $g$ dziedziczy klasę różniczkowalności $C^1$ po funkcji $F$.
> - **Pochodna bez wyznaczania wzoru jawnego:** wartości $g'(a)$ (a po kolejnym zróżniczkowaniu także $g''(a)$) obliczamy wprost z pochodnych cząstkowych $F$.

> [!warning] Pułapki kolokwialne
> - **Sprawdź wszystkie 3 warunki w punkcie $(a, b)$:** klasa $C^1$, równość **$F(a, b) = 0$** (częsty błąd: pominięcie sprawdzenia, że punkt w ogóle leży na krzywej!) oraz $\det D_y F(a, b) \neq 0$.
> - **Znak minus we wzorze na $g'(a)$:** zawsze $g'(a) = -\dfrac{F_x(a, b)}{F_y(a, b)}$ — zgubienie minusa odwraca znak pochodnej.
> - **Tylko lokalność:** na całym okręgu $x^2 + y^2 - 1 = 0$ nie istnieje jedna globalna funkcja $y = g(x)$ (dla jednego $x \in (-1, 1)$ są dwie wartości $y = \pm\sqrt{1 - x^2}$); twierdzenie działa wyłącznie w małym prostokącie $I \times J$.

> [!tip]- Po ludzku (intuicja)
> Często mamy równanie krzywej lub powierzchni $F(x, y) = 0$ (np. okrąg $x^2 + y^2 - 1 = 0$), z którego globalnie nie da się wyliczyć jednego wzoru $y = g(x)$, ale w małym otoczeniu niemal każdego punktu kawałek tej krzywej zachowuje się jak zwykły wykres funkcji. Warunek $\frac{\partial F}{\partial y} \neq 0$ (ogólniej $\det D_y F \neq 0$) pilnuje po prostu, żeby styczna w tym punkcie nie była pionowa — wtedy da się jednoznacznie rozwikłać $y$ względem $x$.

> [!tip]- Skąd bierze się wzór na $g'(x)$? (Szybkie wyprowadzenie zamiast wkuwania)
> Skoro $F\big(x, g(x)\big) \equiv 0$ na przedziale $I$, różniczkujemy tożsamość stronami względem $x$ z [[Twierdzenie - Reguła łańcucha (pochodna złożenia)|reguły łańcucha]]:
> $$\frac{\partial F}{\partial x}\big(x, g(x)\big) \cdot 1 + \frac{\partial F}{\partial y}\big(x, g(x)\big) \cdot g'(x) = 0$$
> Ponieważ $\frac{\partial F}{\partial y} \neq 0$, dzielimy i otrzymujemy $g'(x) = -\dfrac{F_x}{F_y}$.

> [!example]- Przykład – Okrąg $x^2 + y^2 - 1 = 0$ w punktach $(0, 1)$, $\left(\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2}\right)$ oraz $(1, 0)$
> Niech $F(x, y) = x^2 + y^2 - 1$. Funkcja $F \in C^1(\mathbb{R}^2)$, a jej pochodne wynoszą $F_x = 2x$, $F_y = 2y$.
> 1. **W punkcie $(0, 1)$:** $F(0, 1) = 0$ oraz $F_y(0, 1) = 2 \neq 0 \implies$ lokalnie istnieje jedyna funkcja $y = g(x) = \sqrt{1 - x^2}$ klasy $C^1$ i zachodzi $g'(0) = -\dfrac{0}{2} = 0$.
> 2. **W punkcie $\left(\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2}\right)$:** $F = 0$ oraz $F_y = \sqrt{2} \neq 0 \implies g'\!\left(\frac{\sqrt{2}}{2}\right) = -\dfrac{\sqrt{2}}{\sqrt{2}} = -1$.
> 3. **W punkcie $(1, 0)$ (oraz $(-1, 0)$):** $F_y(1, 0) = 0$ — założenie twierdzenia **nie jest spełnione** (styczna jest pionowa, a w dowolnie małym otoczeniu $(1, 0)$ dla $x < 1$ istnieją dwa punkty okręgu $(x, \pm\sqrt{1 - x^2})$, więc nie istnieje jednoznaczna funkcja $y = g(x)$).

---

← [[Twierdzenie - Reguła łańcucha (pochodna złożenia)|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - O lokalnym odwracaniu odwzorowań|Następna]] →
