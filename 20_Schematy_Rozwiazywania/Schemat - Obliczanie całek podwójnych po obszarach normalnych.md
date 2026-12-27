---
typ: schemat
tags:
  - analiza3
  - schemat
  - calka_podwojna
  - zbior_normalny
  - twierdzenie_fubiniego
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiór normalny i regularny]]"
  - "[[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności]]"
  - "[[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne]]"
---
# Algorytm: Obliczanie całek podwójnych po obszarach normalnych

```mermaid
flowchart TD
    A["Naszkicuj obszar całkowania $$D$$<br/>w układzie $$OXY$$ i wyznacz punkty przecięcia"] --> B{"Czy granice zawierają<br/>$$x^2 + y^2$$ (koło, pierścień, wycinek)?"}
    B -->|Tak| C["Przejdź na współrzędne biegunowe<br/>(zob. osobny schemat)"]
    B -->|Nie| D{"Wybierz kierunek opisu $$D$$:<br/>pionowy ($$OX$$) czy poziomy ($$OY$$)?"}
    D -->|"Jeden sufit i jedna podłoga<br/>bez rozcinania obszaru"| E["Normalny wzgl. $$OX$$:<br/>$$\int_a^b \left(\int_{\varphi(x)}^{\psi(x)} f(x,y)\,dy\right) dx$$"]
    D -->|"Jedna lewa i jedna prawa ściana<br/>bez rozcinania obszaru"| F["Normalny wzgl. $$OY$$:<br/>$$\int_c^d \left(\int_{\alpha(y)}^{\beta(y)} f(x,y)\,dx\right) dy$$"]
    D -->|"Obszar łamie się po obu osiach"| G["Podziel $$D = D_1 \cup D_2$$<br/>(obszar regularny) i zsumuj całki"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,E,F,G start
    class B,D dec
```

> [!abstract] Procedura 4 kroków na kolokwium
> 1. **Rysunek i punkty przecięcia:** naszkicuj wszystkie krzywe ograniczające $D$ i rozwiąż układy równań wyznaczające ich punkty wspólne.
> 2. **Wybór kolejności całkowania ($OX$ vs $OY$):** wybierz oś, wzdłuż której obszar **nie wymaga rozcinania** na dwa kawałki (albo dla której całka wewnętrzna ma prostszą funkcję pierwotną).
> 3. **Zapis nierówności i całki iterowanej:** do całki zewnętrznej wpisz **stałe** granice liczbowe, a do wewnętrznej — wzory krzywych (od dolnej do górnej lub od lewej do prawej).
> 4. **Obliczenie od środka na zewnątrz:** najpierw wyznacz całkę wewnętrzną (traktując drugą zmienną jak stałą), uprość wynik i scałkuj po zmiennej zewnętrznej.

> [!warning] Pułapki kolokwialne
> - **Mylenie normalności względem $OX$ z normalnością względem $OY$:**
>   - całka $\int_a^b dx \int_{\varphi(x)}^{\psi(x)} dy$ odpowiada normalności względem **$OX$** (stałe granice ma $x$),
>   - całka $\int_c^d dy \int_{\alpha(y)}^{\beta(y)} dx$ odpowiada normalności względem **$OY$** (stałe granice ma $y$).
> - **Symetria obszaru i parzystość funkcji (oszczędność czasu):** jeśli obszar $D$ jest symetryczny względem osi $OY$ (czyli dla każdego $(x, y) \in D$ także $(-x, y) \in D$), a funkcja podcałkowa jest **nieparzysta** względem $x$ (tzn. $f(-x, y) = -f(x, y)$), to jej całka po $D$ od razu wynosi **$0$**!
> - **Znane pole geometryczne:** całka $\int_{-R}^R \sqrt{R^2 - x^2}\,dx$ to pole półkola o promieniu $R$, czyli $\frac{1}{2}\pi R^2$ — nie musisz liczyć jej podstawieniem trygonometrycznym, o ile powołasz się na interpretację geometryczną pola koła.

> [!example]- Przykład z wykładu – Całka podwójna po górnym półkolu
> **Polecenie:** Obliczyć $\iint_D (3x + 2y)\,dx\,dy$ na obszarze $D = \{(x, y) \in \mathbb{R}^2 : y \geqslant 0, \; x^2 + y^2 \leqslant 1\}$.
>
> 1. **Opis obszaru (normalny względem osi $OY$):**
>    Z nierówności $x^2 + y^2 \leqslant 1$ wyznaczamy $x \in [-\sqrt{1 - y^2}, \sqrt{1 - y^2}]$ dla $y \in [0, 1]$:
>    $$D = \{(x, y) \in \mathbb{R}^2 : 0 \leqslant y \leqslant 1, \;\; -\sqrt{1 - y^2} \leqslant x \leqslant \sqrt{1 - y^2}\}$$
> 2. **Całka iterowana i obliczenia:**
>    $$\begin{aligned}
>    \iint_D (3x + 2y)\,dx\,dy &= \int_0^1 \left( \int_{-\sqrt{1-y^2}}^{\sqrt{1-y^2}} (3x + 2y)\,dx \right) dy \\
>    &= \int_0^1 \left[ \frac{3}{2}x^2 + 2xy \right]_{x=-\sqrt{1-y^2}}^{x=\sqrt{1-y^2}} dy \\
>    &= \int_0^1 \left( \left(\frac{3}{2}(1 - y^2) + 2y\sqrt{1 - y^2}\right) - \left(\frac{3}{2}(1 - y^2) - 2y\sqrt{1 - y^2}\right) \right) dy \\
>    &= \int_0^1 4y\sqrt{1 - y^2}\,dy
>    \end{aligned}$$
> 3. **Podstawienie $t = 1 - y^2$** ($dt = -2y\,dy$, dla $y = 0 \implies t = 1$, dla $y = 1 \implies t = 0$):
>    $$\int_0^1 4y\sqrt{1 - y^2}\,dy = -2\int_1^0 \sqrt{t}\,dt = 2\int_0^1 t^{1/2}\,dt = 2 \cdot \left[\frac{2}{3}t^{3/2}\right]_0^1 = \mathbf{\frac{4}{3}}$$

---

← [[Twierdzenie - O zamianie zmiennych w całce wielokrotnej|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne|Następna]] →
