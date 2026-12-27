---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - twierdzenie_stokesa
  - rotacja
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - Stokesa]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
  - "[[Zadania - Analiza wektorowa (całki krzywoliniowe i powierzchniowe)]]"
---
# Zadanie - Twierdzenie Stokesa na przecięciu walca i płaszczyzny

> [!abstract] Treść zadania (egzaminacyjne — zagadnienie 30)
> Obliczyć całkę krzywoliniową zorientowaną:
> $$I = \oint_L (y + z)\,dx + (z + x)\,dy + (x - y)\,dz$$
> gdzie $L$ jest elipsą powstałą z przecięcia walca $x^2 + y^2 = 4$ z płaszczyzną $x + y + z = 2$, zorientowaną przeciwnie do ruchu wskazówek zegara patrząc z dodatniej półosi $OZ$.

> [!info] Dlaczego Twierdzenie Stokesa jest tu idealne
> - Parametryzacja elipsy w 3D wymagałaby podstawienia $z = 2 - 2\cos t - 2\sin t$ i żmudnego mnożenia funkcji trygonometrycznych.
> - Rozpinając na krzywej $L$ płaski fragment płaszczyzny $\Sigma : z = 2 - x - y$ nad kołem $D = \{x^2 + y^2 \leqslant 4\}$, dostajemy **stały** wektor normalny i bardzo prostą całkę podwójną po kole!

> [!warning] Pułapki z orientacją i rotacją
> - **Zgodność orientacji (reguła prawej dłoni):** obieg $L$ przeciwnie do wskazówek zegara (patrząc z góry, z dodatniej półosi $OZ$) indukuje orientację płata $\Sigma$ **w górę** ($n_z > 0$). Dla wykresu $z = g(x, y)$ wektor $(-g_x, -g_y, 1)$ automatycznie wskazuje w górę ($+1 > 0$)!
> - **Uważaj na znaki w rotacji:** $R = x - y$, $Q = z + x$, $P = y + z$ — policz każdą z trzech składowych powoli, aby nie pomylić znaku.

> [!tip]- Wskazówka
> Dla $F = (y + z, \; z + x, \; x - y)$ rotacja jest **wektorem stałym**, więc iloczyn skalarny $\langle \operatorname{rot} F, \vec{N} \rangle$ jest jedną liczbą stałą — całka podwójna redukuje się do pomnożenia tej stałej przez pole koła $\lvert D \rvert = 4\pi$!

> [!example]- Pełne rozwiązanie krok po kroku
> **1. Wybór płata $\Sigma$ i jego orientacji:**
> Niech $\Sigma = \{(x, y, z) : x^2 + y^2 \leqslant 4, \; z = 2 - x - y\}$. Brzegiem płata $\Sigma$ jest dokładnie elipsa $L = \partial \Sigma$.
> Zapis jawny: $g(x, y) = 2 - x - y$ nad kołem $D = \{x^2 + y^2 \leqslant 4\}$ o polu $\lvert D \rvert = \pi \cdot 2^2 = 4\pi$.
> Zgodny wektor normalny (skierowany w górę, zgodnie z regułą prawej dłoni dla $L$):
> $$\vec{N} = (-g_x, \; -g_y, \; 1) = (1, \; 1, \; 1)$$
>
> **2. Obliczenie rotacji pola $F = (P, Q, R) = (y + z, \; z + x, \; x - y)$:**
> $$\operatorname{rot} F = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ \partial_x & \partial_y & \partial_z \\ y + z & z + x & x - y \end{vmatrix} = \big( (-1) - 1, \;\; 1 - 1, \;\; 1 - 1 \big) = (-2, \; 0, \; 0)$$
>
> **3. Zastosowanie Twierdzenia Stokesa** ($F \in C^\infty(\mathbb{R}^3)$):
> $$I = \oint_{\partial\Sigma} \langle F, d\gamma \rangle = \iint_{\Sigma} \langle \operatorname{rot} F, \vec{n} \rangle\,dS = \iint_{D} \langle \operatorname{rot} F, \vec{N} \rangle\,dx\,dy$$
> Liczymy iloczyn skalarny:
> $$\langle (-2, 0, 0), \; (1, 1, 1) \rangle = -2\cdot 1 + 0\cdot 1 + 0\cdot 1 = -2$$
> Stąd:
> $$I = \iint_{D} (-2)\,dx\,dy = -2 \cdot \lvert D \rvert = -2 \cdot 4\pi = \mathbf{-8\pi}$$

> [!success]- Odpowiedź końcowa
> $I = -8\pi$.

---

← [[Zadanie - Twierdzenie Greena z osobliwością (obszar z dziurą)|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Twierdzenie Gaussa-Ostrogradskiego z domykaniem czaszy|Następna]] →
