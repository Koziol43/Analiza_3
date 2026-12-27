---
typ: definicja
tags:
  - analiza3
  - definicja
  - ekstrema_globalne
  - twierdzenie_weierstrassa
  - optymalizacja
aliases:
  - "Twierdzenie Weierstrassa"
  - "Ekstrema globalne"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
  - "[[Definicja - Ekstremum lokalne]]"
  - "[[Schemat - Wyznaczanie wartości najmniejszej i największej na obszarze domkniętym]]"
---
# Definicja - Wartość najmniejsza i największa funkcji na zbiorze

> [!abstract] Ekstrema globalne (kresy osiągane) i Twierdzenie Weierstrassa
> Niech $D \subseteq \mathbb{R}^N$ oraz $f: D \to \mathbb{R}$. Mówimy, że funkcja $f$ osiąga na zbiorze $D$:
> - **wartość największą (maksimum globalne)** $M = f(x_{\max})$ w punkcie $x_{\max} \in D$, jeżeli:
>   $$\forall x \in D : f(x) \leqslant f(x_{\max})$$
> - **wartość najmniejszą (minimum globalne)** $m = f(x_{\min})$ w punkcie $x_{\min} \in D$, jeżeli:
>   $$\forall x \in D : f(x) \geqslant f(x_{\min})$$
>
> **Twierdzenie Weierstrassa (o osiąganiu kresów):**
> Jeżeli zbiór $D \subseteq \mathbb{R}^N$ jest **zwarty** (tzn. **domknięty i ograniczony** oraz niepusty), a funkcja $f: D \to \mathbb{R}$ jest **ciągła** na $D$, to $f$ jest ograniczona na $D$ oraz **osiąga na nim swoją wartość najmniejszą i wartość największą**:
> $$\exists x_{\min}, x_{\max} \in D \; \forall x \in D : f(x_{\min}) \leqslant f(x) \leqslant f(x_{\max})$$

> [!info] Wniosek praktyczny (gdzie mogą leżeć ekstrema globalne?)
> Gdy $D \subset \mathbb{R}^N$ jest zwarty, a $f$ jest różniczkowalna we wnętrzu $\operatorname{int} D$, wartość najmniejsza i największa mogą być osiągnięte wyłącznie w:
> 1. **punktach stacjonarnych** wewnątrz zbioru ($x \in \operatorname{int} D$, $\nabla f(x) = \vec{0}$),
> 2. **punktach brzegu** $\partial D$ (wewnątrz gładkich ścian/krawędzi oraz w **wierzchołkach**).

> [!warning] Pułapki kolokwialne
> - **Nie licz macierzy Hessa dla kandydatów z wnętrza $\operatorname{int} D$:** przy szukaniu wartości najmniejszej i największej na zbiorze zwartym wystarczy zebrać **wszystkich** kandydatów (z wnętrza, z wnętrza krawędzi i z wierzchołków), policzyć wartość $f$ w każdym z nich i wybrać najmniejszą oraz największą liczbę.
> - **Odrzucaj punkty spoza $\operatorname{int} D$:** jeśli z układu $\nabla f = \vec{0}$ wyjdzie punkt leżący poza badanym obszarem $D$, nie wpisuj go na listę kandydatów!
> - **Dziedzina otwarta lub nieograniczona:** twierdzenie Weierstrassa nie działa wprost na zbiorach otwartych (np. zad. 11 i 14) ani nieograniczonych (zad. 12) — tam trzeba domknąć zbiór i zbadać zachowanie funkcji na brzegu lub w nieskończoności.

> [!tip]- Po ludzku (intuicja)
> Twierdzenie Weierstrassa to gwarancja istnienia szczytu i doliny: jeśli chodzisz po zamkniętym, skończonym kawałku terenu (zbiór zwarty) bez przepaści i skoków wysokości (funkcja ciągła), to na pewno istnieje punkt najwyższy i najniższy — może on leżeć albo na pagórku w środku (gdzie gradient znika), albo dokładnie na ogrodzeniu (brzegu) terenu.

> [!tip]- Trik egzaminacyjny z Twierdzenia Weierstrassa (zad. 11, 13d, 14)
> Jeśli zbiór $D$ jest **zwarty** (np. elipsoida w zad. 13d lub domknięty trójkąt w zad. 11 i 14), a z równań różniczkowych dostajesz skończoną listę kandydatów (np. $2$ punkty na elipsoidzie w zad. 13d albo $1$ punkt wewnątrz trójkąta przy zerowaniu się funkcji na całym brzegu w zad. 11 i 14), **twierdzenie Weierstrassa gwarantuje**, że ekstremum globalne istnieje — więc nie musisz już badać żadnych drugich pochodnych ani macierzy obrzeżonej!

> [!example]- Lista 2, zad. 9b – Kresy funkcji $f(x, y) = (4x - x^2)\cos y$ na prostokącie $[1, 3] \times \left[-\frac{\pi}{4}, \frac{\pi}{4}\right]$
> Zbiór $D$ jest zwarty, a $f$ ciągła, więc z Twierdzenia Weierstrassa osiąga na $D$ minimum i maksimum globalne:
> - **Wnętrze $\operatorname{int} D$:** $f_x = (4 - 2x)\cos y = 0 \implies x = 2$; $f_y = -(4x - x^2)\sin y = 0 \implies y = 0$. Punkt $P_0(2, 0) \in \operatorname{int} D$ daje $f(2, 0) = \mathbf{4}$.
> - **Brzeg i wierzchołki:** ponieważ $4x - x^2 = 4 - (x - 2)^2 \in [3, 4]$ (minimum równe $3$ na $x \in \{1, 3\}$) oraz $\cos y \in \left[\frac{\sqrt{2}}{2}, 1\right]$ (minimum równe $\frac{\sqrt{2}}{2}$ na $y = \pm\frac{\pi}{4}$), najmniejszą wartość przyjmują cztery wierzchołki: $f\left(1, \pm\frac{\pi}{4}\right) = f\left(3, \pm\frac{\pi}{4}\right) = \mathbf{\dfrac{3\sqrt{2}}{2}}$.
> - **Wynik:** $f_{\max} = 4$ w $(2, 0)$ oraz $f_{\min} = \dfrac{3\sqrt{2}}{2}$ w czterech wierzchołkach prostokąta.

---

← [[Definicja - Ekstremum warunkowe|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Znajdowanie ekstremów lokalnych funkcji|Następna]] →
