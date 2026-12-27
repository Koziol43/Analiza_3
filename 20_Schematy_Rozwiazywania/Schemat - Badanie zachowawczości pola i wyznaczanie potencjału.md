---
typ: schemat
tags:
  - analiza3
  - schemat
  - pole_zachowawcze
  - potencjal
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
---
# Algorytm: Badanie zachowawczości pola i wyznaczanie potencjału

```mermaid
flowchart TD
    A["Wyznacz dziedzinę $$U$$ pola $$F \in C^1(U)$$"] --> B["Policz warunek konieczny:<br/>2D: $$P_y = Q_x$$<br/>3D: $$\operatorname{rot} F = \vec{0}$$"]
    B --> C{"Czy warunek jest spełniony<br/>tożsamościowo na $$U$$?"}
    C -->|Nie| D["Pole NIE JEST zachowawcze<br/>(całka zależy od drogi)"]
    C -->|Tak| E{"Czy dziedzina $$U$$ jest<br/>obszarem JEDNOSPÓJNYM?"}
    E -->|Tak| F["Pole JEST zachowawcze!<br/>Wyznacz potencjał $$\varphi$$<br/>przez kolejne całkowanie"]
    E -->|Nie| G["Sprawdź całkę po pętli<br/>wokół dziury lub próbuj<br/>jawnie zbudować $$\varphi$$ na $$U$$"]
    F --> H["Oblicz całkę wzorem:<br/>$$\int_L \langle F, d\gamma \rangle = \varphi(B) - \varphi(A)$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B,G,H start
    class C,E dec
    class F ok
    class D warn
```

> [!abstract] Algorytm wyznaczania potencjału $\varphi(x, y, z)$ w 4 krokach (dla $F = (P, Q, R)$)
> 1. **Scałkuj pierwszą współrzędną po $x$:**
>    $$\varphi(x, y, z) = \int P(x, y, z) \, dx + C_1(y, z)$$
> 2. **Zróżniczkuj po $y$ i porównaj z $Q$:**
>    $$\frac{\partial \varphi}{\partial y} = Q(x, y, z) \implies \text{wyznacz } \frac{\partial C_1}{\partial y} \implies C_1(y, z) = \int \frac{\partial C_1}{\partial y} \, dy + C_2(z)$$
> 3. **Zróżniczkuj po $z$ i porównaj z $R$:**
>    $$\frac{\partial \varphi}{\partial z} = R(x, y, z) \implies \text{wyznacz } C_2'(z) \implies C_2(z) = \int C_2'(z) \, dz + C$$
> 4. **Kontrola:** sprawdź jawnie, czy $\nabla \varphi = (P, Q, R)$ (stałą $C \in \mathbb{R}$ można przyjąć równą $0$ przy liczeniu $\varphi(B) - \varphi(A)$).

> [!warning] Pułapki w wyznaczaniu potencjału
> - **Stała całkowania zależy od pozostałych zmiennych:** po całkowaniu po $x$ nie dopisuj liczby $C$, lecz funkcję $C_1(y, z)$ (w 2D: $C_1(y)$)!
> - **Zniknięcie zmiennej $x$ w kroku 2 (i $x, y$ w kroku 3):** po przyrównaniu $\frac{\partial \varphi}{\partial y} = Q$ wszystkie wyrazy z $x$ **muszą się zredukować**! Jeśli $x$ nie znika, oznacza to błąd w rachunkach albo brak zachowawczości pola.
> - **Alternatywa bez szukania potencjału (całkowanie po łamanej osiowej):** na obszarze gwiaździstym względem $(x_0, y_0, z_0)$ można scałkować pole od $(x_0, y_0, z_0)$ do $(x, y, z)$ po trzech odcinkach równoległych do osi:
>   $$\varphi(x, y, z) = \int_{x_0}^{x} P(t, y_0, z_0) \, dt + \int_{y_0}^{y} Q(x, t, z_0) \, dt + \int_{z_0}^{z} R(x, y, t) \, dt$$

> [!tip]- Szybki test jednospójności dziedziny $U$
>
> | Dziedzina $U$ | Czy jest jednospójna? | Przykład |
> | :--- | :--- | :--- |
> | Całe $\mathbb{R}^2$, $\mathbb{R}^3$, półpłaszczyzna, kula, kostka | **Tak** | $U = \{(x, y) : x > 0\}$ |
> | $\mathbb{R}^2 \setminus \{(0, 0)\}$ (płaszczyzna z wyciętym punktem) | **Nie** | Mianownik $x^2 + y^2$ w 2D |
> | $\mathbb{R}^3 \setminus \{(0, 0, 0)\}$ (przestrzeń 3D bez jednego punktu!) | **Tak!** | Pole grawitacyjne/Coulomba $1/r^3$ w 3D ma potencjał $-1/r$ |

> [!example]- Wyznaczenie potencjału i całki w $\mathbb{R}^2$
> Zbadaj zachowawczość pola $F(x, y) = \big(e^y + 2xy, \; x e^y + x^2 - 3y^2\big)$ i oblicz $\int_L \langle F, d\gamma \rangle$ z $A(0, 1)$ do $B(2, 0)$:
> 1. Dziedzina $U = \mathbb{R}^2$ jest jednospójna, $F \in C^\infty(\mathbb{R}^2)$.
> 2. $P_y = e^y + 2x$, $\; Q_x = e^y + 2x \implies P_y = Q_x \implies$ pole jest **zachowawcze**.
> 3. Szukamy potencjału:
>    - $\varphi(x, y) = \int (e^y + 2xy) \, dx = x e^y + x^2 y + C_1(y)$.
>    - $\varphi_y = x e^y + x^2 + C_1'(y) = x e^y + x^2 - 3y^2 \implies C_1'(y) = -3y^2 \implies C_1(y) = -y^3 + C$.
>    - Zatem $\varphi(x, y) = x e^y + x^2 y - y^3$.
> 4. Całka: $\varphi(2, 0) - \varphi(0, 1) = (2 \cdot 1 + 0 - 0) - (0 + 0 - 1) = 2 - (-1) = \mathbf{3}$.

---

← [[Schemat - Obliczanie całek krzywoliniowych pierwszego i drugiego rodzaju|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Obliczanie całek powierzchniowych|Następna]] →
