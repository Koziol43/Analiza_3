---
typ: definicja
tags:
  - analiza3
  - definicja
  - plat_powierzchniowy
  - orientacja_powierzchni
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Całka powierzchniowa niezorientowana]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Twierdzenie - Gaussa-Ostrogradskiego]]"
  - "[[Twierdzenie - Stokesa]]"
---
# Definicja - Płat powierzchniowy, powierzchnia i orientacja

> [!abstract] Płat powierzchniowy regularny, powierzchnia i orientacja powierzchni
> Niech $D \subseteq \mathbb{R}^2$ będzie obszarem (lub zbiorem regularnym o niepustym wnętrzu).
>
> **Płat powierzchniowy (gładki / regularny):** obraz $\Sigma = \Phi(D) \subseteq \mathbb{R}^3$ odwzorowania $\Phi: D \to \mathbb{R}^3$, $\Phi(u, v) = \big(x(u, v), \, y(u, v), \, z(u, v)\big)$, które spełnia:
> 1. $\Phi \in C^1(D)$ i jest homeomorfizmem (w szczególności różnowartościowe na wnętrzu $\operatorname{int} D$),
> 2. **warunek regularności:** w każdym punkcie $(u, v) \in D$ wektory styczne $\Phi_u = \dfrac{\partial \Phi}{\partial u}$ i $\Phi_v = \dfrac{\partial \Phi}{\partial v}$ są liniowo niezależne, tzn.:
>    $$\Phi_u(u, v) \times \Phi_v(u, v) \neq \vec{0} \iff \operatorname{rk}\!\big(J_\Phi(u, v)\big) = 2$$
>
> **Powierzchnia (kawałkami gładka):** zbiór $S \subseteq \mathbb{R}^3$ będący sumą skończenie wielu płatów regularnych $\Sigma_1, \dots, \Sigma_k$, które mogą stykać się wyłącznie wzdłuż swoich brzegów (krzywych).
>
> **Orientacja powierzchni:** powierzchnia $S$ jest **orientowalna (dwustronna)**, jeśli istnieje na niej **ciągłe** pole jednostkowych wektorów normalnych $\vec{n}: S \to \mathbb{R}^3$ ($\|\vec{n}(p)\| = 1$, $\vec{n}(p) \perp T_p S$). Wybór jednego z dwóch możliwych ciągłych pól ($\vec{n}$ albo $-\vec{n}$) nazywamy **orientacją powierzchni** (mówimy wtedy o powierzchni zorientowanej).

> [!info] Wektor normalny w najczęściej używanych postaciach płata
>
> | Postać płata $\Sigma$ | Wektor normalny $\vec{N}$ | Jednostkowy wektor normalny $\vec{n}$ |
> | :--- | :--- | :--- |
> | **Parametryczna**<br/>$\Phi(u, v)$ | $\vec{N} = \Phi_u \times \Phi_v$ | $\vec{n} = \pm \dfrac{\Phi_u \times \Phi_v}{\|\Phi_u \times \Phi_v\|}$ |
> | **Wykres jawny**<br/>$z = g(x, y)$ | $\vec{N} = (-g_x, \, -g_y, \, 1)$ *(skierowany w górę)* | $\vec{n} = \pm \dfrac{(-g_x, \, -g_y, \, 1)}{\sqrt{1 + g_x^2 + g_y^2}}$ |
> | **Postać uwikłana**<br/>$F(x, y, z) = 0$ ($\nabla F \neq \vec{0}$) | $\vec{N} = \nabla F(x, y, z)$ | $\vec{n} = \pm \dfrac{\nabla F}{\|\nabla F\|}$ |
>
> - **Orientacja powierzchni zamkniętej** (np. sfera, brzeg walca, sześcianu):
>   - **zewnętrzna (dodatnia):** wektor $\vec{n}$ skierowany na zewnątrz bryły,
>   - **wewnętrzna (ujemna):** wektor $\vec{n}$ skierowany do wnętrza bryły.
> - **Orientacja indukowana brzegu $\partial \Sigma$:** brzeg płata zorientowanego jest zorientowany **zgodnie (dodatnio)** z wektorem $\vec{n}$, jeżeli obserwator idący wzdłuż $\partial \Sigma$ z głową w kierunku $\vec{n}$ ma płat $\Sigma$ po swojej **lewej** stronie (reguła prawej dłoni: kciuk = $\vec{n}$, palce = kierunek $\partial \Sigma$).

> [!warning] Pułapki egzaminacyjne
> - **Powierzchnie nieorientowalne:** nie każda powierzchnia w $\mathbb{R}^3$ daje się zorientować! Klasycznym przykładem powierzchni **jednostronnej (nieorientowalnej)** jest **wstęga Möbiusa** (przesuwając w sposób ciągły wektor normalny wzdłuż pętli środkowej, wracamy do punktu startowego z przeciwnym wektorem $-\vec{n}$).
> - **Znak przy wykresie $z = g(x, y)$:** dla parametryzacji $\Phi(x, y) = (x, y, g(x, y))$ wektor $\Phi_x \times \Phi_y = (-g_x, -g_y, 1)$ ma trzecią współrzędną równą $+1 > 0$, więc wskazuje zawsze **w górę** (w stronę dodatniej półosi $OZ$). Jeśli zadanie wymaga orientacji **w dół** (np. dolna podstawa bryły lub wewnętrzna strona paraboloidy), musisz użyć wektora przeciwnego $(g_x, g_y, -1)$!

> [!tip]- Wyprowadzenie wektora normalnego dla wykresu $z = g(x, y)$
> Parametryzacja jawna: $\Phi(x, y) = (x, y, g(x, y))$. Wektory styczne:
> $$\Phi_x = (1, 0, g_x), \qquad \Phi_y = (0, 1, g_y)$$
> Ich iloczyn wektorowy:
> $$\Phi_x \times \Phi_y = \begin{vmatrix} \vec{i} & \vec{j} & \vec{k} \\ 1 & 0 & g_x \\ 0 & 1 & g_y \end{vmatrix} = (-g_x, \, -g_y, \, 1), \qquad \|\Phi_x \times \Phi_y\| = \sqrt{1 + g_x^2 + g_y^2}$$

> [!example]- Parametryzacja i zewnętrzna normalna sfery $x^2 + y^2 + z^2 = R^2$
> Parametryzacja sferyczna ($\theta \in [0, \pi]$ kąt od osi $OZ$, $\varphi \in [0, 2\pi]$):
> $$\Phi(\theta, \varphi) = (R\sin\theta\cos\varphi, \; R\sin\theta\sin\varphi, \; R\cos\theta)$$
> Wówczas:
> $$\Phi_\theta \times \Phi_\varphi = R^2 \sin\theta \cdot (\sin\theta\cos\varphi, \; \sin\theta\sin\varphi, \; \cos\theta) = R\sin\theta \cdot \Phi(\theta, \varphi)$$
> Ponieważ $\sin\theta \geqslant 0$ na $[0, \pi]$, wektor $\Phi_\theta \times \Phi_\varphi$ wskazuje promieniście **na zewnątrz** sfery, a jego norma wynosi $\|\Phi_\theta \times \Phi_\varphi\| = R^2 \sin\theta$.
