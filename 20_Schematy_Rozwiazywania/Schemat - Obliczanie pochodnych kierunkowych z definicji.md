---
typ: schemat
tags:
  - analiza3
  - schemat
  - pochodna_kierunkowa
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna kierunkowa]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
---
# Algorytm: Obliczanie pochodnych kierunkowych

```mermaid
flowchart TD
    A["Polecenie: policz $$\frac{\partial f}{\partial h}(P_0)$$"] --> B{"Czy treść wymaga definicji<br/>lub $$P_0$$ jest podejrzany?"}
    B -->|"Tak (np. zad. 1)"| C["Użyj DEFINICJI:<br/>$$\lim_{t \to 0} \frac{f(P_0 + th) - f(P_0)}{t}$$"]
    B -->|"Nie, w otoczeniu $$P_0$$<br/>zachodzi $$f \in C^1$$ (np. zad. 6)"| D["Użyj POCHODNEJ W PUNKCIE:<br/>Krok 1: Uzasadnij $$f \in C^1$$<br/>Krok 2: Policz $$\nabla f(P_0)$$<br/>Krok 3: Policz $$\langle \nabla f(P_0), h \rangle$$"]
    C --> E{"Czy granice dla $$t \to 0^+$$<br/>i $$t \to 0^-$$ są równe i skończone?"}
    E -->|"Tak"| F["Pochodna istnieje<br/>i wynosi $$L \in \mathbb{R}$$"]
    E -->|"Nie"| G["Pochodna kierunkowa<br/>NIE ISTNIEJE"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D start
    class B,E dec
    class F ok
    class G warn
```

> [!abstract] Porównanie dwóch metod (Lista 2, zad. 1 vs zad. 6)

| Metoda | Wzór roboczy | Kiedy stosować |
| :--- | :--- | :--- |
| **Z definicji** | $\dfrac{\partial f}{\partial h}(P_0) = \lim_{t \to 0} \dfrac{f(P_0 + th) - f(P_0)}{t}$ | Gdy polecenie mówi *„zbadać istnienie”*<br/>lub w punktach „ostrych”/klamrowych |
| **Przez gradient**<br/>*(pochodną w punkcie)* | $\dfrac{\partial f}{\partial h}(P_0) = f'(P_0)(h) = \langle \nabla f(P_0), \, h \rangle$ | Gdy polecenie mówi *„wykorzystując pochodną<br/>w punkcie”* i funkcja jest klasy $C^1$ |

> [!warning] Pułapki kolokwialne
> - **Uzasadnienie różniczkowalności w metodzie przez gradient:** przed użyciem wzoru $\langle \nabla f(P_0), h \rangle$ napisz jedno zdanie, że pochodne cząstkowe są ciągłe w otoczeniu $P_0$ ($f \in C^1$), więc $f$ jest różniczkowalna w $P_0$.
> - **Wyrażenie $\sqrt{t^2} = \lvert t \rvert$:** w definicji przy pierwiastkach (jak w zad. 1b) nigdy nie upraszczaj $\sqrt{t^2}$ do $t$ — rozbij granicę na $t \to 0^+$ i $t \to 0^-$.
> - **Długość wektora $h$:** na Listach 2 (zad. 1a) liczymy bezpośrednio dla podanego wektora $h = (3, 2)$ bez dzielenia przez $\lVert h \rVert$ (w zad. 6a i 6b wektory $h$ mają już długość $1$).

> [!example]- Lista 2, zad. 1 – Z definicji (1a i 1b)
> - **1a) $f(x, y) = x^2 + xy + y^2$, $(x_0, y_0) = (1, 1)$, $h = (3, 2)$:**
>   1. $f(1, 1) = 3$.
>   2. $f(1 + 3t, 1 + 2t) = (1 + 3t)^2 + (1 + 3t)(1 + 2t) + (1 + 2t)^2 = 3 + 15t + 19t^2$.
>   3. $\dfrac{\partial f}{\partial h}(1, 1) = \lim_{t \to 0} \dfrac{(3 + 15t + 19t^2) - 3}{t} = \lim_{t \to 0} (15 + 19t) = \mathbf{15}$.
> - **1b) $f(x, y) = \sqrt{x^2 + y^2}$, $(x_0, y_0) = (0, 0)$, $h = \left(\dfrac{\sqrt{2}}{2}, \dfrac{\sqrt{2}}{2}\right)$:**
>   1. $f(0, 0) = 0$ oraz $f\!\left(\frac{\sqrt{2}}{2}t, \frac{\sqrt{2}}{2}t\right) = \sqrt{\frac{1}{2}t^2 + \frac{1}{2}t^2} = \sqrt{t^2} = \lvert t \rvert$.
>   2. Granice jednostronne:
>      $$\lim_{t \to 0^+} \frac{\lvert t \rvert}{t} = \lim_{t \to 0^+} \frac{t}{t} = 1, \qquad \lim_{t \to 0^-} \frac{\lvert t \rvert}{t} = \lim_{t \to 0^-} \frac{-t}{t} = -1$$
>   3. Ponieważ $1 \neq -1$, pochodna kierunkowa **nie istnieje**.

> [!example]- Lista 2, zad. 6 – Wykorzystując pochodną w punkcie (6a i 6b)
> - **6a) $f(x, y) = \sin x \cos y$, $p_0 = (0, \pi)$, $h = \left(-\dfrac{1}{2}, \dfrac{\sqrt{3}}{2}\right)$:**
>   1. $f \in C^1(\mathbb{R}^2) \implies$ różniczkowalna w $(0, \pi)$.
>   2. $\nabla f(x, y) = (\cos x \cos y, \; -\sin x \sin y) \implies \nabla f(0, \pi) = (-1, 0)$.
>   3. $\dfrac{\partial f}{\partial h}(0, \pi) = \langle (-1, 0), (-\frac{1}{2}, \frac{\sqrt{3}}{2}) \rangle = (-1)\!\left(-\dfrac{1}{2}\right) + 0 = \mathbf{\dfrac{1}{2}}$.
> - **6b) $f(x, y, z) = \dfrac{z - x}{z + y}$, $p_0 = (1, 0, -3)$, $h = \left(-\dfrac{6}{7}, \dfrac{3}{7}, -\dfrac{2}{7}\right)$:**
>   1. W $(1, 0, -3)$ mamy $z + y = -3 \neq 0$, więc $f \in C^1$ w otoczeniu $p_0$.
>   2. Pochodne cząstkowe:
>      $$\frac{\partial f}{\partial x} = \frac{-1}{z + y}, \qquad \frac{\partial f}{\partial y} = \frac{x - z}{(z + y)^2}, \qquad \frac{\partial f}{\partial z} = \frac{x + y}{(z + y)^2}$$
>   3. $\nabla f(1, 0, -3) = \left(\dfrac{1}{3}, \dfrac{4}{9}, \dfrac{1}{9}\right) = \left(\dfrac{3}{9}, \dfrac{4}{9}, \dfrac{1}{9}\right)$.
>   4. $\dfrac{\partial f}{\partial h}(1, 0, -3) = \dfrac{3}{9}\!\left(-\dfrac{6}{7}\right) + \dfrac{4}{9}\cdot\dfrac{3}{7} + \dfrac{1}{9}\!\left(-\dfrac{2}{7}\right) = \dfrac{-18 + 12 - 2}{63} = \mathbf{-\dfrac{8}{63}}$.

---

← [[Twierdzenie - O lokalnym odwracaniu odwzorowań|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie pochodnych cząstkowych pierwszego i drugiego rzędu|Następna]] →
