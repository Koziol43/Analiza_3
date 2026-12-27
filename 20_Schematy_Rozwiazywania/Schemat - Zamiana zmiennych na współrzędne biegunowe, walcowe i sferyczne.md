---
typ: schemat
tags:
  - analiza3
  - schemat
  - wspolrzedne_biegunowe
  - wspolrzedne_walcowe
  - wspolrzedne_sferyczne
  - zamiana_zmiennych
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - O zamianie zmiennych w całce wielokrotnej]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
---
# Algorytm: Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne

```mermaid
flowchart TD
    A["Rozpoznaj obszar i funkcję<br/>podcałkową (2D lub 3D)"] --> B{"Czy to 2D czy 3D?"}
    B -->|"2D"| C["Biegunowe:<br/>$$x = r\cos\alpha,\, y = r\sin\alpha$$<br/>jakobian: $$r$$"]
    B -->|"3D"| D{"Która geometria dominuje?"}
    D -->|"Kula / wycinek kuli<br/>($$x^2 + y^2 + z^2 \leqslant R^2$$)"| E["Sferyczne:<br/>jakobian $$r^2\cos\theta$$<br/>(lub $$r^2\sin\theta$$)"]
    D -->|"Walec / stożek /<br/>paraboloida obrotowa"| F["Walcowe:<br/>$$x = r\cos\alpha,\, y = r\sin\alpha,\, z = z$$<br/>jakobian: $$r$$"]
    C --> G["Wyznacz zakres kątów i $$r$$ (ew. $$z$$)<br/>i oblicz całkę iterowaną"]
    E --> G
    F --> G
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,E,F,G start
    class B,D dec
```

> [!abstract] Szybka ściągawka granic i jakobianów

| Układ i jakobian | Typowy obszar | Granice zmiennych |
| :--- | :--- | :--- |
| **Biegunowe (2D)**<br/>jakobian: $r$ | Koło $x^2 + y^2 \leqslant R^2$<br/>w I ćwiartce ($x, y \geqslant 0$) | $r \in [0, R]$<br/>$\alpha \in \left[0, \frac{\pi}{2}\right]$ |
| **Walcowe (3D)**<br/>jakobian: $r$ | Stożek ścięty<br/>$\sqrt{x^2 + y^2} \leqslant z \leqslant 1$ | $\alpha \in [0, 2\pi], \;\; r \in [0, 1]$<br/>$z \in [r, 1]$ |
| **Sferyczne (3D)** *(z wykładu)*<br/>jakobian: $r^2\cos\theta$ | Kula $x^2 + y^2 + z^2 \leqslant R^2$<br/>w I oktancie ($x, y, z \geqslant 0$) | $r \in [0, R], \;\; \alpha \in \left[0, \frac{\pi}{2}\right]$<br/>$\theta \in \left[0, \frac{\pi}{2}\right]$ |

> [!info] Całki trygonometryczne przydatne „z pamięci” na kolokwium (Wykład 3)
> - $\displaystyle\int \cos^2 x\,dx = \frac{1}{2}\int (1 + \cos 2x)\,dx = \frac{x}{2} + \frac{\sin 2x}{4} + C$
> - $\displaystyle\int \sin^2 x\,dx = \frac{1}{2}\int (1 - \cos 2x)\,dx = \frac{x}{2} - \frac{\sin 2x}{4} + C$
> - $\displaystyle\int \cos^4 x\,dx = \int \left(\frac{1 + \cos 2x}{2}\right)^2 dx = \frac{3}{8}x + \frac{1}{4}\sin 2x + \frac{1}{32}\sin 4x + C$
> - $\displaystyle\int \cos x \sin x\,dx = \frac{1}{2}\int \sin 2x\,dx = -\frac{\cos 2x}{4} + C = \frac{\sin^2 x}{2} + C$

