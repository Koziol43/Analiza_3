---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - twierdzenie_greena
  - obszar_niejednospojny
  - calka_krzywoliniowa
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Twierdzenie - Greena]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Zadanie - Twierdzenie Greena z osobliwością (obszar z dziurą)

> [!abstract] Treść zadania (klasyk egzaminacyjny — zagadnienia 25 i 26)
> Obliczyć całkę krzywoliniową zorientowaną:
> $$I = \oint_L \frac{-y}{x^2 + y^2}\,dx + \frac{x}{x^2 + y^2}\,dy$$
> wzdłuż dodatnio zorientowanej elipsy $L : \dfrac{x^2}{9} + \dfrac{y^2}{4} = 1$.

> [!info] Kluczowy pomysł (wycięcie osobliwości)
> - Pole $F(x, y) = \left(\dfrac{-y}{x^2 + y^2}, \; \dfrac{x}{x^2 + y^2}\right)$ jest klasy $C^\infty$ w $\mathbb{R}^2 \setminus \{(0, 0)\}$ i spełnia $Q_x - P_y \equiv 0$ poza początkiem układu.
> - **Nie wolno** zastosować twierdzenia Greena do całego wnętrza elipsy, bo punkt osobliwy $(0, 0)$ leży wewnątrz $L$!
> - **Technika wycinania dziury:** wybieramy mały okrąg $K_\varepsilon : x^2 + y^2 = \varepsilon^2$ leżący w całości wewnątrz elipsy $L$ (np. $\varepsilon = 1$). W pierścieniu $D_\varepsilon$ pomiędzy $L$ i $K_\varepsilon$ pole $F$ jest już gładkie, więc twierdzenie Greena stosujemy do **obszaru z dziurą $D_\varepsilon$**!

> [!warning] Najczęstszy błąd egzaminacyjny (wynik $0$ zamiast $2\pi$!)
> Studenci często liczą bezmyślnie $Q_x - P_y = 0$ i piszą od razu „z tw. Greena $I = \iint_D 0\,dx\,dy = 0$” — to **błąd krytyczny**, bo funkcje $P, Q$ nie są nawet określone w punkcie $(0, 0) \in D$!

> [!tip]- Wskazówka do orientacji brzegów obszaru z dziurą $D_\varepsilon$
> Brzeg $\partial D_\varepsilon^+$ składa się z dwóch krzywych:
> - zewnętrznej elipsy $L$ zorientowanej **przeciwnie** do wskazówek zegara ($+L$),
> - wewnętrznego okręgu $K_\varepsilon$ zorientowanego **zgodnie** ze wskazówkami zegara ($-K_\varepsilon$, bo obszar $D_\varepsilon$ musi być po lewej stronie!).
> Stąd $\oint_{+L} + \oint_{-K_\varepsilon} = \iint_{D_\varepsilon} 0\,dx\,dy = 0 \implies \oint_{+L} = \oint_{+K_\varepsilon}$!

> [!example]- Pełne rozwiązanie krok po kroku
> **1. Sprawdzenie $Q_x - P_y$ w $U = \mathbb{R}^2 \setminus \{(0, 0)\}$:**
> $$\frac{\partial P}{\partial y} = \frac{-1\cdot(x^2 + y^2) - (-y)\cdot 2y}{(x^2 + y^2)^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2}, \qquad \frac{\partial Q}{\partial x} = \frac{1\cdot(x^2 + y^2) - x\cdot 2x}{(x^2 + y^2)^2} = \frac{y^2 - x^2}{(x^2 + y^2)^2}$$
> Zatem $\dfrac{\partial Q}{\partial x} - \dfrac{\partial P}{\partial y} = 0$ w każdym punkcie $(x, y) \neq (0, 0)$.
>
> **2. Zastosowanie Twierdzenia Greena do obszaru z dziurą $D_1$:**
> Wycinamy z wnętrza elipsy koło jednostkowe $x^2 + y^2 < 1$ (okrąg $K_1 : x^2 + y^2 = 1$ mieści się wewnątrz elipsy o półosiach $3$ i $2$). Na domkniętym obszarze $D_1$ między $K_1$ i $L$ pole $F$ jest klasy $C^1$, więc:
> $$\oint_{L} \langle F, d\gamma \rangle + \oint_{-K_1} \langle F, d\gamma \rangle = \iint_{D_1} \left(\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}\right) dx\,dy = \iint_{D_1} 0\,dx\,dy = 0$$
> Ponieważ $\oint_{-K_1} = -\oint_{K_1}$, otrzymujemy:
> $$\oint_{L} \langle F, d\gamma \rangle = \oint_{K_1} \langle F, d\gamma \rangle$$
>
> **3. Obliczenie całki po okręgu jednostkowym $K_1$ (zorientowanym dodatnio):**
> Parametryzacja $K_1$: $\gamma(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$, $dx = -\sin t\,dt$, $dy = \cos t\,dt$, $x^2 + y^2 = 1$:
> $$I = \int_0^{2\pi} \frac{(-\sin t)(-\sin t) + (\cos t)(\cos t)}{1}\,dt = \int_0^{2\pi} (\sin^2 t + \cos^2 t)\,dt = \int_0^{2\pi} 1\,dt = \mathbf{2\pi}$$

> [!success]- Odpowiedź końcowa
> $I = 2\pi$ *(ten sam wynik $2\pi$ otrzymuje się dla dowolnej dodatnio zorientowanej krzywej zamkniętej otaczającej punkt $(0, 0)$ dokładnie raz)*.

---

← [[Zadanie - Całka krzywoliniowa i potencjał pola zachowawczego|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Twierdzenie Stokesa na przecięciu walca i płaszczyzny|Następna]] →
