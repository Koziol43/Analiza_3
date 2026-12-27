---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - twierdzenie_greena
  - calka_krzywoliniowa
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Definicja - Zbiór normalny i regularny]]"
  - "[[Twierdzenie - Stokesa]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Twierdzenie - Greena

> [!abstract] Twierdzenie Greena (związek całki krzywoliniowej z całką podwójną)
> Niech $D \subseteq \mathbb{R}^2$ będzie domkniętym, ograniczonym obszarem regularnym (np. normalnym względem obu osi), którego brzeg $\partial D$ składa się ze skończenie wielu krzywych kawałkami gładkich, zamkniętych i **zorientowanych dodatnio** względem $D$ (idąc wzdłuż $\partial D$, mamy obszar $D$ po swojej **lewej** stronie: brzeg zewnętrzny przeciwnie do wskazówek zegara, brzegi ewentualnych „dziur” zgodnie ze wskazówkami zegara).
>
> Jeżeli funkcje $P, Q: U \to \mathbb{R}$ są klasy $C^1(U)$ na pewnym otwartym otoczeniu $U \supseteq D$, to zachodzi równość:
> $$\oint_{\partial D^+} P \, dx + Q \, dy = \iint_D \left( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \right) dx \, dy$$

> [!info] Zastosowanie do obliczania pola powierzchni obszaru płaskiego $D$
> Wybierając funkcje $P, Q$ tak, aby $\dfrac{\partial Q}{\partial x} - \dfrac{\partial P}{\partial y} = 1$, otrzymujemy trzy równoważne wzory na pole $|D| = \iint_D 1 \, dx \, dy$ z użyciem samej całki po dodatnio zorientowanym brzegu $\partial D^+$:
> 1. $P = 0, \; Q = x$: $\qquad |D| = \displaystyle\oint_{\partial D^+} x \, dy$
> 2. $P = -y, \; Q = 0$: $\qquad |D| = -\displaystyle\oint_{\partial D^+} y \, dx$
> 3. $P = -\dfrac{y}{2}, \; Q = \dfrac{x}{2}$ *(najwygodniejszy symetryczny!)*: $\qquad |D| = \dfrac{1}{2}\displaystyle\oint_{\partial D^+} (x \, dy - y \, dx)$

> [!warning] Pułapki egzaminacyjne
> - **Krzywa musi być ZAMKNIĘTA:** twierdzenie Greena stosuje się wyłącznie do brzegu zamkniętego $\partial D$. Jeśli krzywa $L$ jest otwarta (od $A$ do $B$), możesz ją sztucznie domknąć prostym odcinkiem $K$ (np. wzdłuż osi $OX$), zastosować Greena do $L \cup K$, a na końcu odjąć całkę po $K$.
> - **Orientacja brzegu:** jeżeli w zadaniu brzeg $\partial D$ jest zorientowany **ujemnie** (zgodnie ze wskazówkami zegara), przed całką podwójną pojawia się znak **minus**: $\oint_{\partial D^-} = -\iint_D (Q_x - P_y) \, dx \, dy$.
> - **Osobliwości wewnątrz obszaru $D$:** funkcje $P, Q$ muszą być klasy $C^1$ w **całym** $D$ (również w jego wnętrzu!). Jeśli mianownik zeruje się w $(0, 0) \in D$ (jak w $F = \frac{(-y, x)}{x^2 + y^2}$), nie wolno bezmyślnie zastosować Greena do wnętrza — trzeba najpierw wyciąć małe kółko $B(0, \varepsilon)$ (powstaje obszar z dziurą o dwóch brzegach).

> [!tip]- Szkic dowodu twierdzenia Greena (dla obszaru normalnego względem obu osi)
> Rozbijamy tezę na dwie niezależne równości: $\oint_{\partial D^+} P \, dx = -\iint_D \frac{\partial P}{\partial y} \, dx \, dy$ oraz $\oint_{\partial D^+} Q \, dy = \iint_D \frac{\partial Q}{\partial x} \, dx \, dy$.
> Dla obszaru normalnego względem $OX$: $D = \{(x, y) : a \leqslant x \leqslant b, \; \varphi_1(x) \leqslant y \leqslant \varphi_2(x)\}$:
> $$\iint_D \frac{\partial P}{\partial y} \, dx \, dy = \int_a^b \left(\int_{\varphi_1(x)}^{\varphi_2(x)} \frac{\partial P}{\partial y} \, dy\right) dx = \int_a^b P(x, \varphi_2(x)) \, dx - \int_a^b P(x, \varphi_1(x)) \, dx$$
> Ponieważ po dolnym łuku $y = \varphi_1(x)$ idziemy od $a$ do $b$, po górnym $y = \varphi_2(x)$ od $b$ do $a$, a na odcinkach pionowych $dx = 0$, otrzymujemy dokładnie $-\oint_{\partial D^+} P \, dx$. Drugą równość dowodzi się analogicznie z normalności względem $OY$, a następnie obie sumuje.

> [!example]- Pole elipsy $\dfrac{x^2}{a^2} + \dfrac{y^2}{b^2} \leqslant 1$ za pomocą twierdzenia Greena
> Parametryzacja dodatnio zorientowanego brzegu elipsy: $\gamma(t) = (a\cos t, \, b\sin t)$, $t \in [0, 2\pi]$.
> Stąd $dx = -a\sin t \, dt$, $dy = b\cos t \, dt$, więc:
> $$x \, dy - y \, dx = (a\cos t)(b\cos t \, dt) - (b\sin t)(-a\sin t \, dt) = ab(\cos^2 t + \sin^2 t) \, dt = ab \, dt$$
> Ze wzoru symetrycznego:
> $$|D| = \frac{1}{2} \oint_{\partial D^+} (x \, dy - y \, dx) = \frac{1}{2} \int_0^{2\pi} ab \, dt = \mathbf{\pi a b}$$
