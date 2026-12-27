---
typ: schemat
tags:
  - analiza3
  - schemat
  - calka_powierzchniowa
  - strumien_pola
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Płat powierzchniowy, powierzchnia i orientacja]]"
  - "[[Definicja - Całka powierzchniowa niezorientowana]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Algorytm: Obliczanie całek powierzchniowych

```mermaid
flowchart TD
    A["Rozpoznaj rodzaj całki:<br/>niezorientowana ($$dS$$) czy zorientowana ($$\langle F, \vec{n}\rangle\,dS$$)?"] --> B{"Czy to całka ZORIENTOWANA<br/>po powierzchni ZAMKNIĘTEJ?"}
    B -->|"Tak"| C["SKRÓT: zastosuj twierdzenie<br/>Gaussa-Ostrogradskiego<br/>$$\iiint_V \operatorname{div} F\,dV$$"]
    B -->|"Nie"| D{"Jak zadany jest płat $$\Sigma$$?"}
    D -->|"Wykres $$z = g(x, y)$$<br/>nad obszarem $$D \subseteq OXY$$"| E["Wektor normalny w górę:<br/>$$\vec{N} = (-g_x, -g_y, 1)$$<br/>$$\Vert \vec{N} \Vert = \sqrt{1 + g_x^2 + g_y^2}$$"]
    D -->|"Walec / sfera / płat<br/>parametryczny $$\Phi(u, v)$$"| F["Policz $$\Phi_u,\, \Phi_v$$<br/>i wektor normalny<br/>$$\vec{N} = \Phi_u \times \Phi_v$$"]
    E --> G{"Niezorientowana czy zorientowana?"}
    F --> G
    G -->|"Niezorientowana (I rodzaju)"| H["$$\iint_D f(\Phi)\,\Vert \vec{N} \Vert\,du\,dv$$"]
    G -->|"Zorientowana (II rodzaju)"| I["Sprawdź zwrot $$\vec{N}$$ w punkcie testowym!<br/>$$\pm\iint_D \langle F(\Phi), \vec{N} \rangle\,du\,dv$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,E,F,H,I start
    class B,D,G dec
    class C ok
```

> [!abstract] Zestawienie kroków dla obu rodzajów całek powierzchniowych

| Etap | I rodzaju (niezorientowana) | II rodzaju (zorientowana) |
| :--- | :--- | :--- |
| **1. Podstawienie płata** | Podstaw $z = g(x, y)$ lub $\Phi(u, v)$ do $f$ | Podstaw $z = g(x, y)$ lub $\Phi(u, v)$ do $F = (P, Q, R)$ |
| **2. Czynnik geometryczny** | Mnożysz przez $\|\vec{N}\| = \sqrt{1 + g_x^2 + g_y^2}$ | Liczysz iloczyn skalarny $\pm\langle F, \vec{N} \rangle$ (bez pierwiastka!) |
| **3. Kontrola znaku** | Zawsze znak **$+$** | **$+$** gdy $\vec{N}$ zgodny z $\vec{n}$, **$-$** gdy przeciwny |

> [!warning] Najczęstsze błędy
> - **Brak sprawdzenia orientacji w całce II rodzaju:** dla płata $z = g(x, y)$ wektor $(-g_x, -g_y, 1)$ jest ZAWSZE skierowany **w górę**. Dla orientacji w dół (np. dolna półsfera lub dolna strona paraboloidy) koniecznie zmień znak na $(g_x, g_y, -1)$.
> - **Użycie wzoru $z = g(x, y)$ do płata niejednoznacznego (np. całej sfery):** równanie $x^2 + y^2 + z^2 = R^2$ rozpada się na dwie półsfery ($z = +\sqrt{\dots}$ i $z = -\sqrt{\dots}$) — zamiast dzielić, użyj parametryzacji sferycznej!
> - **Zapomnienie o granicach rzutu $D$:** rzut $D$ płata na $OXY$ wyznaczasz z równań brzegowych (np. przecięcia stożka $z = \sqrt{x^2 + y^2}$ z płaszczyzną $z = 2$ daje koło $x^2 + y^2 \leqslant 4$).

> [!tip]- Szybki trik dla kuli / sfery w całce II rodzaju
> Na sferze o środku w $(0, 0, 0)$ i promieniu $R$ zewnętrzny jednostkowy wektor normalny to po prostu:
> $$\vec{n} = \frac{1}{R}(x, y, z)$$
> Wtedy $\langle F, \vec{n} \rangle$ upraszcza się błyskawicznie — np. dla $F(x, y, z) = (x, y, z)$ mamy $\langle F, \vec{n} \rangle = \frac{x^2 + y^2 + z^2}{R} = R$, więc $\iint_\Sigma \langle F, \vec{n} \rangle \, dS = R \cdot |\Sigma| = R \cdot 4\pi R^2 = 4\pi R^3$ bez żadnego całkowania!

> [!example]- Całka I i II rodzaju po fragmencie płaszczyzny $x + y + z = 1$ w I oktancie ($x, y, z \geqslant 0$)
> Rzutem na $OXY$ jest trójkąt $D = \{(x, y) : x \geqslant 0, \; y \geqslant 0, \; x + y \leqslant 1\}$ o polu $|D| = \frac{1}{2}$.
> Zapis jawny: $g(x, y) = 1 - x - y$, skąd $g_x = -1$, $g_y = -1$, $\vec{N} = (1, 1, 1)$, $\|\vec{N}\| = \sqrt{3}$.
> - **I rodzaju** $\iint_\Sigma z \, dS$:
>   $$\iint_D (1 - x - y)\sqrt{3} \, dx \, dy = \sqrt{3} \int_0^1 \left( \int_0^{1-x} (1 - x - y) \, dy \right) dx = \sqrt{3} \int_0^1 \frac{(1 - x)^2}{2} \, dx = \mathbf{\frac{\sqrt{3}}{6}}$$
> - **II rodzaju** $\iint_\Sigma \langle (x, y, z), \vec{n} \rangle \, dS$ (orientacja w górę, zgodna z $\vec{N} = (1, 1, 1)$):
>   Na płaszczyźnie $x + y + z = 1$ mamy $\langle (x, y, z), (1, 1, 1) \rangle = x + y + z = 1$, więc:
>   $$\iint_D 1 \, dx \, dy = |D| = \mathbf{\frac{1}{2}}$$

---

← [[Schemat - Badanie zachowawczości pola i wyznaczanie potencjału|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)|Następna]] →
