---
typ: definicja
tags:
  - analiza3
  - zestawienie
  - kontrprzyklady
  - sciagawka
  - egzamin
aliases:
  - Kontrprzykłady egzaminacyjne
  - Ściągawka Analiza 3
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Zagadnienia na egzamin - Analiza Matematyczna 3 (2027)]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Twierdzenie - Schwarza o pochodnych mieszanych]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Twierdzenie - O zamianie zmiennych w całce wielokrotnej]]"
---
# Zestawienie - Kontrprzykłady i ściągawka egzaminacyjna

> [!abstract] Jak używać tej notatki przed egzaminem
> Jedna strona zbierająca **wszystkie klasyczne kontrprzykłady egzaminacyjne** (częste pytania z teorii: „czy implikacja odwrotna zachodzi? podaj kontrprzykład”) oraz skondensowaną **ściągawkę wzorów** (jakobiany, elementy $ds / dS$, wielkie twierdzenia analizy wektorowej).

---

## 1. Klasyczne kontrprzykłady (pytania pułapki)

| Fałszywa implikacja | Kontrprzykład | Dlaczego obala tezę |
| :--- | :--- | :--- |
| **Ciągłość po współrzędnych $\implies$ ciągłość w $\mathbb{R}^2$** | $f(x, y) = \dfrac{xy}{x^2 + y^2}$ ($f(0,0)=0$) | Na osiach $x = 0$ i $y = 0$ funkcja jest tożsamościowo $0$, ale wzdłuż $y = x$ dąży do $\frac{1}{2} \neq 0$. |
| **Istnieją wszystkie pochodne kierunkowe $\implies$ ciągłość / różniczkowalność** | $f(x, y) = \dfrac{x^2 y}{x^4 + y^2}$ ($f(0,0)=0$) | Wzdłuż każdej prostej $y = kx$ dąży do $0$ i ma pochodne kierunkowe, lecz po paraboli $y = x^2$ wynosi $\frac{1}{2}$ (nieciągła!). |
| **Funkcja ciągła $\implies$ istnieją pochodne cząstkowe** | $f(x, y) = \sqrt{x^2 + y^2}$ w $(0, 0)$ | Stożek jest ciągły w $(0, 0)$, lecz przekrój $y = 0$ daje $\lvert x \rvert$ — brak pochodnej w $0$. |
| **Istnieją pochodne mieszane $\implies f_{xy} = f_{yx}$** | Funkcja Peano: $xy\dfrac{x^2 - y^2}{x^2 + y^2}$ ($f(0,0)=0$) | Pochodne mieszane nie są ciągłe w $(0, 0)$ i dają $f_{xy}(0,0) = -1 \neq 1 = f_{yx}(0,0)$. |
| **$\nabla f(x_0) = \vec{0}$ oraz $\det H_f(x_0) = 0 \implies$ brak ekstremum** | $f(x, y) = x^4 + y^4$ vs $x^3 + y^3$ w $(0, 0)$ | Obie mają $H_f(0,0) = 0$, ale pierwsza ma **minimum**, a druga **nie ma** ekstremum (trzeba badać z definicji). |
| **Zbiór nieistotny (miary zero Lebesgue'a) $\implies$ mierzalny w sensie Jordana** | $A = \mathbb{Q} \cap [0, 1]$ | $A$ jest przeliczalny (nieistotny), ale $\partial A = [0, 1]$ ma miarę $1 > 0$, więc $A$ nie jest mierzalny w sensie Jordana. |
| **$P_y = Q_x$ w dziedzinie $U \implies$ pole zachowawcze** | $F = \left(\dfrac{-y}{x^2+y^2}, \dfrac{x}{x^2+y^2}\right)$ na $\mathbb{R}^2 \setminus \{(0,0)\}$ | Dziedzina **nie jest jednospójna** — całka po okręgu jednostkowym wynosi $2\pi \neq 0$ (brak globalnego potencjału). |
| **Każda gładka powierzchnia w $\mathbb{R}^3$ jest orientowalna** | Wstęga Möbiusa | Powierzchnia jednostronna — nie istnieje na niej ciągłe pole wektorów normalnych $\vec{n}$. |

---

## 2. Ściągawka jakobianów oraz elementów długości i pola

| Obiekt / zamiana | Parametryzacja | Element / jakobian |
| :--- | :--- | :--- |
| **Biegunowe (2D)** | $x = r\cos\alpha, \; y = r\sin\alpha$ | $dx\,dy = r\,dr\,d\alpha$ |
| **Walcowe (3D)** | $x = r\cos\alpha, \; y = r\sin\alpha, \; z = z$ | $dx\,dy\,dz = r\,dr\,d\alpha\,dz$ |
| **Sferyczne (wykład, $\theta \in [-\frac{\pi}{2}, \frac{\pi}{2}]$)** | $(r\cos\alpha\cos\theta, \; r\sin\alpha\cos\theta, \; r\sin\theta)$ | $dx\,dy\,dz = r^2\cos\theta\,dr\,d\alpha\,d\theta$ |
| **Sferyczne (klasyczne, $\theta \in [0, \pi]$)** | $(r\sin\theta\cos\alpha, \; r\sin\theta\sin\alpha, \; r\cos\theta)$ | $dx\,dy\,dz = r^2\sin\theta\,dr\,d\alpha\,d\theta$ |
| **Długość łuku ($ds$)** | Krzywa $\gamma(t)$, $t \in [a, b]$ | $ds = \lVert \gamma'(t) \rVert \, dt$ |
| **Pole płata jawnego ($dS$)** | Wykres $z = g(x, y)$ | $dS = \sqrt{1 + g_x^2 + g_y^2}\,dx\,dy$ |
| **Pole płata parametrycznego ($dS$)** | Płat $\Phi(u, v)$ | $dS = \lVert \Phi_u \times \Phi_v \rVert \, du\,dv$ |

---

## 3. Cztery wielkie wzory analizy wektorowej

| Twierdzenie / wzór | Równanie | Wymagana orientacja |
| :--- | :--- | :--- |
| **Pole zachowawcze ($F = \nabla\varphi$)** | $\int_L \langle F, d\gamma \rangle = \varphi(B) - \varphi(A)$ | Od początku $A$ do końca $B$ |
| **Twierdzenie Greena (2D)** | $\oint_{\partial D^+} P\,dx + Q\,dy = \iint_D (Q_x - P_y)\,dx\,dy$ | Obszar $D$ po **lewej** stronie (zewn. CCW, dziury CW) |
| **Twierdzenie Stokesa (3D)** | $\oint_{\partial\Sigma} \langle F, d\gamma \rangle = \iint_\Sigma \langle \operatorname{rot} F, \vec{n} \rangle\,dS$ | Reguła prawej dłoni (kciuk = $\vec{n}$, palce = $\partial\Sigma$) |
| **Tw. Gaussa-Ostrogradskiego (3D)** | $\iint_{\partial V} \langle F, \vec{n} \rangle\,dS = \iiint_V \operatorname{div} F\,dV$ | Wektor $\vec{n}$ skierowany **na zewnątrz** bryły $V$ |

> [!tip]- Szybki check przed oddaniem kartki na egzaminie
> - W całce **I rodzaju** ($ds$ lub $dS$): wynik dla $f \geqslant 0$ jest **zawsze $\geqslant 0$** (pilnuj $a \leqslant b$!).
> - W całce **II rodzaju** (praca lub strumień): zmiana orientacji zawsze **odwraca znak** wyniku.
> - W twierdzeniach **Greena / Stokesa / Gaussa-Ostrogradskiego**: sprawdź, czy nie ma punktu osobliwego ($0$ w mianowniku!) wewnątrz obszaru i czy krzywa/powierzchnia jest naprawdę **zamknięta**.

> [!example]- Szybki test rozróżniania 4 twierdzeń na jednym spojrzeniu
> - Masz $\int_L (2xy\,dx + x^2\,dy)$ po dziwnej krzywej od $(0,0)$ do $(1,2)$ $\implies$ $P_y = 2x = Q_x$ na $\mathbb{R}^2$ $\implies$ **potencjał** $\varphi = x^2 y$, wynik $2$.
> - Masz $\oint_L (e^{x^2} - y)\,dx + (2x + \cos y^3)\,dy$ po okręgu $x^2 + y^2 = 4$ $\implies$ **Green**: $Q_x - P_y = 3$, wynik $3 \cdot 4\pi = 12\pi$.
> - Masz $\oint_L y\,dx + z\,dy + x\,dz$ po przecięciu walca z płaszczyzną $\implies$ **Stokes** na płaskim dysku.
> - Masz $\iint_{\partial V} \langle (x^3, y^3, z^3), \vec{n} \rangle\,dS$ po sferze $\implies$ **Gauss-Ostrogradski**: $\operatorname{div} F = 3(x^2 + y^2 + z^2)$.

---

← [[Zadanie - Twierdzenie Gaussa-Ostrogradskiego z domykaniem czaszy|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Listy zadań|Następna]] →
