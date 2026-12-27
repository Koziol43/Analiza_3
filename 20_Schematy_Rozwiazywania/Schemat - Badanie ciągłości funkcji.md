---
typ: schemat
tags:
  - analiza3
  - schemat
  - ciaglosc
  - funkcje_wielu_zmiennych
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Ciągłość funkcji w punkcie]]"
  - "[[Schemat - Badanie istnienia granicy funkcji wielu zmiennych]]"
---
# Algorytm: Badanie ciągłości funkcji

```mermaid
flowchart TD
    A["Podziel dziedzinę na obszar<br/>gładki oraz zbiór sklejenia $$S$$"] --> B["W obszarze gładkim: powołaj się<br/>na ciągłość funkcji elementarnych"]
    B --> C["Na zbiorze sklejenia $$P_0 \in S$$:<br/>oblicz $$\lim_{P \to P_0} f(P)$$"]
    C --> D{"Czy $$\lim_{P \to P_0} f(P)$$<br/>istnieje i jest równa $$f(P_0)$$?"}
    D -->|Tak| E["Funkcja CIĄGŁA w $$P_0$$<br/>(lub wyznacz parametr $$a = L$$)"]
    D -->|Nie| F["Funkcja NIECIĄGŁA w $$P_0$$<br/>(wypisz dokładny zbiór ciągłości)"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,C start
    class D dec
    class E ok
    class F warn
```

> [!abstract] Trzy typy zadań z ciągłości na kolokwium

| Typ zadania | Zbiór podejrzany $S$ | Warunek do sprawdzenia |
| :--- | :--- | :--- |
| **Funkcja klamrowa<br/>z jednym punktem** | Pojedynczy punkt<br/>(zwykle $P_0 = (0, 0)$) | Policz $\lim_{(x,y) \to (0,0)} f(x, y)$<br/>i porównaj z $f(0, 0)$ |
| **Sklejenie wzdłuż<br/>prostej lub krzywej** | Dowolny punkt na krzywej<br/>(np. $(x_0, x_0)$ lub $(0, y_0)$) | Zbadaj granicę przy $(x, y) \to P_0$<br/>z obu stron krzywej i porównaj z $f(P_0)$ |
| **Wyznaczenie parametru $a$** | Punkt klamrowy $P_0$ | Wyznacz $L = \lim_{P \to P_0} f(P)$<br/>i przyjmij $a = L$ *(jeśli $L$ istnieje)* |

> [!info] Wzorcowy zapis egzaminacyjny (w 3 krokach)
> 1. **Krok 1 (wnętrze / poza sklejeniem):** *„Dla $(x, y) \notin S$ funkcja $f$ jest ciągła jako iloraz/złożenie funkcji elementarnych o niezerowym mianowniku.”*
> 2. **Krok 2 (badanie w punkcie sklejenia $P_0 \in S$):** oblicz granicę $\lim_{(x, y) \to P_0} f(x, y)$ (metodami ze schematu granic) i zestaw ją z wartością $f(P_0)$.
> 3. **Krok 3 (pełny wniosek końcowy):** zawsze podaj jednoznacznie **cały zbiór**, w którym funkcja jest ciągła (np. $\mathbb{R}^2$ albo $\mathbb{R}^2 \setminus \{(0, 0)\}$).

> [!warning] Pułapki kolokwialne
> - **Nie pomijaj obszaru poza $(0, 0)$:** samo policzenie granicy w $(0, 0)$ daje tylko połowę rozwiązania — zawsze w jednym zdaniu uzasadnij ciągłość w pozostałej części dziedziny.
> - **Sklejenie na całej prostej (np. $x = 0$, zad. 10d):** funkcja nie musi być nieciągła na całej prostej! Sprawdź, dla jakich punktów $(0, y_0)$ granice z obu stron są równe wartości funkcji (w zad. 10d równanie $\lvert y_0 \rvert = 2$ daje ciągłość w dwóch punktach: $(0, 2)$ i $(0, -2)$).

> [!tip]- Jak nie pomylić się przy granicy na prostej $y = x$
> Gdy wzór zawiera różnicę $x - y$ (jak w zad. 10b), wprowadź nową zmienną $t = x - y$. Gdy $(x, y) \to (x_0, x_0)$ przy $x \neq y$, wtedy $t \to 0$ ($t \neq 0$) i wielowymiarowa granica sprowadza się do zwykłej granicy jednej zmiennej $\lim_{t \to 0}$.

