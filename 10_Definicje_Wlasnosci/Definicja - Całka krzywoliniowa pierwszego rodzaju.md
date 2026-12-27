---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_krzywoliniowa
  - dlugosc_luku
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Schemat - Parametryzacja krzywych]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Schemat - Obliczanie całek krzywoliniowych pierwszego i drugiego rodzaju]]"
  - "[[Zadania - Analiza wektorowa (całki krzywoliniowe i powierzchniowe)]]"
---
# Definicja - Całka krzywoliniowa pierwszego rodzaju

> [!abstract] Całka krzywoliniowa niezorientowana (I rodzaju) i zamiana na całkę oznaczoną
> Niech $L \subseteq \mathbb{R}^N$ będzie krzywą regularną (lub kawałkami gładką) opisaną parametryzacją $\gamma: [a, b] \to \mathbb{R}^N$ klasy $C^1([a, b])$ taką, że $\gamma$ jest różnowartościowa na $(a, b)$ oraz $\gamma'(t) \neq \vec{0}$ dla $t \in [a, b]$, a funkcja skalarna $f: L \to \mathbb{R}$ jest ciągła.
>
> **Definicja (jako granica sum całkowych):** dla podziału $a = t_0 < t_1 < \dots < t_n = b$ i punktów pośrednich $\xi_k \in [t_{k-1}, t_k]$, oznaczając długość łuku $k$-tego fragmentu przez $\Delta s_k$, **całką krzywoliniową pierwszego rodzaju (niezorientowaną)** funkcji $f$ wzdłuż krzywej $L$ nazywamy granicę (przy średnicy podziału dążącej do $0$):
> $$\int_L f \, ds = \lim_{\max \Delta t_k \to 0} \sum_{k=1}^{n} f(\gamma(\xi_k)) \, \Delta s_k$$
>
> **Zamiana na całkę oznaczoną Riemanna:**
> $$\int_L f \, ds = \int_a^b f(\gamma(t)) \cdot \|\gamma'(t)\| \, dt$$
> W szczególności:
> - w $\mathbb{R}^2$ dla $\gamma(t) = (x(t), y(t))$: $\quad ds = \sqrt{\big(x'(t)\big)^2 + \big(y'(t)\big)^2} \, dt$,
> - w $\mathbb{R}^3$ dla $\gamma(t) = (x(t), y(t), z(t))$: $\quad ds = \sqrt{\big(x'(t)\big)^2 + \big(y'(t)\big)^2 + \big(z'(t)\big)^2} \, dt$,
> - dla wykresu funkcji $y = g(x)$, $x \in [a, b]$: $\quad ds = \sqrt{1 + \big(g'(x)\big)^2} \, dx$.

> [!info] Własności i zastosowania (długość łuku, masa drutu)
> - **Niezależność od parametryzacji i orientacji:** wartość całki $\int_L f \, ds$ **nie zależy** od wyboru parametryzacji regularnej ani od kierunku przebiegania krzywej $L$ (stąd nazwa: całka *niezorientowana*).
> - **Addytywność względem krzywej:** jeśli $L = L_1 \cup L_2$ (krzywe stykają się co najwyżej w końcach), to $\int_L f \, ds = \int_{L_1} f \, ds + \int_{L_2} f \, ds$.
> - **Liniowość:** $\int_L (\alpha f + \beta g) \, ds = \alpha \int_L f \, ds + \beta \int_L g \, ds$.
> - **Długość łuku krzywej $L$** (dla $f \equiv 1$):
>   $$|L| = \int_L 1 \, ds = \int_a^b \|\gamma'(t)\| \, dt$$
> - **Interpretacja fizyczna:** jeśli $f(x, y, z) \geqslant 0$ oznacza gęstość liniową masy cienkiego drutu w kształcie krzywej $L$, to $M = \int_L f \, ds$ jest jego **masą całkowitą**, a dla funkcji $f(x, y) \geqslant 0$ na krzywej płaskiej całka $\int_L f \, ds$ jest **polem powierzchni walcowej** („kurtyny”) rozpiętej nad krzywą $L$ do wysokości $z = f(x, y)$.

> [!warning] Pułapki egzaminacyjne
> - **Zawsze pilnuj $a \leqslant b$ w granicach całki:** w całce I rodzaju element długości $ds = \|\gamma'(t)\| \, dt$ jest nieujemny, więc zawsze całkujesz od **mniejszej** do **większej** granicy parametru $t$ (odwrócenie granic zmieniłoby znak wyniku!).
> - **Nie zgub czynnika $\|\gamma'(t)\|$:** w przeciwieństwie do całki II rodzaju (gdzie wchodzi sam wektor $\gamma'(t)$ przez iloczyn skalarny), tutaj mnożymy funkcję przez **długość wektora stycznego** $\|\gamma'(t)\|$.
> - **Parametryzacja wielokrotna:** upewnij się, że krzywa jest przebiegana dokładnie **raz** (np. okrąg dla $t \in [0, 2\pi]$, nie $[0, 4\pi]$).

> [!tip]- Dlaczego całka I rodzaju nie zależy od parametryzacji?
> Niech $\tilde{\gamma}(\tau) = \gamma(\varphi(\tau))$ dla dyfeomorfizmu $\varphi: [\alpha, \beta] \to [a, b]$. Wówczas $\|\tilde{\gamma}'(\tau)\| = \|\gamma'(\varphi(\tau))\| \cdot |\varphi'(\tau)|$.
> - Jeśli $\varphi'(\tau) > 0$ (parametryzacja zgodna), podstawienie $t = \varphi(\tau)$ zachowuje granice całkowania.
> - Jeśli $\varphi'(\tau) < 0$ (parametryzacja przeciwna), $|\varphi'(\tau)| = -\varphi'(\tau)$, a minus kompensuje zamianę granic całkowania $\int_b^a = -\int_a^b$. W obu przypadkach wartość całki jest identyczna.

> [!example]- Przykłady: długość linii śrubowej i całka po okręgu
> - **Długość jednego zwoju linii śrubowej** $\gamma(t) = (R\cos t, \, R\sin t, \, ht)$ dla $t \in [0, 2\pi]$ ($R, h > 0$):
>   - $\gamma'(t) = (-R\sin t, \, R\cos t, \, h) \implies \|\gamma'(t)\| = \sqrt{R^2\sin^2 t + R^2\cos^2 t + h^2} = \sqrt{R^2 + h^2}$.
>   - $|L| = \int_0^{2\pi} \sqrt{R^2 + h^2} \, dt = \mathbf{2\pi\sqrt{R^2 + h^2}}$.
> - **Całka $\int_L x^2 y \, ds$**, gdzie $L$ to górny półokrąg $x^2 + y^2 = R^2$, $y \geqslant 0$:
>   - Parametryzacja: $\gamma(t) = (R\cos t, \, R\sin t)$, $t \in [0, \pi]$, skąd $\|\gamma'(t)\| = R$.
>   - $\int_L x^2 y \, ds = \int_0^\pi (R^2\cos^2 t)(R\sin t) \cdot R \, dt = R^4 \left[-\dfrac{\cos^3 t}{3}\right]_0^\pi = \mathbf{\dfrac{2}{3}R^4}$.
