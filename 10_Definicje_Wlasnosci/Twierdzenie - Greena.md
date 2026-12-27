---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - twierdzenie_greena
  - calka_krzywoliniowa
  - analiza_wektorowa
aliases:
  - "Green"
  - "Pole obszaru z tw. Greena"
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

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-grn" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#22c55e"/>
    </marker>
    <marker id="arr-grn-h" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#ef4444"/>
    </marker>
  </defs>
  <path d="M 65 45 C 120 12, 250 14, 290 68 C 325 115, 255 158, 165 154 C 85 150, 32 100, 65 45 Z" fill="#4ea8de" fill-opacity="0.2" stroke="#22c55e" stroke-width="2.4"/>
  <path d="M 192 24 L 166 24" fill="none" stroke="#22c55e" stroke-width="2.6" marker-end="url(#arr-grn)"/>
  <path d="M 162 154 L 194 154" fill="none" stroke="#22c55e" stroke-width="2.6" marker-end="url(#arr-grn)"/>
  <circle cx="178" cy="88" r="28" fill="none" stroke="#ef4444" stroke-width="2.2" stroke-dasharray="4,2"/>
  <path d="M 168 60 L 188 60" fill="none" stroke="#ef4444" stroke-width="2.4" marker-end="url(#arr-grn-h)"/>
  <text x="90" y="92" fill="#4ea8de" font-size="16" font-weight="bold">D</text>
  <text x="160" y="92" fill="#ef4444" font-size="10">dziura</text>
  <text x="202" y="26" fill="#22c55e" font-size="11" font-weight="bold">brzeg zewn. (CCW)</text>
  <text x="212" y="74" fill="#ef4444" font-size="10" font-weight="bold">brzeg wewn. (CW)</text>
  <text x="180" y="171" text-anchor="middle" fill="currentColor" font-size="10.5">Orientacja dodatnia ∂D⁺: obszar D zawsze po LEWEJ stronie</text>
</svg>

> [!info] Zastosowanie do obliczania pola powierzchni obszaru płaskiego $D$
> Wybierając funkcje $P, Q$ tak, aby $\dfrac{\partial Q}{\partial x} - \dfrac{\partial P}{\partial y} = 1$, otrzymujemy trzy równoważne wzory na pole $|D| = \iint_D 1 \, dx \, dy$ z użyciem samej całki po dodatnio zorientowanym brzegu $\partial D^+$:
> 1. $P = 0, \; Q = x$: $\qquad |D| = \displaystyle\oint_{\partial D^+} x \, dy$
> 2. $P = -y, \; Q = 0$: $\qquad |D| = -\displaystyle\oint_{\partial D^+} y \, dx$
> 3. $P = -\dfrac{y}{2}, \; Q = \dfrac{x}{2}$ *(najwygodniejszy symetryczny!)*: $\qquad |D| = \dfrac{1}{2}\displaystyle\oint_{\partial D^+} (x \, dy - y \, dx)$

> [!warning] Pułapki egzaminacyjne
> - **Krzywa musi być ZAMKNIĘTA:** twierdzenie Greena stosuje się wyłącznie do brzegu zamkniętego $\partial D$. Jeśli krzywa $L$ jest otwarta (od $A$ do $B$), możesz ją sztucznie domknąć prostym odcinkiem $K$ (np. wzdłuż osi $OX$), zastosować Greena do $L \cup K$, a na końcu odjąć całkę po $K$.
> - **Orientacja brzegu:** jeżeli w zadaniu brzeg $\partial D$ jest zorientowany **ujemnie** (zgodnie ze wskazówkami zegara), przed całką podwójną pojawia się znak **minus**: $\oint_{\partial D^-} = -\iint_D (Q_x - P_y) \, dx \, dy$.
> - **Osobliwości wewnątrz obszaru $D$:** funkcje $P, Q$ muszą być klasy $C^1$ w **całym** $D$ (również w jego wnętrzu!). Jeśli mianownik zeruje się w $(0, 0) \in D$ (jak w $F = \frac{(-y, x)}{x^2 + y^2}$), nie wolno bezmyślnie zastosować Greena do wnętrza — trzeba najpierw wyciąć małe kółko $B(0, \varepsilon)$ (powstaje obszar z dziurą o dwóch brzegach).

> [!tip]- Po ludzku (intuicja)
> Twierdzenie Greena zamienia „spacer dookoła płotu” (całkę krzywoliniową po zamkniętym brzegu $\partial D$) na zsumowanie wszystkich małych wirów ($\frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y}$) wewnątrz całego podwórka $D$. Wewnętrzne krawędzie sąsiadujących kafelków znoszą się parami (bo biegną w przeciwnych kierunkach), więc na koniec zostaje dokładnie to, co dzieje się na zewnętrznym brzegu!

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

---

← [[Definicja - Pole wektorowe zachowawcze i potencjał|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Płat powierzchniowy, powierzchnia i orientacja|Następna]] →