> [!example]- Lista 1, zad. 10 i 11 – Pełne rozwiązania krok po kroku
> - **Zad. 10a)** $f(x, y) = \begin{cases} \dfrac{x^2 y^2}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$
>   - Dla $(x, y) \neq (0, 0)$: ciągła (iloraz wielomianów o dodatnim mianowniku).
>   - W $(0, 0)$: $0 \leqslant \dfrac{x^2 y^2}{x^2 + y^2} = x^2 \cdot \dfrac{y^2}{x^2 + y^2} \leqslant x^2 \xrightarrow{(x,y) \to (0,0)} 0 = f(0, 0)$.
>   - **Wniosek:** funkcja jest **ciągła w całym $\mathbb{R}^2$**.
> - **Zad. 10b)** $f(x, y) = \begin{cases} \dfrac{\sin(x - y)^2}{x - y} & \text{dla } x \neq y \\ 0 & \text{dla } x = y \end{cases}$
>   - Dla $x \neq y$: ciągła jako iloraz funkcji elementarnych.
>   - Na prostej $x = y$: dla dowolnego $P_0 = (x_0, x_0)$ podstawiamy $t = x - y \to 0$:
>     $$\lim_{(x,y) \to (x_0,x_0)} \frac{\sin(x - y)^2}{x - y} = \lim_{t \to 0} \left(\frac{\sin(t^2)}{t^2} \cdot t\right) = 1 \cdot 0 = 0 = f(x_0, x_0)$$
>   - **Wniosek:** funkcja jest **ciągła w całym $\mathbb{R}^2$**.
> - **Zad. 10c)** $f(x, y) = \begin{cases} \dfrac{\sqrt{1 + x^2} - \sqrt{1 + y^2}}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ \dfrac{1}{2} & \text{dla } (x, y) = (0, 0) \end{cases}$
>   - Dla $(x, y) \neq (0, 0)$: ciągła.
>   - W $(0, 0)$: po pomnożeniu przez sprzężenie $\dfrac{\sqrt{1+x^2} + \sqrt{1+y^2}}{\sqrt{1+x^2} + \sqrt{1+y^2}}$ otrzymujemy $\dfrac{x^2 - y^2}{(x^2 + y^2)(\sqrt{1+x^2} + \sqrt{1+y^2})}$.
>     - Dla $P_n = \left(\frac{1}{n}, 0\right) \to (0, 0)$: $f(P_n) = \dfrac{1}{\sqrt{1 + 1/n^2} + 1} \to \dfrac{1}{2}$.
>     - Dla $Q_n = \left(0, \frac{1}{n}\right) \to (0, 0)$: $f(Q_n) = \dfrac{-1}{1 + \sqrt{1 + 1/n^2}} \to -\dfrac{1}{2}$.
>   - Brak granicy w $(0, 0)$ $\implies$ funkcja **ciągła w $\mathbb{R}^2 \setminus \{(0, 0)\}$**, **nieciągła w $(0, 0)$**.
> - **Zad. 10d)** $f(x, y) = \begin{cases} \sqrt{x^2 + y^2} & \text{dla } x \geqslant 0 \\ 2 & \text{dla } x < 0 \end{cases}$
>   - Dla $x > 0$ oraz $x < 0$: ciągła.
>   - Na osi $OY$ ($P_0 = (0, y_0)$): $f(0, y_0) = \sqrt{y_0^2} = \lvert y_0 \rvert$. Granica z prawej ($x \geqslant 0$) wynosi $\lvert y_0 \rvert$, a z lewej ($x < 0$) wynosi $2$. Równość zachodzi $\iff \lvert y_0 \rvert = 2 \iff y_0 = \pm 2$.
>   - **Wniosek:** funkcja jest **ciągła w $\mathbb{R}^2 \setminus \{(0, y) : y \in \mathbb{R} \setminus \{-2, 2\}\}$** (wszędzie poza osią $OY$, z wyjątkiem punktów $(0, 2)$ i $(0, -2)$).
> - **Zad. 11)** Wyznaczyć $a$, aby $f(x, y) = \begin{cases} \dfrac{x^2 y^4}{x^2 + y^8} & \text{dla } (x, y) \neq (0, 0) \\ a & \text{dla } (x, y) = (0, 0) \end{cases}$ była ciągła:
>   - Dla $(x, y) \neq (0, 0)$ funkcja jest ciągła. W $(0, 0)$ z twierdzenia o trzech funkcjach:
>     $$0 \leqslant \frac{x^2 y^4}{x^2 + y^8} = \frac{x^2}{x^2 + y^8} \cdot y^4 \leqslant 1 \cdot y^4 \xrightarrow{(x,y) \to (0,0)} 0$$
>   - **Odpowiedź:** funkcja jest ciągła w całym $\mathbb{R}^2$ dla **$a = 0$**.

---

← [[Schemat - Badanie istnienia granicy funkcji wielu zmiennych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Pochodna kierunkowa|Następna]] →
