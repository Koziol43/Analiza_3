---
typ: schemat
tags:
  - analiza3
  - schemat
  - pole_obszaru
  - objetosc
  - pole_powierzchni
  - calka_wielokrotna
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Miara Jordana i zastosowania geometryczne całek]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
  - "[[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne]]"
---
# Algorytm: Wyznaczanie pól, objętości i pól powierzchni całkowaniem

```mermaid
flowchart TD
    A["Przeczytaj treść: pole 2D, objętość 3D<br/>czy pole powierzchni?"] --> B{"Który obiekt<br/>geometryczny?"}
    B -->|"Pole obszaru 2D"| C["Oblicz<br/>$$\iint_D 1\,dx\,dy$$<br/>(często w biegunowych)"]
    B -->|"Objętość bryły 3D"| D["Oblicz $$\iiint_V 1\,dx\,dy\,dz$$<br/>lub $$\iint_{D_{xy}} (\varphi_2 - \varphi_1)\,dx\,dy$$"]
    B -->|"Pole powierzchni $$z = f(x, y)$$"| E["Policz $$f_x, f_y$$ i oblicz<br/>$$\iint_D \sqrt{1 + f_x^2 + f_y^2}\,dx\,dy$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D,E start
    class B dec
```

> [!abstract] Dobieranie zmiennych przy polach i objętościach

| Zadanie | Wzór całkowy | Kiedy przejść na współrzędne krzywoliniowe |
| :--- | :--- | :--- |
| **Pole obszaru $D \subset \mathbb{R}^2$** | $\iint_D 1\,dx\,dy$ | Gdy brzeg zawiera okręgi, łuki lub kąty<br/>(np. $x^2 + y^2 - 2y = 0$, $y \geqslant \lvert x \rvert$) |
| **Objętość bryły $V \subset \mathbb{R}^3$** | $\iiint_V 1\,dx\,dy\,dz$<br/>*(lub $\iint_{D_{xy}} (\varphi_2 - \varphi_1)\,dx\,dy$)* | Gdy przekrój lub rzut to koło $\implies$ **walcowe**;<br/>gdy kula/wycinek kuli $\implies$ **sferyczne** |
| **Pole powierzchni $S$** | $\iint_D \sqrt{1 + f_x^2 + f_y^2}\,dx\,dy$ | Gdy rzut $D$ na $OXY$ lub podcałkowy pierwiastek<br/>upraszczają się w biegunowych |

> [!warning] Pułapki kolokwialne
> - **Wyznaczanie $r(\alpha)$ z równania okręgu (Wykład 3):** dla okręgu $x^2 + y^2 - 2y = 0$ podstaw $x = r\cos\alpha$, $y = r\sin\alpha$:
>   $$r^2 - 2r\sin\alpha = 0 \implies r(r - 2\sin\alpha) = 0 \implies r = 2\sin\alpha \quad (r > 0)$$
>   i zawsze sprawdź, dla jakich kątów $\alpha$ otrzymane $r(\alpha) \geqslant 0$.
> - **Rozcinanie obszaru kątowego na mniejsze kawałki:** jeśli obszar leży w wielu ćwiartkach z różnymi granicami promienia lub funkcji, podziel go na obszary o rozłącznych wnętrzach i zsumuj całki.

> [!tip]- Szybki skrót przy wyznaczaniu kąta $\alpha$ dla $y \geqslant \lvert x \rvert$
> - W I ćwiartce ($x \geqslant 0, \; y \geqslant 0$): $y \geqslant x \implies \sin\alpha \geqslant \cos\alpha \implies \alpha \in \left[\frac{\pi}{4}, \frac{\pi}{2}\right]$.
> - W II ćwiartce ($x \leqslant 0, \; y \geqslant 0$): $y \geqslant -x \implies \sin\alpha \geqslant -\cos\alpha \implies \alpha \in \left[\frac{\pi}{2}, \frac{3\pi}{4}\right]$.
> Łącznie daje to spójny przedział $\alpha \in \left[\frac{\pi}{4}, \frac{3\pi}{4}\right]$.

> [!example]- Ćwiczenie z Wykładu 3 – Pole obszaru $D$ w $y \geqslant \lvert x \rvert$ oraz wewnątrz $x^2 + y^2 - 2y = 0$
> 1. **Przekształcenie okręgu do biegunowych:**
>    $$x^2 + y^2 - 2y = 0 \iff x^2 + (y - 1)^2 = 1$$
>    Podstawiając $x = r\cos\alpha$, $y = r\sin\alpha$ (dla $r > 0$):
>    $$r^2 - 2r\sin\alpha = 0 \implies r = 2\sin\alpha$$
>    Dla $\alpha \in \left[\frac{\pi}{4}, \frac{3\pi}{4}\right]$ zachodzi $\sin\alpha \geqslant \frac{\sqrt{2}}{2} > 0$, więc $0 \leqslant r \leqslant 2\sin\alpha$ oraz $\alpha \in \left[\frac{\pi}{4}, \frac{3\pi}{4}\right]$.
> 2. **Obliczenie pola z całki podwójnej:**
>    $$\begin{aligned}
>    \lvert D \rvert = \iint_D 1\,dx\,dy &= \int_{\pi/4}^{3\pi/4} \left( \int_0^{2\sin\alpha} r\,dr \right) d\alpha = \int_{\pi/4}^{3\pi/4} \left[\frac{r^2}{2}\right]_0^{2\sin\alpha} d\alpha \\
>    &= \int_{\pi/4}^{3\pi/4} 2\sin^2\alpha\,d\alpha = \int_{\pi/4}^{3\pi/4} \big(1 - \cos(2\alpha)\big)\,d\alpha \\
>    &= \left[\alpha - \frac{\sin(2\alpha)}{2}\right]_{\pi/4}^{3\pi/4} = \left(\frac{3\pi}{4} - \frac{\sin\frac{3\pi}{2}}{2}\right) - \left(\frac{\pi}{4} - \frac{\sin\frac{\pi}{2}}{2}\right) \\
>    &= \left(\frac{3\pi}{4} + \frac{1}{2}\right) - \left(\frac{\pi}{4} - \frac{1}{2}\right) = \mathbf{\frac{\pi}{2} + 1}
>    \end{aligned}$$

---

← [[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Zmiana kolejności całkowania i obszar regularny|Następna]] →
