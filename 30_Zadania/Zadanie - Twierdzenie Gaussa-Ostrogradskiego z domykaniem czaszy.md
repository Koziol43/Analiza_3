---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - gaussa_ostrogradskiego
  - calka_powierzchniowa
  - strumien_pola
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Schemat - Obliczanie całek powierzchniowych]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Zadanie - Twierdzenie Gaussa-Ostrogradskiego z domykaniem czaszy

> [!abstract] Treść zadania (egzaminacyjne — zagadnienia 29 i 30)
> Obliczyć strumień pola wektorowego:
> $$F(x, y, z) = \big(x + yz^2, \;\; 2y - xz^2, \;\; z^2 + 3\big)$$
> przez **otwartą** czaszę paraboloidy $\Sigma : z = 4 - x^2 - y^2$ dla $z \geqslant 0$, zorientowaną na zewnątrz (wektor normalny skierowany w górę, $n_z > 0$).

> [!info] Technika domykania powierzchni „wieczkiem”
> - Czasza $\Sigma$ jest powierzchnią **otwartą** (brakuje dolnej podstawy na płaszczyźnie $z = 0$), więc nie wolno stosować twierdzenia Gaussa-Ostrogradskiego wprost do samej $\Sigma$.
> - Domykamy czaszę płaskim kołem $\Sigma_0 = \{x^2 + y^2 \leqslant 4, \; z = 0\}$ zorientowanym **w dół** ($\vec{n}_0 = (0, 0, -1)$ — na zewnątrz powstałej bryły $V$).
> - Wówczas $\partial V = \Sigma \cup \Sigma_0$ jest zamkniętą powierzchnią zorientowaną na zewnątrz i zachodzi:
>   $$\iint_{\Sigma} \langle F, \vec{n} \rangle\,dS = \iiint_{V} \operatorname{div} F\,dV - \iint_{\Sigma_0} \langle F, \vec{n}_0 \rangle\,dS$$

> [!warning] Najczęstsza pułapka przy domykaniu (znak strumienia przez wieczko!)
> Na dolnym wieczku $\Sigma_0$ wektor normalny skierowany **na zewnątrz bryły $V$** wskazuje **w dół**, czyli $\vec{n}_0 = (0, 0, -1)$!
> Dlatego na $\Sigma_0$ ($z = 0$) mamy $\langle F, \vec{n}_0 \rangle = -(0^2 + 3) = -3$, a po **odjęciu** tej całki odejmujemy liczbę ujemną (czyli dodajemy $+12\pi$)! Zawsze pilnuj obu minusów osobno.

> [!tip]- Wskazówka rachunkowa
> Dywergencja wynosi po prostu $\operatorname{div} F = 1 + 2 + 2z = 3 + 2z$ (wszystkie wyrazy z $yz^2$ i $-xz^2$ znikają!). Bryłę $V$ najwygodniej scałkować we współrzędnych walcowych: $\alpha \in [0, 2\pi]$, $r \in [0, 2]$, $z \in [0, 4 - r^2]$.

> [!example]- Pełne rozwiązanie krok po kroku
> **1. Obliczenie dywergencji pola $F \in C^\infty(\mathbb{R}^3)$:**
> $$\operatorname{div} F = \frac{\partial (x + yz^2)}{\partial x} + \frac{\partial (2y - xz^2)}{\partial y} + \frac{\partial (z^2 + 3)}{\partial z} = 1 + 2 + 2z = 3 + 2z$$
>
> **2. Całka potrójna po zamkniętej bryle $V = \{x^2 + y^2 \leqslant 4, \; 0 \leqslant z \leqslant 4 - x^2 - y^2\}$:**
> Przechodzimy na współrzędne walcowe ($\alpha \in [0, 2\pi]$, $r \in [0, 2]$, $z \in [0, 4 - r^2]$, jakobian $r$):
> $$\begin{aligned}
> \iiint_V (3 + 2z)\,dV &= \int_0^{2\pi} d\alpha \int_0^2 \left( \int_0^{4-r^2} (3 + 2z)\,dz \right) r\,dr \\
> &= 2\pi \int_0^2 \Big[3z + z^2\Big]_0^{4-r^2} r\,dr = 2\pi \int_0^2 \Big(3(4 - r^2) + (4 - r^2)^2\Big) r\,dr
> \end{aligned}$$
> Podstawiamy $u = 4 - r^2$, $du = -2r\,dr$ ($r = 0 \implies u = 4$, $r = 2 \implies u = 0$):
> $$\iiint_V (3 + 2z)\,dV = 2\pi \cdot \frac{1}{2} \int_0^4 (3u + u^2)\,du = \pi \left[\frac{3}{2}u^2 + \frac{1}{3}u^3\right]_0^4 = \pi\left(24 + \frac{64}{3}\right) = \frac{136\pi}{3}$$
>
> **3. Strumień przez wieczko domykające $\Sigma_0 = \{x^2 + y^2 \leqslant 4, \; z = 0\}$:**
> Wektor normalny zewnętrzny do bryły $V$ to $\vec{n}_0 = (0, 0, -1)$. Na płaszczyźnie $z = 0$ mamy $F(x, y, 0) = (x, 2y, 3)$, stąd:
> $$\langle F(x, y, 0), \; (0, 0, -1) \rangle = -3$$
> Ponieważ pole koła $\Sigma_0$ wynosi $\lvert \Sigma_0 \rvert = \pi \cdot 2^2 = 4\pi$:
> $$\iint_{\Sigma_0} \langle F, \vec{n}_0 \rangle\,dS = \iint_{\Sigma_0} (-3)\,dS = -3 \cdot 4\pi = -12\pi$$
>
> **4. Odjęcie strumienia przez wieczko:**
> $$\iint_{\Sigma} \langle F, \vec{n} \rangle\,dS = \frac{136\pi}{3} - (-12\pi) = \frac{136\pi + 36\pi}{3} = \mathbf{\frac{172\pi}{3}}$$

> [!success]- Odpowiedź końcowa
> $\displaystyle\iint_{\Sigma} \langle F, \vec{n} \rangle\,dS = \dfrac{172\pi}{3}$.

---

← [[Zadanie - Twierdzenie Stokesa na przecięciu walca i płaszczyzny|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zestawienie - Kontrprzykłady i ściągawka egzaminacyjna|Następna]] →
