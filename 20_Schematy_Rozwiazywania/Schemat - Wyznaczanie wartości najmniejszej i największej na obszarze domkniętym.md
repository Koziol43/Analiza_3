---
typ: schemat
tags:
  - analiza3
  - schemat
  - ekstrema_globalne
  - twierdzenie_weierstrassa
  - optymalizacja
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Wartość najmniejsza i największa funkcji na zbiorze]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
---
# Algorytm: Wyznaczanie wartości najmniejszej i największej na obszarze domkniętym

```mermaid
flowchart TD
    A["Naszkicuj obszar $$D$$ i sprawdź<br/>założenia Tw. Weierstrassa<br/>($$D$$ zwarty, $$f$$ ciągła)"] --> B["Krok 1: WNĘTRZE $$\operatorname{int} D$$<br/>rozwiąż $$\nabla f(x,y) = \vec{0}$$<br/>i odrzuć punkty spoza $$\operatorname{int} D$$"]
    B --> C["Krok 2: GŁADKIE KRAWĘDZIE BRZEGU<br/>sparametryzuj każdy odcinek/łuk<br/>do funkcji 1 zmiennej $$g_k(t)$$"]
    C --> D["Krok 3: WIERZCHOŁKI BRZEGU<br/>wypisz wszystkie punkty<br/>załamania brzegu"]
    D --> E["Oblicz wartości $$f$$ we WSZYSTKICH<br/>zebranych kandydatach<br/>i wybierz $$\min$$ oraz $$\max$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,C,D,E start
```

<svg viewBox="0 0 340 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-wg" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="35" y1="145" x2="295" y2="145" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-wg)"/>
  <line x1="65" y1="162" x2="65" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-wg)"/>
  <polygon points="65,145 245,145 65,32" fill="#4ea8de" fill-opacity="0.18" stroke="#4ea8de" stroke-width="2.4"/>
  <circle cx="105" cy="112" r="4.5" fill="#22c55e"/>
  <circle cx="65" cy="112" r="4" fill="#f97316"/>
  <circle cx="105" cy="145" r="4" fill="#f97316"/>
  <circle cx="145" cy="82" r="4" fill="#f97316"/>
  <circle cx="65" cy="145" r="4.5" fill="#ef4444"/>
  <circle cx="245" cy="145" r="4.5" fill="#ef4444"/>
  <circle cx="65" cy="32" r="4.5" fill="#ef4444"/>
  <text x="288" y="139" fill="currentColor" font-size="11">x</text>
  <text x="71" y="23" fill="currentColor" font-size="11">y</text>
  <text x="112" y="110" fill="#22c55e" font-size="11" font-weight="bold">int D (∇f=0)</text>
  <text x="152" y="79" fill="#f97316" font-size="11">krawędzie g'(t)=0</text>
  <text x="234" y="160" fill="#ef4444" font-size="11">wierzchołki</text>
</svg>

> [!abstract] Procedura 4 kroków na kolokwium
> 1. **Rysunek i powołanie się na Twierdzenie Weierstrassa:** narysuj zbiór $D$ w układzie $OXY$ i napisz jedno zdanie, że $D$ jest **zwarty** (domknięty i ograniczony), a $f$ jest na nim **ciągła**, więc osiąga wartość najmniejszą i największą.
> 2. **Wnętrze $\operatorname{int} D$:** rozwiąż $\nabla f(x, y) = \vec{0}$. Zostaw wyłącznie punkty spełniające **ostre** nierówności wnętrza (bez liczenia macierzy Hessa!).
> 3. **Krawędzie brzegu $\partial D$:** każdy gładki bok (np. odcinek $y = 9 - x$ dla $x \in (0, 9)$) podstaw do $f(x, y)$, sprowadzając zadanie do funkcji jednej zmiennej $g_k(t)$, i znajdź miejsca zerowe $g'_k(t) = 0$ wewnątrz przedziału.
> 4. **Wierzchołki i tabela porównawcza:** dopisz wszystkie wierzchołki obszaru $D$, oblicz wartości $f$ dla wszystkich kandydatów z kroków 2–4 i wskaż maksimum oraz minimum globalne.

