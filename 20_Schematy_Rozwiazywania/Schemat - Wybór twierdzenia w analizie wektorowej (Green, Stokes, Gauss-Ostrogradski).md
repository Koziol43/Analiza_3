---
typ: schemat
tags:
  - analiza3
  - schemat
  - twierdzenie_greena
  - twierdzenie_stokesa
  - gaussa_ostrogradskiego
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - Greena]]"
  - "[[Twierdzenie - Stokesa]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
---
# Algorytm: Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)

```mermaid
flowchart TD
    A["Jakiego typu całkę masz obliczyć?"] --> B{"Krzywoliniowa II rodzaju<br/>czy Powierzchniowa II rodzaju?"}
    B -->|"Krzywoliniowa II rodzaju<br/>$$\int_L \langle F, d\gamma \rangle$$"| C{"Czy $$\operatorname{rot} F = \vec{0}$$ (lub $$P_y = Q_x$$)<br/>na obszarze jednospójnym?"}
    C -->|Tak| D["POLE ZACHOWAWCZE:<br/>$$\varphi(B) - \varphi(A)$$ (lub $$0$$ po pętli)"]
    C -->|Nie| E{"Czy krzywa $$L$$ jest ZAMKNIĘTA<br/>(lub łatwo ją domknąć)?"}
    E -->|"Tak, w 2D"| F["TWIERDZENIE GREENA:<br/>$$\pm\iint_D (Q_x - P_y)\,dx\,dy$$"]
    E -->|"Tak, w 3D"| G["TWIERDZENIE STOKESA:<br/>$$\iint_\Sigma \langle \operatorname{rot} F, \vec{n} \rangle\,dS$$"]
    E -->|"Nie (otwarta)"| H["Licz z definicji przez parametryzację"]
    B -->|"Powierzchniowa II rodzaju<br/>$$\iint_\Sigma \langle F, \vec{n} \rangle\,dS$$"| I{"Czy powierzchnia $$\Sigma$$ jest<br/>ZAMKNIĘTA (lub łatwo ją domknąć)?"}
    I -->|Tak| J["GAUSS-OSTROGRADSKI:<br/>$$\pm\iiint_V \operatorname{div} F\,dV$$<br/>(ew. minus strumień przez wieczko)"]
    I -->|Nie| K{"Czy pole ma postać $$\operatorname{rot} G$$?"}
    K -->|Tak| L["TWIERDZENIE STOKESA:<br/>zamień na prostszy płat lub brzeg $$\partial\Sigma$$"]
    K -->|Nie| M["Licz bezpośrednio ze wzoru na płat"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,H,M start
    class B,C,E,I,K dec
    class D,F,G,J,L ok
```

> [!abstract] Szybka tabela porównawcza czterech głównych narzędzi

| Narzędzie | Typ całki i warunek | Wzór (orientacja dodatnia) |
| :--- | :--- | :--- |
| **Potencjał (pole zachowawcze)** | Krzywoliniowa II r., $\operatorname{rot} F = \vec{0}$ na obszarze jednospójnym | $\int_L \langle \nabla\varphi, d\gamma \rangle = \varphi(B) - \varphi(A)$ |
| **Twierdzenie Greena** | Zamknięta krzywa w $\mathbb{R}^2$, $F \in C^1(D)$ | $\oint_{\partial D^+} P\,dx + Q\,dy = \iint_D (Q_x - P_y)\,dx\,dy$ |
| **Twierdzenie Stokesa** | Zamknięta krzywa w $\mathbb{R}^3$ lub strumień rotacji przez otwarty płat | $\oint_{\partial\Sigma} \langle F, d\gamma \rangle = \iint_\Sigma \langle \operatorname{rot} F, \vec{n} \rangle\,dS$ |
| **Tw. Gaussa-Ostrogradskiego** | Zamknięta powierzchnia w $\mathbb{R}^3$, $F \in C^1(V)$ | $\iint_{\partial V} \langle F, \vec{n} \rangle\,dS = \iiint_V \operatorname{div} F\,dV$ |

