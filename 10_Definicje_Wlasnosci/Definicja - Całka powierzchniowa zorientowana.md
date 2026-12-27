---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_powierzchniowa
  - strumien_pola
  - analiza_wektorowa
aliases:
  - "Całka powierzchniowa II rodzaju"
  - "Strumień przez powierzchnię"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Płat powierzchniowy, powierzchnia i orientacja]]"
  - "[[Definicja - Całka powierzchniowa niezorientowana]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Twierdzenie - Stokesa]]"
  - "[[Schemat - Obliczanie całek powierzchniowych]]"
---
# Definicja - Całka powierzchniowa zorientowana

> [!abstract] Całka powierzchniowa zorientowana (II rodzaju) — strumień pola wektorowego
> Niech $\Sigma \subseteq \mathbb{R}^3$ będzie zorientowanym płatem powierzchniowym regularnym z ciągłym polem jednostkowych wektorów normalnych $\vec{n}$, a $F = (P, Q, R): U \to \mathbb{R}^3$ ciągłym polem wektorowym określonym w otoczeniu $\Sigma$.
>
> **Definicja (jako strumień przez płat zorientowany):**
> **Całką powierzchniową zorientowaną (drugiego rodzaju)** pola wektorowego $F$ przez zorientowany płat $\Sigma$ nazywamy całkę powierzchniową I rodzaju ze składowej normalnej $\langle F, \vec{n} \rangle$:
> $$\iint_{\Sigma} \langle F, \vec{n} \rangle \, dS = \iint_{\Sigma} P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy$$
> *(Spotyka się też zapis bez symbolu iloczynu zewnętrznego: $\iint_\Sigma P \, dy \, dz + Q \, dz \, dx + R \, dx \, dy$.)*
>
> **Zamiana na całkę podwójną (dla parametryzacji $\Phi: D \to \Sigma$):**
> $$\iint_{\Sigma} \langle F, \vec{n} \rangle \, dS = \pm \iint_{D} \big\langle F(\Phi(u, v)), \; \Phi_u(u, v) \times \Phi_v(u, v) \big\rangle \, du \, dv$$
> gdzie znak **$+$** bierzemy, gdy wektor $\Phi_u \times \Phi_v$ jest **zgodny** ze zadaną orientacją $\vec{n}$, a znak **$-$**, gdy jest **przeciwny**.
>
> **Wzór dla wykresu jawnego $z = g(x, y)$, $(x, y) \in D$:**
> $$\iint_{\Sigma} \langle F, \vec{n} \rangle \, dS = \pm \iint_{D} \Big( -P(x, y, g) \frac{\partial g}{\partial x} - Q(x, y, g) \frac{\partial g}{\partial y} + R(x, y, g) \Big) dx \, dy$$
> Znak **$+$** dla orientacji **w górę** ($n_z > 0$), znak **$-$** dla orientacji **w dół** ($n_z < 0$).

> [!info] Własności i interpretacja fizyczna
> - **Zależność od orientacji:** zmiana orientacji płata $\Sigma$ na przeciwną ($-\Sigma$, czyli zamiana $\vec{n}$ na $-\vec{n}$) zmienia znak całki:
>   $$\iint_{-\Sigma} \langle F, \vec{n} \rangle \, dS = -\iint_{\Sigma} \langle F, \vec{n} \rangle \, dS$$
> - **Interpretacja fizyczna:** jeśli $F(x, y, z)$ oznacza pole prędkości cieczy (lub strumień gęstości masy $\rho \vec{v}$), to całka powierzchniowa zorientowana mierzy **strumień objętościowy (lub masowy)** przepływający przez powierzchnię $\Sigma$ w jednostce czasu w stronę wskazywaną przez wektor normalny $\vec{n}$.
> - **Skrócenie normy $\|\Phi_u \times \Phi_v\|$:** ponieważ $\vec{n} = \pm \dfrac{\Phi_u \times \Phi_v}{\|\Phi_u \times \Phi_v\|}$ oraz $dS = \|\Phi_u \times \Phi_v\| \, du \, dv$, długość wektora normalnego skraca się w liczniku i mianowniku — dlatego w całce zorientowanej **nie ma pierwiastka** $\sqrt{1 + g_x^2 + g_y^2}$!

> [!tip]- Po ludzku (intuicja)
> Wyobraź sobie siatkę (powierzchnię $\Sigma$) zanurzoną w płynącej cieczy o polu prędkości $F$: całka zorientowana zlicza **netto ilość cieczy przepływającej przez siatkę** w wybraną stronę (wskazywaną przez wektor normalny $\vec{n}$). Przepływ styczny do siatki nic nie wnosi ($\langle F, \vec{n} \rangle = 0$), a przepływ w odwrotną stronę odejmuje się ze znakiem minus.

> [!tip]- Kiedy liczyć z definicji, a kiedy użyć twierdzenia Gaussa-Ostrogradskiego?
> - Jeśli powierzchnia $\Sigma$ jest **otwarta** (np. sama czasza paraboloidy bez wieczka) — licz bezpośrednio z wzoru redukcyjnego **albo** domknij powierzchnię prostym płaskim „wieczkiem” $\Sigma_0$, użyj [[Twierdzenie - Gaussa-Ostrogradskiego|twierdzenia Gaussa-Ostrogradskiego]] do bryły zamkniętej i odejmij strumień przez wieczko $\Sigma_0$.
> - Jeśli powierzchnia $\Sigma$ jest **zamknięta** (brzeg bryły $V$) — niemal zawsze najszybsze jest twierdzenie Gaussa-Ostrogradskiego!

> [!example]- Strumień pola $F(x, y, z) = (x, y, z)$ przez czaszę paraboloidy $z = 4 - x^2 - y^2$, $z \geqslant 0$ (orientacja w górę)
> 1. Płat jako wykres $g(x, y) = 4 - x^2 - y^2$ nad kołem $D = \{x^2 + y^2 \leqslant 4\}$.
> 2. Pochodne cząstkowe: $g_x = -2x$, $g_y = -2y$. Ponieważ orientacja jest **w górę**, bierzemy wektor normalny $(-g_x, -g_y, 1) = (2x, 2y, 1)$.
> 3. Iloczyn skalarny na powierzchni ($z = 4 - x^2 - y^2$):
>    $$\langle F, (-g_x, -g_y, 1) \rangle = x(2x) + y(2y) + (4 - x^2 - y^2)\cdot 1 = 4 + x^2 + y^2$$
> 4. Całka podwójna we współrzędnych biegunowych ($r \in [0, 2]$, $\alpha \in [0, 2\pi]$):
>    $$\iint_\Sigma \langle F, \vec{n} \rangle \, dS = \int_0^{2\pi} \left( \int_0^2 (4 + r^2) r \, dr \right) d\alpha = 2\pi \left[ 2r^2 + \frac{r^4}{4} \right]_0^2 = 2\pi(8 + 4) = \mathbf{24\pi}$$

---

← [[Definicja - Całka powierzchniowa niezorientowana|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Gaussa-Ostrogradskiego|Następna]] →