> [!warning] Pułapki kolokwialne
> - **Romb $\lvert x \rvert + \lvert y \rvert \leqslant 4$ (zad. 9c):** brzeg ma **cztery** osobne odcinki ($y = 4 - x$ w I ćw., $y = 4 + x$ w II ćw., $y = -4 - x$ w III ćw., $y = x - 4$ w IV ćw.) oraz **cztery** wierzchołki: $(4, 0), (-4, 0), (0, 4), (0, -4)$ — nie wolno rozpatrzyć tylko jednej ćwiartki!
> - **Odrzucanie punktów z krawędzi:** jeśli z równania $g'_k(t) = 0$ wyjdzie wartość $t$ leżąca poza przedziałem danej krawędzi (np. $x = 12$ dla krawędzi $x \in [0, 9]$), odrzuć ten punkt.
> - **Wartość funkcji w odpowiedzi:** zawsze podaj nie tylko punkty $(x, y)$, ale także same wartości $f_{\min}$ i $f_{\max}$.

> [!example]- Lista 2, zad. 9a – Pełne rozwiązanie krok po kroku
> **Polecenie:** Wyznaczyć wartość najmniejszą i największą funkcji $f(x, y) = 2 + 2x + 4y - x^2 - y^2$ na trójkącie $D$ ograniczonym prostymi $x = 0$, $y = 0$, $y = 9 - x$.
>
> 1. **Twierdzenie Weierstrassa:** Zbiór $D = \{(x, y) \in \mathbb{R}^2 : x \geqslant 0, \; y \geqslant 0, \; x + y \leqslant 9\}$ jest trójkątem domkniętym (zwartym), a wielomian $f$ jest ciągły $\implies$ $f$ osiąga na $D$ wartość najmniejszą i największą.
> 2. **Wnętrze $\operatorname{int} D$ ($x > 0, \; y > 0, \; x + y < 9$):**
>    $$\begin{cases} f_x = 2 - 2x = 0 \implies x = 1 \\ f_y = 4 - 2y = 0 \implies y = 2 \end{cases}$$
>    Punkt $P_1 = (1, 2)$ leży we wnętrzu ($1 > 0, 2 > 0, 1 + 2 = 3 < 9$). Wartość: $f(1, 2) = 2 + 2 + 8 - 1 - 4 = \mathbf{7}$.
> 3. **Krawędzie brzegu $\partial D$:**
>    - *Bok 1:* $x = 0$, $y \in (0, 9)$: $g_1(y) = f(0, y) = 2 + 4y - y^2 \implies g'_1(y) = 4 - 2y = 0 \implies y = 2 \in (0, 9)$.
>      Kandydat $P_2 = (0, 2)$, wartość: $f(0, 2) = 2 + 8 - 4 = \mathbf{6}$.
>    - *Bok 2:* $y = 0$, $x \in (0, 9)$: $g_2(x) = f(x, 0) = 2 + 2x - x^2 \implies g'_2(x) = 2 - 2x = 0 \implies x = 1 \in (0, 9)$.
>      Kandydat $P_3 = (1, 0)$, wartość: $f(1, 0) = 2 + 2 - 1 = \mathbf{3}$.
>    - *Bok 3:* $y = 9 - x$, $x \in (0, 9)$:
>      $$g_3(x) = f(x, 9 - x) = 2 + 2x + 4(9 - x) - x^2 - (9 - x)^2 = -2x^2 + 16x - 43$$
>      $$g'_3(x) = -4x + 16 = 0 \implies x = 4 \in (0, 9) \implies y = 5$$
>      Kandydat $P_4 = (4, 5)$, wartość: $f(4, 5) = -2(16) + 64 - 43 = \mathbf{-11}$.
> 4. **Wierzchołki trójkąta:**
>    - $W_1 = (0, 0) \implies f(0, 0) = \mathbf{2}$,
>    - $W_2 = (9, 0) \implies f(9, 0) = 2 + 18 - 81 = \mathbf{-61}$,
>    - $W_3 = (0, 9) \implies f(0, 9) = 2 + 36 - 81 = \mathbf{-43}$.
> 5. **Porównanie i odpowiedź:**
>    - **Wartość największa:** $f_{\max} = \mathbf{7}$ w punkcie $(1, 2)$.
>    - **Wartość najmniejsza:** $f_{\min} = \mathbf{-61}$ w punkcie $(9, 0)$.

---

← [[Schemat - Znajdowanie ekstremów lokalnych funkcji|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie ekstremów warunkowych|Następna]] →
