---
typ: definicja
tags:
  - analiza3
  - zestawienie
  - wykresy
  - powierzchnie
  - bryly
  - geometria
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Poziomica wykresu]]"
  - "[[Schemat - Szkicowanie wykresów na podstawie poziomic]]"
  - "[[Schemat - Parametryzacja krzywych]]"
  - "[[Schemat - Określanie cech topologicznych zbiorów]]"
---
# Zestawienie - Popularne wykresy, powierzchnie i bryły

> [!info] Szybka ściągawka rozpoznawania (na pierwszy rzut oka)
> - **Brak jednej ze zmiennych w równaniu w $\mathbb{R}^3$** (np. $y^2 + z^2 = 9$ lub $x^2 + y^2 < 4$) $\implies$ **walec** rozciągnięty wzdłuż osi brakującej zmiennej.
> - **Same pierwsze potęgi** ($Ax + By + Cz = D$) $\implies$ **płaszczyzna** (wektor normalny $\vec{n} = [A, B, C]$).
> - **$z$ w 1. potędze, a $x^2, y^2$ w 2. potędze:** ten sam znak przy $x^2, y^2$ $\implies$ **paraboloida eliptyczna** („miska”); różne znaki $\implies$ **paraboloida hiperboliczna** („siodło”).
> - **$z = \pm\sqrt{x^2 + y^2}$** (czyli $z^2 = x^2 + y^2$) $\implies$ **stożek** (górna powłoka dla $+$, dolna dla $-$).
> - **$x^2, y^2, z^2$ z plusem równe stałej dodatniej** $\implies$ **sfera** (równe współczynniki) lub **elipsoida** (różne współczynniki).
> - **Same moduły** $|x| + |y| = R$ lub $|x| + |y| + |z| = R$ $\implies$ **romb** (2D) lub **ośmiościan** (3D).

## 1. Powierzchnie w $\mathbb{R}^3$ (Lista 1, zad. 3 i inne)

| Nazwa powierzchni | Wzór ogólny i z list | Poziomice ($z = c$) i kształt |
| :--- | :--- | :--- |
| **Paraboloida eliptyczna<br/>(obrotowa)** | $z = \dfrac{x^2}{a^2} + \dfrac{y^2}{b^2}$<br/>*L1, zad. 3a:* $z = x^2 + y^2$ | Okręgi $x^2 + y^2 = c$ ($c > 0$),<br/>punkt $(0,0)$ dla $c = 0$.<br/>Ramiona w górę, wierzchołek $(0,0,0)$. |
| **Odwrócona paraboloida<br/>obrotowa** | $z = z_0 - \left(\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2}\right)$<br/>*L1, zad. 3b:* $z = 2 - x^2 - y^2$ | Okręgi $x^2 + y^2 = 2 - c$ ($c < 2$),<br/>punkt $(0,0)$ dla $c = 2$.<br/>Ramiona w dół, wierzchołek $(0,0,2)$. |
| **Płaszczyzna ukośna** | $Ax + By + Cz = D$<br/>*L1, zad. 3c:* $z = x + y - 1$<br/>*L2, zad. 12:* $3x + 2y + z = 6$ | Rodzina prostych równoległych<br/>(np. $y = -x + 1 + c$ dla $c \in \mathbb{R}$). |
| **Powierzchnia dzwonowata** | $z = \dfrac{1}{1 + r^2}$<br/>*L1, zad. 3d:* $z = \dfrac{1}{1 + x^2 + y^2}$ | Okręgi $x^2 + y^2 = \frac{1-c}{c}$ ($0 < c < 1$).<br/>Leży nad $OXY$, maksimum w $(0,0,1)$,<br/>opada asymptotycznie do $z = 0$. |
| **Walec kołowy<br/>(lub połowa walca)** | $y^2 + z^2 = R^2$ *(oś $OX$)*<br/>*L1, zad. 3e:* $z = -\sqrt{9 - y^2}$<br/>*L1, zad. 8h:* $x^2 + y^2 < 4$ | Dla zad. 3e: proste równoległe do $OX$<br/>$y = \pm\sqrt{9 - c^2}$ ($c \in [-3, 0]$).<br/>„Rynna” pod płaszczyzną $OXY$. |
| **Paraboloida hiperboliczna<br/>(siodło)** | $z = \dfrac{x^2}{a^2} - \dfrac{y^2}{b^2}$<br/>*L1, zad. 3f:* $z = x^2 - y^2$ | Dwie proste $y = \pm x$ dla $c = 0$<br/>(asymptoty) oraz hiperbole<br/>$x^2 - y^2 = c$ dla $c \neq 0$. |
| **Stożek kołowy<br/>(powłoka stożka)** | $z^2 = \dfrac{x^2}{a^2} + \dfrac{y^2}{b^2}$<br/>*L1, zad. 3g:* $z = -\sqrt{x^2 + y^2}$<br/>*L2, zad. 1b:* $z = \sqrt{x^2 + y^2}$ | Okręgi $x^2 + y^2 = c^2$ ($c \leqslant 0$ dla<br/>dolnej powłoki). Ostre załamanie<br/>(„szpic”) w punkcie $(0, 0, 0)$. |
| **Sfera i elipsoida** | $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} + \dfrac{z^2}{c^2} = 1$<br/>*L2, zad. 13d:* $x^2 + y^2 + 4z^2 = 4$ | W zad. 13d: półosie $a=2, b=2, c=1$.<br/>Wyrażenie $x^2 + y^2 + z^2$ to kwadrat<br/>odległości od $(0, 0, 0)$. |

