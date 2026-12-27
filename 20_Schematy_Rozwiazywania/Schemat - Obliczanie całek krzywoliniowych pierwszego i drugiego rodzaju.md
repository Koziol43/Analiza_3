---
typ: schemat
tags:
  - analiza3
  - schemat
  - calka_krzywoliniowa
  - parametryzacja
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Całka krzywoliniowa pierwszego rodzaju]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Schemat - Parametryzacja krzywych]]"
  - "[[Schemat - Badanie zachowawczości pola i wyznaczanie potencjału]]"
---
# Algorytm: Obliczanie całek krzywoliniowych pierwszego i drugiego rodzaju

```mermaid
flowchart TD
    A["Rozpoznaj rodzaj całki:<br/>$$ds$$ (I rodzaju) czy $$P\,dx + Q\,dy + R\,dz$$ (II rodzaju)?"] --> B{"Który rodzaj całki?"}
    B -->|"I rodzaju (skalarna, $$ds$$)"| C["Krok 1: Sprawdź czy krzywa jest kawałkami gładka<br/>Krok 2: Sparametryzuj $$\gamma(t),\, a \leqslant t \leqslant b$$<br/>Krok 3: Policz $$ds = \Vert \gamma'(t) \Vert\,dt$$<br/>Krok 4: Oblicz $$\int_a^b f(\gamma(t))\,\Vert \gamma'(t) \Vert\,dt$$"]
    B -->|"II rodzaju (wektorowa)"| D{"Czy pole $$F$$ jest zachowawcze<br/>($$\operatorname{rot} F = \vec{0}$$ na obszarze jednospójnym)?"}
    D -->|"Tak"| E["SKRÓT: wyznacz potencjał $$\varphi$$<br/>i policz $$\varphi(B) - \varphi(A)$$<br/>(dla pętli zamkniętej wynik $$= 0$$)"]
    D -->|"Nie, ale krzywa $$L$$ jest ZAMKNIĘTA"| F["Sprawdź twierdzenie Greena (2D)<br/>lub twierdzenie Stokesa (3D)"]
    D -->|"Nie (krzywa otwarta lub prosta)"| G["Krok 1: Sparametryzuj $$\gamma(t)$$ ZGODNIE z kierunkiem $$L$$<br/>Krok 2: Podstaw $$x(t), y(t), z(t)$$ i $$dx = x'(t)\,dt$$ itp.<br/>Krok 3: Oblicz $$\int_a^b \langle F(\gamma(t)), \gamma'(t) \rangle\,dt$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,G start
    class B,D dec
    class E,F ok
```

> [!abstract] Porównanie obu rodzajów całek krzywoliniowych

| Cecha | I rodzaju $\int_L f \, ds$ | II rodzaju $\int_L \langle F, d\gamma \rangle$ |
| :--- | :--- | :--- |
| **Funkcja podcałkowa** | Skalarna $f(x, y, z)$ | Pole wektorowe $F = (P, Q, R)$ |
| **Element różniczkowy** | $ds = \|\gamma'(t)\| \, dt \geqslant 0$ | $d\gamma = (x'(t), y'(t), z'(t)) \, dt$ |
| **Zmiana kierunku ($-L$)** | Wartość **bez zmian** | **Zmiana znaku** ($-I$) |

> [!warning] Najczęstsze błędy
> - **Odwrócenie granic w całce I rodzaju:** dla $\int_L f \, ds$ zawsze całkujesz od dolnej do górnej granicy parametru ($a \leqslant b$), niezależnie od tego, czy idziesz z $A$ do $B$, czy z $B$ do $A$.
> - **Niezgodny zwrot w całce II rodzaju:** przed policzeniem całki sprawdź w parametryzacji, czy $\gamma(t_{\text{start}}) = A$ oraz $\gamma(t_{\text{koniec}}) = B$.
> - **Krzywa łamana (kilka odcinków):** rozbij całkę na sumę całek po gładkich fragmentach $L = L_1 \cup L_2 \cup \dots \cup L_k$ — na odcinku pionowym $x = c$ masz $dx = 0$, a na poziomym $y = c$ masz $dy = 0$.

> [!tip]- Szybkie parametryzacje standardowych łuków
> - **Odcinek od $A$ do $B$:** $\gamma(t) = A + t(B - A)$, $t \in [0, 1]$, $\gamma'(t) = B - A$ (stały wektor!).
> - **Okrąg $(x - x_0)^2 + (y - y_0)^2 = R^2$ dodatnio:** $\gamma(t) = (x_0 + R\cos t, \, y_0 + R\sin t)$, $t \in [0, 2\pi]$.
> - **Wykres $y = g(x)$ od $x = a$ do $x = b$:** $\gamma(x) = (x, g(x))$, $dx = dx$, $dy = g'(x)\,dx$, $ds = \sqrt{1 + (g'(x))^2}\,dx$.

> [!example]- Wzorcowy przykład porównawczy (ten sam łuk paraboli)
> Niech $L$ będzie łukiem paraboli $y = x^2$ od $A(0, 0)$ do $B(1, 1)$: $\gamma(t) = (t, t^2)$, $t \in [0, 1]$, $\gamma'(t) = (1, 2t)$.
> - **Całka I rodzaju** $\int_L x \, ds$:
>   $$\int_0^1 t \sqrt{1 + 4t^2} \, dt = \left[ \frac{1}{12}(1 + 4t^2)^{3/2} \right]_0^1 = \mathbf{\frac{5\sqrt{5} - 1}{12}}$$
> - **Całka II rodzaju** $\int_L y \, dx + x^2 \, dy$:
>   $$\int_0^1 \big( t^2 \cdot 1 + t^2 \cdot 2t \big) \, dt = \int_0^1 (t^2 + 2t^3) \, dt = \frac{1}{3} + \frac{1}{2} = \mathbf{\frac{5}{6}}$$

---

← [[Twierdzenie - Stokesa|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Badanie zachowawczości pola i wyznaczanie potencjału|Następna]] →
