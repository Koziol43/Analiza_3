---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_krzywoliniowa
  - praca_pola
  - analiza_wektorowa
aliases:
  - "Praca pola sił"
  - "Całka krzywoliniowa zorientowana"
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

<svg viewBox="0 0 360 165" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-k2-o" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#f97316"/>
    </marker>
    <marker id="arr-k2-b" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#4ea8de"/>
    </marker>
    <marker id="arr-k2-g" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#22c55e"/>
    </marker>
  </defs>
  <path d="M 45 128 Q 130 35 205 92 T 315 58" fill="none" stroke="#f97316" stroke-width="2.8" marker-end="url(#arr-k2-o)"/>
  <circle cx="45" cy="128" r="4.5" fill="#f97316"/>
  <circle cx="315" cy="58" r="4.5" fill="#f97316"/>
  <circle cx="155" cy="74" r="4" fill="currentColor"/>
  <line x1="155" y1="74" x2="210" y2="80" stroke="#22c55e" stroke-width="2.4" marker-end="url(#arr-k2-g)"/>
  <line x1="155" y1="74" x2="205" y2="34" stroke="#4ea8de" stroke-width="2.4" marker-end="url(#arr-k2-b)"/>
  <line x1="205" y1="34" x2="200" y2="79" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,3"/>
  <text x="30" y="148" fill="#f97316" font-size="12" font-weight="bold">A = γ(a)</text>
  <text x="292" y="44" fill="#f97316" font-size="12" font-weight="bold">B = γ(b)</text>
  <text x="214" y="92" fill="#22c55e" font-size="12" font-weight="bold">γ'(t)</text>
  <text x="210" y="34" fill="#4ea8de" font-size="12" font-weight="bold">F(γ(t))</text>
  <text x="72" y="54" fill="#f97316" font-size="11" font-weight="bold">zorientowana krzywa L</text>
  <text x="95" y="148" fill="currentColor" font-size="11">Praca: W = ∫ ⟨F, τ⟩ ds (dla −L zmienia znak)</text>
</svg>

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

> [!tip]- Po ludzku (intuicja)
> Całka krzywoliniowa II rodzaju mierzy **pracę**, jaką wykonuje pole sił $F$ (np. wiatr lub grawitacja), gdy przesuwasz obiekt wzdłuż skierowanej trasy $L$ z punktu $A$ do $B$. Jeśli pole pomaga Ci iść naprzód, praca jest dodatnia; jeśli zawrócisz i pójdziesz pod wiatr tą samą trasą w przeciwną stronę ($-L$), dokładnie ta sama praca zmienia znak na przeciwny.

> [!tip]- Dowód zmiany znaku dla parametryzacji przeciwnej
> Jeśli $\tilde{\gamma}(\tau) = \gamma(\varphi(\tau))$ oraz $\varphi'(\tau) < 0$, to $\varphi(\alpha) = b$ oraz $\varphi(\beta) = a$. Podstawiając $t = \varphi(\tau)$ ($dt = \varphi'(\tau) \, d\tau$):
> $$\int_\alpha^\beta \langle F(\tilde{\gamma}(\tau)), \tilde{\gamma}'(\tau) \rangle \, d\tau = \int_\alpha^\beta \langle F(\gamma(\varphi(\tau))), \gamma'(\varphi(\tau)) \rangle \varphi'(\tau) \, d\tau = \int_b^a \langle F(\gamma(t)), \gamma'(t) \rangle \, dt = -\int_a^b \langle F(\gamma(t)), \gamma'(t) \rangle \, dt$$

> [!example]- Praca pola $F(x, y) = (-y, x)$ po okręgu jednostkowym
> Oblicz $\oint_L -y \, dx + x \, dy$, gdzie $L$ to okrąg $x^2 + y^2 = 1$ zorientowany dodatnio (przeciwnie do wskazówek zegara):
> - Parametryzacja zgodna: $\gamma(t) = (\cos t, \sin t)$, $t \in [0, 2\pi]$, $\gamma'(t) = (-\sin t, \cos t)$.
> - $\langle F(\gamma(t)), \gamma'(t) \rangle = (-\sin t)(-\sin t) + (\cos t)(\cos t) = \sin^2 t + \cos^2 t = 1$.
> - Wynik: $\int_0^{2\pi} 1 \, dt = \mathbf{2\pi}$ (dla orientacji przeciwnej wynik wynosiłby $-2\pi$).

---

← [[Definicja - Pole wektorowe, dywergencja, rotacja i strumień|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Pole wektorowe zachowawcze i potencjał|Następna]] →