> [!tip]- Wskazówki do szybkiego szkicowania w 3D (płaszczyzna, dzwon, siodło)
> - **Płaszczyzna ($Ax + By + Cz = D$):** wyznacz 3 punkty przecięcia z osiami układu (zerując po dwie współrzędne) i połącz je w trójkąt.
> - **Powierzchnia dzwonowata:** zaznacz wierzchołek $(0, 0, 1)$, poprowadź w dół dwa symetryczne profile w kształcie dzwonu zbliżające się do osi $x, y$ (nie schodzą poniżej $OXY$) i dorysuj poziomą elipsę przekroju na wysokości $z = \frac{1}{2}$.
> - **Siodło ($z = x^2 - y^2$):** narysuj najpierw dwie główne parabole w wierzchołku $(0, 0, 0)$ — wzdłuż osi $x$ skierowaną w górę ($z = x^2$) oraz wzdłuż osi $y$ skierowaną w dół ($z = -y^2$).

## 2. Krzywe, obszary 2D i bryły 3D

| Obiekt | Wzór / parametryzacja | Przykłady z list |
| :--- | :--- | :--- |
| **Okrąg i pierścień (2D)** | $x^2 + y^2 = R^2$<br/>$r^2 \leqslant x^2 + y^2 \leqslant R^2$ | $x^2 + y^2 = 1$ *(L1, zad. 5b)*<br/>$1 \leqslant x^2 + y^2 \leqslant 4$ *(L1, zad. 8b)*<br/>$x^2 + y^2 = 4, \; 8$ *(L2, zad. 13b–c)* |
| **Okrąg przesunięty (2D)** | $(x - x_0)^2 + (y - y_0)^2 = R^2$ | $2x \leqslant x^2 + y^2 \leqslant 4x$ *(L1, zad. 8d)*<br/>$\iff (x-1)^2 + y^2 \geqslant 1 \land (x-2)^2 + y^2 \leqslant 4$ |
| **Parabola i odcinek (2D)** | $y = ax^2 + bx + c$<br/>$r(t) = A + t(B - A), \; t \in [0, 1]$ | $y = 1 - x^2$ *(L1, zad. 5c)*<br/>$r(t) = (2 - 3t, -4t)$ *(L1, zad. 4a)* |
| **Romb (2D) i ośmiościan (3D)** | $\lvert x \rvert + \lvert y \rvert \leqslant R$<br/>$\lvert x \rvert + \lvert y \rvert + \lvert z \rvert = R$ | $\lvert x \rvert + \lvert y \rvert \leqslant 4$ *(L2, zad. 9c)*<br/>$\lvert x \rvert + \lvert y \rvert + \lvert z \rvert = 2$ *(L1, zad. 8g)* |
| **Linia śrubowa i kostka (3D)** | $r(t) = (R\cos t, R\sin t, at)$<br/>$[a_1, b_1] \times [a_2, b_2] \times [a_3, b_3]$ | $r(t) = (\cos t, \sin t, t)$ *(L1, zad. 4d)*<br/>$[0, 1]^3$ *(L1, zad. 8e)* |

> [!warning]- Najczęstsze pomyłki przy rozpoznawaniu i rysowaniu
> - **Znak przy pierwiastku:** równanie $z = -\sqrt{x^2 + y^2}$ opisuje wyłącznie **dolną** powłokę stożka ($z \leqslant 0$), a nie cały podwójny stożek $z^2 = x^2 + y^2$.
> - **Zwijanie do kwadratu:** w nierówności $2x \leqslant x^2 + y^2 \leqslant 4x$ przenieś $2x$ i $4x$ na stronę z $x^2$ i uzupełnij do pełnych kwadratów — dostaniesz dwa okręgi styczne w $(0, 0)$ o środkach $(1, 0)$ i $(2, 0)$.

> [!example]- Szybkie rozpoznanie przecięcia dwóch powierzchni w $\mathbb{R}^3$ (Lista 3, zad. 7b)
> Bryła ograniczona powierzchniami $z = 1 - x^2 - y^2$ (odwrócona paraboloida obrotowa z wierzchołkiem $(0, 0, 1)$) oraz płaszczyzną $z = 1 - y$:
> - Przyrównujemy wysokości: $1 - x^2 - y^2 = 1 - y \iff x^2 + y^2 - y = 0 \iff x^2 + \left(y - \frac{1}{2}\right)^2 = \frac{1}{4}$.
> - Rzutem przecięcia na płaszczyznę $OXY$ jest koło o środku $\left(0, \frac{1}{2}\right)$ i promieniu $R = \frac{1}{2}$, a paraboloida leży nad płaszczyzną w jego wnętrzu.

---

← [[Definicja - Poziomica wykresu|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Granica funkcji w sensie Heinego|Następna]] →