> [!warning] Checklista weryfikacji założeń przed użyciem twierdzenia (punkty na egzaminie!)
> 1. **Gładkość pola ($C^1$):** czy wewnątrz obszaru $D$ / płata $\Sigma$ / bryły $V$ nie ma punktów osobliwych (np. dzielenia przez $0$ w początku układu)?
> 2. **Domkniętość:** czy krzywa $\partial D$ / $\partial \Sigma$ lub powierzchnia $\partial V$ jest naprawdę zamknięta? Jeśli brakuje fragmentu („wieczka” lub odcinka) — domknij, policz i odejmij!
> 3. **Orientacja:**
>    - Green: dodatnia = obszar po lewej (zewnętrzny brzeg przeciwnie do wskazówek zegara).
>    - Stokes: reguła prawej dłoni (kciuk = $\vec{n}$, palce = $\partial \Sigma$).
>    - Gauss-Ostrogradski: dodatnia = normalna **na zewnątrz** bryły.

> [!tip]- Kiedy opłaca się „domknąć” krzywą lub powierzchnię?
> - **Domknięcie krzywej w 2D (Green):** gdy krzywa to np. górny półokrąg $x^2 + y^2 = R^2, \; y \geqslant 0$, a wyrażenie $Q_x - P_y$ jest stałą (lub prostą funkcją). Domykasz średnicą $y = 0$ na osi $OX$ (gdzie $dy = 0$ i często całka po odcinku znika!).
> - **Domknięcie czaszy w 3D (Gauss-Ostrogradski):** gdy płat to np. górna półsfera $z = \sqrt{R^2 - x^2 - y^2}$ lub paraboloida $z = R^2 - x^2 - y^2$ dla $z \geqslant 0$, a $\operatorname{div} F$ jest bardzo prosta. Domykasz dolnym kołem $z = 0$ (gdzie $\vec{n}_0 = (0, 0, -1)$ i zostaje tylko całka z $-R(x, y, 0)$!).

> [!example]- Przykład techniki „domykania wieczkiem” (Gauss-Ostrogradski na czaszy otwartej)
> Oblicz strumień pola $F(x, y, z) = (x + yz, \; y - xz, \; z^2)$ przez górną półsferę $\Sigma: x^2 + y^2 + z^2 = 1, \; z \geqslant 0$ zorientowaną w górę (na zewnątrz półkuli):
> 1. Domykamy półsferę kołem $\Sigma_0 = \{x^2 + y^2 \leqslant 1, \; z = 0\}$ z orientacją w dół $\vec{n}_0 = (0, 0, -1)$, otrzymując zamkniętą półkulę $V$.
> 2. Dywergencja: $\operatorname{div} F = 1 + 1 + 2z = 2 + 2z$.
> 3. Całka potrójna po półkuli $V$:
>    $$\iiint_V (2 + 2z) \, dV = 2 \cdot \frac{2}{3}\pi + 2 \int_0^{2\pi} d\varphi \int_0^{\pi/2} \cos\theta\sin\theta \, d\theta \int_0^1 r^3 \, dr = \frac{4\pi}{3} + 2 \cdot 2\pi \cdot \frac{1}{2} \cdot \frac{1}{4} = \frac{4\pi}{3} + \frac{\pi}{2} = \frac{11\pi}{6}$$
> 4. Strumień przez wieczko $\Sigma_0$ ($z = 0$, $\vec{n}_0 = (0, 0, -1)$):
>    $$\langle F(x, y, 0), (0, 0, -1) \rangle = -0^2 = 0 \implies \iint_{\Sigma_0} \langle F, \vec{n}_0 \rangle \, dS = 0$$
> 5. Wynik: $\iint_\Sigma \langle F, \vec{n} \rangle \, dS = \dfrac{11\pi}{6} - 0 = \mathbf{\dfrac{11\pi}{6}}$.

---

← [[Schemat - Obliczanie całek powierzchniowych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Całka krzywoliniowa i potencjał pola zachowawczego|Następna]] →
