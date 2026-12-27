---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_krzywoliniowa
  - praca_pola
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Całka krzywoliniowa pierwszego rodzaju]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Schemat - Obliczanie całek krzywoliniowych pierwszego i drugiego rodzaju]]"
---
# Definicja - Całka krzywoliniowa drugiego rodzaju

> [!abstract] Całka krzywoliniowa zorientowana (II rodzaju) i zamiana na całkę oznaczoną
> Niech $L \subseteq \mathbb{R}^N$ będzie krzywą kawałkami gładką o zadanej orientacji (kierunku przebiegania od punktu początkowego $A$ do końcowego $B$), opisaną zgodną parametryzacją regularną $\gamma: [a, b] \to \mathbb{R}^N$ ($\gamma(a) = A$, $\gamma(b) = B$), oraz niech $F = (F_1, \dots, F_N): U \to \mathbb{R}^N$ będzie ciągłym polem wektorowym określonym w otoczeniu $L$.
>
> **Definicja i wzór redukcyjny (zamiana na całkę oznaczoną):**
> **Całką krzywoliniową drugiego rodzaju (zorientowaną)** pola wektorowego $F$ wzdłuż skierowanej krzywej $L$ nazywamy liczbę:
> $$\int_L \langle F, d\gamma \rangle = \int_L F_1 \, dx_1 + \dots + F_N \, dx_N = \int_a^b \langle F(\gamma(t)), \, \gamma'(t) \rangle \, dt$$
> W $\mathbb{R}^3$ dla $F = (P, Q, R)$ i $\gamma(t) = (x(t), y(t), z(t))$:
> $$\int_L P \, dx + Q \, dy + R \, dz = \int_a^b \Big( P(\gamma(t)) x'(t) + Q(\gamma(t)) y'(t) + R(\gamma(t)) z'(t) \Big) \, dt$$

> [!info] Interpretacja fizyczna i zależność od parametryzacji
> - **Interpretacja fizyczna (praca siły):** jeśli $F(x, y, z)$ oznacza pole sił działających na cząstkę poruszającą się wzdłuż zorientowanego toru $L$, to całka $\int_L \langle F, d\gamma \rangle$ jest równa **pracy** wykonanej przez siłę $F$ przy przemieszczeniu cząstki wzdłuż $L$.
> - **Związek z całką I rodzaju:** oznaczając przez $\vec{\tau}(t) = \dfrac{\gamma'(t)}{\|\gamma'(t)\|}$ jednostkowy wektor styczny zgodny z orientacją $L$:
>   $$\int_L \langle F, d\gamma \rangle = \int_L \langle F, \vec{\tau} \rangle \, ds$$
> - **Zależność od parametryzacji:** niech $\tilde{\gamma}: [\alpha, \beta] \to \mathbb{R}^N$ będzie inną parametryzacją tej samej krzywej, powiązaną dyfeomorfizmem $\varphi: [\alpha, \beta] \to [a, b]$ ($\tilde{\gamma} = \gamma \circ \varphi$):
>   - **Parametryzacja zgodna** ($\varphi'(\tau) > 0$, zachowuje kierunek od $A$ do $B$): wartość całki **nie zmienia się**.
>   - **Parametryzacja przeciwna** ($\varphi'(\tau) < 0$, odwraca kierunek na $-L$, od $B$ do $A$): całka **zmienia znak na przeciwny**:
>     $$\int_{-L} \langle F, d\gamma \rangle = - \int_L \langle F, d\gamma \rangle$$

| Parametryzacja $\tilde{\gamma} = \gamma \circ \varphi$ | Znak pochodnej $\varphi'(\tau)$ | Wpływ na całkę II rodzaju |
| :--- | :--- | :--- |
| **Zgodna** (ten sam zwrot) | $\varphi'(\tau) > 0$ | Wartość bez zmian: $+I$ |
| **Przeciwna** (odwrócony zwrot $-L$) | $\varphi'(\tau) < 0$ | Zmiana znaku: $-I$ |

> [!warning] Pułapki egzaminacyjne
> - **Kierunek całkowania ma znaczenie:** w całce II rodzaju granice całki $[a, b]$ wyznacza kierunek przebiegania krzywej (od $t_{\text{start}}$ do $t_{\text{koniec}}$). Jeśli np. okrąg jest skierowany **zgodnie ze wskazówkami zegara**, to w parametryzacji $(\cos t, \sin t)$ całkujesz od $t = 2\pi$ do $t = 0$ (albo parametryzujesz jako $(\cos(-t), \sin(-t)) = (\cos t, -\sin t)$ dla $t \in [0, 2\pi]$).
> - **Krzywa zamknięta $\oint_L$:** domyślnie orientacja dodatnia krzywej zamkniętej płaskiej oznacza ruch **przeciwny do ruchu wskazówek zegara** (obszar po lewej stronie).
> - **Brak modułu przy pochodnej:** w całce II rodzaju wchodzi wektor $\gamma'(t)$ (wraz ze znakami pochodnych $x'(t), y'(t), z'(t)$), a **nie** jego długość $\|\gamma'(t)\|$.

> [!tip]- Dowód zmiany znaku dla parametryzacji przeciwnej
> Jeśli $\tilde{\gamma}(\tau) = \gamma(\varphi(\tau))$ oraz $\varphi'(\tau) < 0$, to $\varphi(\alpha) = b$ oraz $\varphi(\beta) = a$. Podstawiając $t = \varphi(\tau)$ ($dt = \varphi'(\tau) \, d\tau$):
> $$\int_\alpha^\beta \langle F(\tilde{\gamma}(\tau)), \tilde{\gamma}'(\tau) \rangle \, d\tau = \int_\alpha^\beta \langle F(\gamma(\varphi(\tau))), \gamma'(\varphi(\tau)) \rangle \varphi'(\tau) \, d\tau = \int_b^a \langle F(\gamma(t)), \gamma'(t) \rangle \, dt = -\int_a^b \langle F(\gamma(t)), \gamma'(t) \rangle \, dt$$

> [!example]- Praca pola $F(x, y) = (-y, x)$ po okręgu jednostkowym
> Oblicz $\oint_L -y \, dx + x \, dy$, gdzie $L$ to okrąg $x^2 + y^2 = 1$ zorientowany dodatnio (przeciwnie do wskazówek zegara):
> - Parametryzacja zgodna: $\gamma(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$, $\gamma'(t) = (-\sin t, \cos t)$.
> - $\langle F(\gamma(t)), \gamma'(t) \rangle = (-\sin t)(-\sin t) + (\cos t)(\cos t) = \sin^2 t + \cos^2 t = 1$.
> - Wynik: $\int_0^{2\pi} 1 \, dt = \mathbf{2\pi}$ (dla orientacji przeciwnej wynik wynosiłby $-2\pi$).
