---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_powierzchniowa
  - pole_powierzchni
  - analiza_wektorowa
aliases:
  - "Całka powierzchniowa I rodzaju"
  - "Pole płata powierzchniowego"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Płat powierzchniowy, powierzchnia i orientacja]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Definicja - Miara Jordana i zastosowania geometryczne całek]]"
  - "[[Schemat - Obliczanie całek powierzchniowych]]"
---
# Definicja - Całka powierzchniowa niezorientowana

> [!abstract] Całka powierzchniowa niezorientowana (I rodzaju) i zamiana na całkę podwójną
> Niech $\Sigma = \Phi(D) \subseteq \mathbb{R}^3$ będzie płatem powierzchniowym regularnym o parametryzacji $\Phi: D \to \mathbb{R}^3$ klasy $C^1$ (gdzie $D \subseteq \mathbb{R}^2$ jest zbiorem mierzalnym w sensie Jordana), a funkcja skalarna $f: \Sigma \to \mathbb{R}$ jest ciągła.
>
> **Definicja i wzór redukcyjny (zamiana na całkę podwójną):**
> **Całką powierzchniową niezorientowaną (pierwszego rodzaju)** funkcji skalarnej $f$ po płacie $\Sigma$ nazywamy liczbę:
> $$\iint_{\Sigma} f(x, y, z) \, dS = \iint_{D} f(\Phi(u, v)) \cdot \|\Phi_u(u, v) \times \Phi_v(u, v)\| \, du \, dv$$
> Element pola powierzchni zapisujemy symbolicznie jako $dS = \|\Phi_u \times \Phi_v\| \, du \, dv$.
>
> **Szczególny przypadek — płat będący wykresem funkcji $z = g(x, y)$ dla $(x, y) \in D$:**
> $$\iint_{\Sigma} f(x, y, z) \, dS = \iint_{D} f\big(x, y, g(x, y)\big) \sqrt{1 + \left(\frac{\partial g}{\partial x}\right)^2 + \left(\frac{\partial g}{\partial y}\right)^2} \, dx \, dy$$

> [!info] Własności i zastosowania geometryczno-fizyczne
> - **Niezależność od parametryzacji i orientacji:** wartość $\iint_\Sigma f \, dS$ nie zależy od wyboru parametryzacji regularnej płata ani od wyboru jego strony (stąd nazwa: *niezorientowana*).
> - **Addytywność względem powierzchni:** dla powierzchni złożonej ze skończenie wielu płatów $\Sigma = \Sigma_1 \cup \dots \cup \Sigma_k$ stykających się brzegami: $\iint_\Sigma f \, dS = \sum_{i=1}^{k} \iint_{\Sigma_i} f \, dS$.
> - **Pole powierzchni płata $\Sigma$** (dla $f \equiv 1$):
>   $$|\Sigma| = \iint_{\Sigma} 1 \, dS = \iint_{D} \|\Phi_u \times \Phi_v\| \, du \, dv$$
> - **Masa i środek masy cienkiej powłoki:** jeśli $f(x, y, z) \geqslant 0$ jest gęstością powierzchniową masy, to $M = \iint_\Sigma f \, dS$ jest masą powłoki, a np. $z_C = \frac{1}{M}\iint_\Sigma z f \, dS$.
> - **Zapis elementu $dS$ przy użyciu współczynników I formy podstawowej ($E, F, G$):**
>   $$\|\Phi_u \times \Phi_v\| = \sqrt{EG - F^2}, \qquad \text{gdzie } E = \|\Phi_u\|^2, \quad F = \langle \Phi_u, \Phi_v \rangle, \quad G = \|\Phi_v\|^2$$

> [!warning] Pułapki egzaminacyjne
> - **Dwie różne role $x, y, z$:** przed liczeniem całki podwójnej po $D$ musisz podstawić równanie powierzchni (np. $z = g(x, y)$) **również do funkcji podcałkowej** $f(x, y, z)$!
> - **Powierzchnie pionowe (np. bok walca $x^2 + y^2 = R^2$):** nie da się zapisać płata walcowego jako wykresu $z = g(x, y)$ nad $OXY$! Wtedy użyj parametryzacji walcowej $\Phi(\alpha, z) = (R\cos\alpha, R\sin\alpha, z)$, dla której $\|\Phi_\alpha \times \Phi_z\| = R$, skąd $dS = R \, d\alpha \, dz$.
> - **Rzut na inną płaszczyznę układu:** jeśli powierzchnia ma prosty zapis $x = g(y, z)$ lub $y = g(x, z)$, rzutuj ją odpowiednio na $OYZ$ lub $OXZ$ (wzór z pierwiastkiem jest w pełni symetryczny).

> [!tip]- Po ludzku (intuicja)
> To trójwymiarowy odpowiednik całki krzywoliniowej I rodzaju: zamiast cienkiego drutu mamy cienką zakrzywioną blachę (powłokę $\Sigma$) o zmiennej gęstości powierzchniowej $f(x, y, z)$. Dzielimy powłokę na małe płaskie kawałki o polu $dS$, mnożymy przez gęstość i sumujemy — dostajemy całkowitą masę blachy (a dla $f \equiv 1$ po prostu pole jej powierzchni), niezależnie od tego, z której strony na nią patrzymy.

> [!tip]- Elementy pola $dS$ dla trzech najpopularniejszych powierzchni (warto znać na pamięć)
>
> | Powierzchnia | Parametryzacja | Element pola $dS$ |
> | :--- | :--- | :--- |
> | **Wykres $z = g(x, y)$** | $(x, y, g(x, y))$ | $\sqrt{1 + g_x^2 + g_y^2} \, dx \, dy$ |
> | **Sfera $x^2 + y^2 + z^2 = R^2$** | $(R\sin\theta\cos\varphi, R\sin\theta\sin\varphi, R\cos\theta)$ | $R^2 \sin\theta \, d\theta \, d\varphi$ |
> | **Walec $x^2 + y^2 = R^2$** | $(R\cos\alpha, R\sin\alpha, z)$ | $R \, d\alpha \, dz$ |

> [!example]- Obliczenie całki $\iint_\Sigma z \, dS$ po górnej półsferze $x^2 + y^2 + z^2 = R^2, \; z \geqslant 0$
> Parametryzacja: $\theta \in \left[0, \frac{\pi}{2}\right]$, $\varphi \in [0, 2\pi]$, $z = R\cos\theta$, $dS = R^2\sin\theta \, d\theta \, d\varphi$.
> $$\iint_\Sigma z \, dS = \int_0^{2\pi} \left( \int_0^{\pi/2} (R\cos\theta) \cdot R^2 \sin\theta \, d\theta \right) d\varphi = 2\pi R^3 \left[ \frac{\sin^2\theta}{2} \right]_0^{\pi/2} = \mathbf{\pi R^3}$$

---

← [[Definicja - Płat powierzchniowy, powierzchnia i orientacja|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Całka powierzchniowa zorientowana|Następna]] →
