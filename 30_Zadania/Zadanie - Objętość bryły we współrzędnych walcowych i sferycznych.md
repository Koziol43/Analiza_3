---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - wspolrzedne_walcowe
  - wspolrzedne_sferyczne
  - objetosc
  - lista3
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - O zamianie zmiennych w całce wielokrotnej]]"
  - "[[Definicja - Miara Jordana i zastosowania geometryczne całek]]"
  - "[[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne]]"
  - "[[Listy zadań]]"
---
# Zadanie - Objętość bryły we współrzędnych walcowych i sferycznych

> [!abstract] Treść zadania (Lista 3, zad. 7c — bryła Vivianiego)
> Obliczyć objętość obszaru $V \subset \mathbb{R}^3$ wyciętego powierzchnią walca $x^2 + y^2 = Ry$ z kuli danej nierównością $x^2 + y^2 + z^2 \leqslant R^2$ ($R > 0$).

> [!info] Geometria bryły i wybór układu współrzędnych
> - **Rzut $D_{xy}$ na płaszczyznę $OXY$:** równanie walca $x^2 + y^2 \leqslant Ry \iff x^2 + \left(y - \frac{R}{2}\right)^2 \leqslant \left(\frac{R}{2}\right)^2$ opisuje koło o środku $\left(0, \frac{R}{2}\right)$ i promieniu $\frac{R}{2}$ styczne do osi $OX$ w $(0, 0)$ (leży w górnej półpłaszczyźnie $y \geqslant 0$).
> - **Ograniczenia w pionie ($z$):** kula daje $-\sqrt{R^2 - x^2 - y^2} \leqslant z \leqslant \sqrt{R^2 - x^2 - y^2}$ (bryła jest symetryczna względem płaszczyzn $z = 0$ oraz $x = 0$).
> - **Najwygodniejszy układ:** **współrzędne walcowe** $(r, \alpha, z)$ z biegunem w $(0, 0)$ (bo wtedy granice dla $z$ to po prostu $\pm\sqrt{R^2 - r^2}$, a równanie walca ma banalną postać $r = R\sin\alpha$!).

> [!warning] Kluczowa pułapka egzaminacyjna (znak $\cos\alpha$ w II ćwiartce!)
> Koło $r \leqslant R\sin\alpha$ leży dla $\alpha \in [0, \pi]$. Przy liczeniu pierwiastka $\sqrt{1 - \sin^2\alpha} = \lvert \cos\alpha \rvert$ na całym $[0, \pi]$ cosinus zmienia znak w $\alpha = \frac{\pi}{2}$!
> **Rozwiązanie bezpieczne:** skorzystaj z symetrii względem płaszczyzny $x = 0$ (i $z = 0$), policz całkę tylko dla **I oktantu** ($\alpha \in \left[0, \frac{\pi}{2}\right]$, $z \geqslant 0$, gdzie $\cos\alpha \geqslant 0$) i pomnóż wynik przez **$4$**!

> [!tip]- Wskazówka rachunkowa
> Po podstawieniu $z \in [0, \sqrt{R^2 - r^2}]$ i wykorzystaniu symetrii ($4\times$):
> $$V = 4 \int_0^{\pi/2} \left( \int_0^{R\sin\alpha} r\sqrt{R^2 - r^2} \, dr \right) d\alpha$$
> Wewnętrzna całka daje w jednej linijce $\left[-\frac{1}{3}(R^2 - r^2)^{3/2}\right]_0^{R\sin\alpha} = \frac{R^3}{3}(1 - \cos^3\alpha)$.

> [!example]- Pełne rozwiązanie krok po kroku
> **1. Opis bryły w I oktancie ($x \geqslant 0, \; y \geqslant 0, \; z \geqslant 0$) we współrzędnych walcowych:**
> Podstawiamy $x = r\cos\alpha$, $y = r\sin\alpha$, $z = z$ (jakobian $r$):
> - warunek walca: $r^2 \leqslant R r\sin\alpha \implies 0 \leqslant r \leqslant R\sin\alpha$,
> - zakres kąta w I ćwiartce: $\alpha \in \left[0, \dfrac{\pi}{2}\right]$ (tu $\sin\alpha \geqslant 0$ i $\cos\alpha \geqslant 0$),
> - warunek górnej półkuli: $0 \leqslant z \leqslant \sqrt{R^2 - r^2}$.
>
> Z symetrii względem płaszczyzn $OYZ$ ($x \mapsto -x$) i $OXY$ ($z \mapsto -z$) cała objętość wynosi $4$ objętości części w I oktancie:
> $$V = 4 \int_0^{\pi/2} \left( \int_0^{R\sin\alpha} \left( \int_0^{\sqrt{R^2 - r^2}} r \, dz \right) dr \right) d\alpha = 4 \int_0^{\pi/2} \left( \int_0^{R\sin\alpha} r\sqrt{R^2 - r^2} \, dr \right) d\alpha$$
>
> **2. Całka po promieniu $r$** (podstawienie $u = R^2 - r^2$, $du = -2r\,dr$):
> $$\int_0^{R\sin\alpha} r\sqrt{R^2 - r^2}\,dr = \left[ -\frac{1}{3}(R^2 - r^2)^{3/2} \right]_0^{R\sin\alpha} = \frac{1}{3}\Big( R^3 - (R^2\cos^2\alpha)^{3/2} \Big) = \frac{R^3}{3}(1 - \cos^3\alpha)$$
> *(Ponieważ $\alpha \in \left[0, \frac{\pi}{2}\right]$, mamy $\cos\alpha \geqslant 0$, więc $(\cos^2\alpha)^{3/2} = \cos^3\alpha$ bez wartości bezwzględnej!)*
>
> **3. Całka po kącie $\alpha$** ($\int_0^{\pi/2} \cos^3\alpha\,d\alpha = \int_0^{\pi/2} (1 - \sin^2\alpha)\cos\alpha\,d\alpha = \left[\sin\alpha - \frac{\sin^3\alpha}{3}\right]_0^{\pi/2} = 1 - \frac{1}{3} = \frac{2}{3}$):
> $$V = \frac{4R^3}{3} \int_0^{\pi/2} (1 - \cos^3\alpha)\,d\alpha = \frac{4R^3}{3}\left( \frac{\pi}{2} - \frac{2}{3} \right) = \mathbf{\frac{2R^3}{9}(3\pi - 4)}$$

> [!success]- Odpowiedź końcowa
> $$V = \frac{2R^3}{9}(3\pi - 4) = \left(\frac{2\pi}{3} - \frac{8}{9}\right)R^3$$

---

← [[Zadanie - Zmiana kolejności całkowania i obszar regularny|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Całka krzywoliniowa pierwszego rodzaju|Następna]] →
