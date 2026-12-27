---
typ: schemat
tags:
  - analiza3
  - schemat
  - dziedzina
  - funkcje_wielu_zmiennych
  - wykresy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Dziedzina funkcji wielu zmiennych]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
---
# Algorytm: Wyznaczanie i rysowanie dziedziny funkcji w układzie współrzędnych

```mermaid
flowchart TD
    A["Wypisz wszystkie założenia<br/>ze wzoru funkcji $$f(x, y)$$"] --> B["Rozwiąż układ nierówności<br/>i zapisz zbiór $$D_f \subseteq \mathbb{R}^2$$"]
    B --> C{"Jakiego typu jest<br/>nierówność na brzegu?"}
    C -->|"$$\leqslant,\, \geqslant$$"| D["Narysuj brzeg<br/>LINIĄ CIĄGŁĄ"]
    C -->|"$$\lt,\, \gt,\, \neq$$"| E["Narysuj brzeg<br/>LINIĄ PRZERYWANĄ"]
    D --> F["Wyklucz pojedyncze punkty<br/>pustym kółkiem i zakreskuj<br/>obszar (test punktu)"]
    E --> F
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,D,E,F start
    class C dec
```

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-dz" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="15" y1="90" x2="165" y2="90" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-dz)"/>
  <line x1="90" y1="162" x2="90" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-dz)"/>
  <circle cx="90" cy="90" r="48" fill="#4ea8de" fill-opacity="0.2" stroke="#ef4444" stroke-width="2" stroke-dasharray="5,4"/>
  <circle cx="90" cy="90" r="4" fill="var(--background-primary, #1e1e1e)" stroke="#ef4444" stroke-width="2"/>
  <text x="158" y="84" fill="currentColor" font-size="11">x</text>
  <text x="96" y="25" fill="currentColor" font-size="11">y</text>
  <text x="20" y="154" fill="#ef4444" font-size="11">0 &lt; x² + y² &lt; 1 (zad. 2b)</text>

  <line x1="200" y1="90" x2="345" y2="90" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-dz)"/>
  <line x1="272" y1="162" x2="272" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-dz)"/>
  <polygon points="272,90 328,90 328,34" fill="#4ea8de" fill-opacity="0.22"/>
  <polygon points="272,90 216,90 216,146" fill="#4ea8de" fill-opacity="0.22"/>
  <line x1="214" y1="90" x2="330" y2="90" stroke="#22c55e" stroke-width="2.2"/>
  <line x1="216" y1="146" x2="328" y2="34" stroke="#22c55e" stroke-width="2.2"/>
  <circle cx="272" cy="90" r="4" fill="var(--background-primary, #1e1e1e)" stroke="#ef4444" stroke-width="2"/>
  <text x="339" y="84" fill="currentColor" font-size="11">x</text>
  <text x="278" y="25" fill="currentColor" font-size="11">y</text>
  <text x="210" y="164" fill="#22c55e" font-size="11">kliny + (0,0) wykluczone (2c)</text>
</svg>

> [!abstract] Procedura 4 kroków na kolokwium
> 1. **Wypisz układ założeń** (mianownik $\neq 0$, wyrażenie pod pierwiastkiem parzystym $\geqslant 0$, liczba logarytmowana $> 0$, argument $\arcsin / \arccos \in [-1, 1]$).
> 2. **Przekształć nierówności** do prostych równań krzywych (prosta, okrąg, parabola) i zapisz formalnie zbiór $D_f = \{(x, y) \in \mathbb{R}^2 : \dots\}$.
> 3. **Dobierz styl linii brzegowych** według tabeli poniżej.
> 4. **Zaznacz puste kółka** w punktach wykluczonych leżących na ciągłym brzegu i zakreskuj właściwy obszar.

> [!info] Styl rysowania brzegów w układzie współrzędnych

| Znak w warunku | Przynależność brzegu | Sposób rysowania |
| :--- | :--- | :--- |
| $\leqslant, \; \geqslant$ | Należy do dziedziny | **Linia ciągła** |
| $<, \; >$ | Nie należy do dziedziny | **Linia przerywana** |
| $\neq$ *(pojedyncza krzywa lub punkt)* | Wykluczony z dziedziny | **Linia przerywana** / **puste kółko** |

