---
typ: definicja
tags:
  - analiza3
  - definicja
  - funkcje_wielu_zmiennych
  - dziedzina
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Schemat - Wyznaczanie i rysowanie dziedziny funkcji w układzie współrzędnych]]"
---
# Definicja - Dziedzina funkcji wielu zmiennych

> [!abstract] Dziedzina naturalna funkcji $f: D \to \mathbb{R}$
> **Dziedziną naturalną** funkcji $N$ zmiennych $f(x_1, \dots, x_N)$ nazywamy największy podzbiór $D_f \subseteq \mathbb{R}^N$, dla którego wszystkie działania we wzorze funkcji są wykonalne w zbiorze liczb rzeczywistych $\mathbb{R}$.

> [!info] Tabela warunków dziedzinowych

| Wyrażenie we wzorze | Warunek na dziedzinę | Brzeg na rysunku (2D) |
| :--- | :--- | :--- |
| $\dfrac{A}{B}$ | $B \neq 0$ | Linia przerywana / puste kółko |
| $\sqrt[2k]{A}$ ($k \in \mathbb{N}_+$) | $A \geqslant 0$<br/>*(w mianowniku: $A > 0$)* | Linia ciągła<br/>*(w mianowniku: przerywana)* |
| $\log_a A$ ($a > 0, a \neq 1$) | $A > 0$ | Linia przerywana |
| $\arcsin A, \; \arccos A$ | $-1 \leqslant A \leqslant 1$ | Linie ciągłe |

> [!warning] Pułapki kolokwialne
> - **Logarytm w mianowniku** $\dfrac{1}{\ln A}$: poza $A > 0$ musisz wykluczyć $\ln A = 0 \iff A = 1$ (np. wykluczenie punktu $(0, 0)$ przy $\ln(1 - x^2 - y^2)$).
> - **Nierówność wymierna** $\dfrac{y}{x} \leqslant 1$: nie mnóż przez $x$ bez rozbicia na dwa przypadki: $x > 0$ (bez zmiany znaku) oraz $x < 0$ (odwrócenie znaku nierówności).
> - **Punkty wykluczone na brzegu ciągłym:** jeśli prosta należy do dziedziny (linia ciągła), ale pojedynczy punkt z niej odpada (np. $(0, 0)$ z warunku $x \neq 0$), zaznacz go wyraźnym **pustym kółkiem**.

> [!tip]- Intuicja
> Dziedzina $D_f \subseteq \mathbb{R}^2$ to „cień” (rzut) całego wykresu powierzchni $z = f(x, y)$ na płaszczyznę $OXY$ — zbiór tych punktów podłogi, nad lub pod którymi w ogóle istnieje wykres.

> [!example]- Lista 1, zad. 2 – Wyznaczanie dziedziny krok po kroku (2a–2d)
> - **2a) $f(x, y) = \sqrt{y - x^2}$:**
>   $$y - x^2 \geqslant 0 \iff y \geqslant x^2 \implies D_f = \{(x, y) \in \mathbb{R}^2 : y \geqslant x^2\}$$
>   *(Obszar nad parabolą $y = x^2$ wraz z parabolą narysowaną linią ciągłą).*
> - **2b) $f(x, y) = \dfrac{x - y}{\ln(1 - x^2 - y^2)}$:**
>   $$\begin{cases} 1 - x^2 - y^2 > 0 \iff x^2 + y^2 < 1 \\ \ln(1 - x^2 - y^2) \neq 0 \iff 1 - x^2 - y^2 \neq 1 \iff (x, y) \neq (0, 0) \end{cases}$$
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : 0 < x^2 + y^2 < 1\}$$
>   *(Wnętrze koła bez okręgu brzegowego i bez środka $(0, 0)$).*
> - **2c) $f(x, y) = \arcsin\sqrt[4]{\dfrac{y}{x}}$:**
>   Warunki: $x \neq 0$, $\dfrac{y}{x} \geqslant 0$ oraz $-1 \leqslant \sqrt[4]{\dfrac{y}{x}} \leqslant 1 \iff 0 \leqslant \dfrac{y}{x} \leqslant 1$.
>   - Dla $x > 0$: $0 \leqslant y \leqslant x$; dla $x < 0$: $x \leqslant y \leqslant 0$.
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : (x > 0 \land 0 \leqslant y \leqslant x) \lor (x < 0 \land x \leqslant y \leqslant 0)\}$$
> - **2d) $f(x, y) = 2 + \dfrac{1}{\sqrt[4]{3 - x^2}} + \dfrac{1}{\sqrt[4]{y^2 - 5}}$:**
>   Pierwiastki 4. stopnia stoją w mianownikach, więc wyrażenia muszą być ostro dodatnie:
>   $$\begin{cases} 3 - x^2 > 0 \iff -\sqrt{3} < x < \sqrt{3} \\ y^2 - 5 > 0 \iff y < -\sqrt{5} \;\lor\; y > \sqrt{5} \end{cases}$$
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : -\sqrt{3} < x < \sqrt{3} \;\land\; (y < -\sqrt{5} \lor y > \sqrt{5})\}$$

---

← [[Zadanie - Określanie czy zbiór jest otwarty, domknięty czy zwarty|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Poziomica wykresu|Następna]] →