> [!warning] Pułapki kolokwialne
> - **Nie zgub czynnika $r$ ani $r^2\cos\theta$:** zawsze mnożymy podcałkową funkcję po podstawieniu przez jakobian (w ćwiczeniu sferycznym z $f(x, y, z) = z = r\sin\theta$ dostajemy $r\sin\theta \cdot r^2\cos\theta = r^3\sin\theta\cos\theta$).
> - **Współrzędne walcowe dla stożka $\sqrt{x^2 + y^2} \leqslant z \leqslant 1$:** rzut na płaszczyznę $OXY$ to koło $x^2 + y^2 \leqslant 1$ ($r \in [0, 1]$, $\alpha \in [0, 2\pi]$), a $z$ zmienia się od powierzchni stożka $z = r$ do płaszczyzny $z = 1$.

> [!tip]- Jak rozpoznać I oktant ($x \geqslant 0, \; y \geqslant 0, \; z \geqslant 0$) we współrzędnych sferycznych?
> W konwencji $x = r\cos\alpha\cos\theta$, $y = r\sin\alpha\cos\theta$, $z = r\sin\theta$:
> - $z \geqslant 0$ (dla $r > 0$) $\iff \sin\theta \geqslant 0 \iff \theta \in \left[0, \frac{\pi}{2}\right]$,
> - przy $\cos\theta \geqslant 0$ warunki $x \geqslant 0$ oraz $y \geqslant 0$ dają $\cos\alpha \geqslant 0$ i $\sin\alpha \geqslant 0 \iff \alpha \in \left[0, \frac{\pi}{2}\right]$.

> [!example]- Ćwiczenia z Wykładu 3 – Sferyczne i walcowe krok po kroku
> - **1. Sferyczne:** Obliczyć $\iiint_V z\,dx\,dy\,dz$, gdzie $V$ to część kuli $x^2 + y^2 + z^2 \leqslant 9$ leżąca w I oktancie ($x, y, z \geqslant 0$):
>   - Granice: $r \in [0, 3]$, $\alpha \in \left[0, \frac{\pi}{2}\right]$, $\theta \in \left[0, \frac{\pi}{2}\right]$.
>   - Całka z jakobianem $r^2\cos\theta$ oraz $z = r\sin\theta$:
>     $$\begin{aligned}
>     \iiint_V z\,dx\,dy\,dz &= \int_0^{\pi/2} \left( \int_0^{\pi/2} \left( \int_0^3 (r\sin\theta)\cdot r^2\cos\theta\,dr \right) d\theta \right) d\alpha \\
>     &= \int_0^{\pi/2} \left( \int_0^{\pi/2} \sin\theta\cos\theta \cdot \left[\frac{r^4}{4}\right]_0^3 \, d\theta \right) d\alpha \\
>     &= \frac{81}{4} \int_0^{\pi/2} \left[\frac{\sin^2\theta}{2}\right]_0^{\pi/2} d\alpha = \frac{81}{4} \cdot \frac{1}{2} \cdot \frac{\pi}{2} = \mathbf{\frac{81\pi}{16}}
>     \end{aligned}$$
> - **2. Walcowe:** Obliczyć $\iiint_U (x^2 + y^2)\,dx\,dy\,dz$, gdzie $U$ jest określony nierównościami $\sqrt{x^2 + y^2} \leqslant z \leqslant 1$:
>   - Granice: $\alpha \in [0, 2\pi]$, $r \in [0, 1]$, $z \in [r, 1]$ (oraz $x^2 + y^2 = r^2$, jakobian $r$):
>     $$\begin{aligned}
>     \iiint_U (x^2 + y^2)\,dx\,dy\,dz &= \int_0^{2\pi} \left( \int_0^1 \left( \int_r^1 r^2 \cdot r\,dz \right) dr \right) d\alpha \\
>     &= \int_0^{2\pi} \left( \int_0^1 r^3(1 - r)\,dr \right) d\alpha = \int_0^{2\pi} \left[\frac{r^4}{4} - \frac{r^5}{5}\right]_0^1 d\alpha \\
>     &= \int_0^{2\pi} \frac{1}{20}\,d\alpha = \frac{1}{20} \cdot 2\pi = \mathbf{\frac{\pi}{10}}
>     \end{aligned}$$

---

← [[Schemat - Obliczanie całek podwójnych po obszarach normalnych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie pól, objętości i pól powierzchni całkowaniem|Następna]] →