> [!warning] Pułapki kolokwialne
> - **Mnożenie nierówności przez zmienną:** przy $\dfrac{y}{x} \leqslant 1$ (zad. 2c) nie mnożymy stronami przez $x$ bez rozbicia na dwa przypadki: $x > 0$ (bez zmiany znaku: $0 \leqslant y \leqslant x$) oraz $x < 0$ (odwrócenie znaków: $x \leqslant y \leqslant 0$).
> - **Logarytm w mianowniku:** przy $\dfrac{1}{\ln(1 - x^2 - y^2)}$ (zad. 2b) poza $1 - x^2 - y^2 > 0$ trzeba wykluczyć $\ln(\dots) = 0 \iff 1 - x^2 - y^2 = 1 \iff (x, y) \neq (0, 0)$.
> - **Puste kółko na ciągłej prostej:** w zad. 2c proste $y = 0$ oraz $y = x$ rysujesz **linią ciągłą**, ale punkt $(0, 0)$ musi mieć wyraźne **puste kółko** (bo $x \neq 0$).
> - **Pierwiastek parzystego stopnia w mianowniku:** dla $\dfrac{1}{\sqrt[4]{3 - x^2}}$ (zad. 2d) warunek od razu zaostrza się do $3 - x^2 > 0$.

> [!tip]- Szybki test punktu (jak wybrać właściwą stronę krzywej)
> Jeśli nie masz pewności, którą stronę krzywej zakreskować (np. wnętrze czy zewnętrze paraboli $y \geqslant x^2$), wybierz jeden prosty punkt leżący poza brzegiem — najlepiej $(0, 0)$ lub $(0, 1)$ — i podstaw do nierówności:
> - wychodzi **prawda** (np. $1 \geqslant 0^2$) $\implies$ zakreskuj stronę zawierającą ten punkt,
> - wychodzi **fałsz** $\implies$ zakreskuj stronę przeciwną.

> [!example]- Lista 1, zad. 2 – Pełne rozwiązania krok po kroku (2a–2d)
> - **2a) $f(x, y) = \sqrt{y - x^2}$:**
>   $$y - x^2 \geqslant 0 \iff y \geqslant x^2 \implies D_f = \{(x, y) \in \mathbb{R}^2 : y \geqslant x^2\}$$
>   *Rysunek:* parabola $y = x^2$ narysowana **linią ciągłą**, zakreskowany obszar **nad** parabolą.
> - **2b) $f(x, y) = \dfrac{x - y}{\ln(1 - x^2 - y^2)}$:**
>   $$\begin{cases} 1 - x^2 - y^2 > 0 \iff x^2 + y^2 < 1 \\ \ln(1 - x^2 - y^2) \neq 0 \iff 1 - x^2 - y^2 \neq 1 \iff (x, y) \neq (0, 0) \end{cases}$$
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : 0 < x^2 + y^2 < 1\}$$
>   *Rysunek:* okrąg $x^2 + y^2 = 1$ **linią przerywaną**, zakreskowane wnętrze koła z **pustym kółkiem w $(0, 0)$**.
> - **2c) $f(x, y) = \arcsin\sqrt[4]{\dfrac{y}{x}}$:**
>   Założenia: $x \neq 0$, $\dfrac{y}{x} \geqslant 0$ oraz $-1 \leqslant \sqrt[4]{\dfrac{y}{x}} \leqslant 1 \iff 0 \leqslant \dfrac{y}{x} \leqslant 1$.
>   - Dla $x > 0$: $0 \leqslant y \leqslant x$.
>   - Dla $x < 0$: $x \leqslant y \leqslant 0$.
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : (x > 0 \land 0 \leqslant y \leqslant x) \lor (x < 0 \land x \leqslant y \leqslant 0)\}$$
>   *Rysunek:* proste $y = 0$ oraz $y = x$ **linią ciągłą**, zakreskowane dwa kliny w I i III ćwiartce, **puste kółko w $(0, 0)$**.
> - **2d) $f(x, y) = 2 + \dfrac{1}{\sqrt[4]{3 - x^2}} + \dfrac{1}{\sqrt[4]{y^2 - 5}}$:**
>   $$\begin{cases} 3 - x^2 > 0 \iff -\sqrt{3} < x < \sqrt{3} \\ y^2 - 5 > 0 \iff y < -\sqrt{5} \;\lor\; y > \sqrt{5} \end{cases}$$
>   $$D_f = \{(x, y) \in \mathbb{R}^2 : -\sqrt{3} < x < \sqrt{3} \;\land\; (y < -\sqrt{5} \lor y > \sqrt{5})\}$$
>   *Rysunek:* cztery proste $x = \pm\sqrt{3}$ i $y = \pm\sqrt{5}$ **linią przerywaną**, zakreskowane dwa otwarte półpasy (górny i dolny) wewnątrz pasa $-\sqrt{3} < x < \sqrt{3}$.

---

← [[Definicja - Ciągłość funkcji w punkcie|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Szkicowanie wykresów na podstawie poziomic|Następna]] →
