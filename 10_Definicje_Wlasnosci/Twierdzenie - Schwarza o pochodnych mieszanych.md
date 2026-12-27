---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - pochodne_czastkowe
  - twierdzenie_schwarza
  - rachunek_rozniczkowy
aliases:
  - "Twierdzenie Schwarza"
  - "Pochodne mieszane"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Twierdzenie - Pochodna n-tego rzędu i wzór Taylora]]"
  - "[[Schemat - Wyznaczanie pochodnych cząstkowych pierwszego i drugiego rzędu]]"
---
# Twierdzenie - Schwarza o pochodnych mieszanych

> [!abstract] Twierdzenie Schwarza (o przemienności różniczkowania)
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $x_0 \in U$, a funkcja $f: U \to \mathbb{R}$ posiada w pewnym otoczeniu punktu $x_0$ pochodne cząstkowe pierwszego rzędu $\dfrac{\partial f}{\partial x_i}, \dfrac{\partial f}{\partial x_j}$ oraz pochodne cząstkowe mieszane drugiego rzędu $\dfrac{\partial^2 f}{\partial x_i \partial x_j}$ i $\dfrac{\partial^2 f}{\partial x_j \partial x_i}$.
>
> **Założenie kluczowe:** Jeśli pochodne mieszane $\dfrac{\partial^2 f}{\partial x_i \partial x_j}$ oraz $\dfrac{\partial^2 f}{\partial x_j \partial x_i}$ są **ciągłe w punkcie $x_0$**, to są w tym punkcie równe:
> $$\frac{\partial^2 f}{\partial x_i \partial x_j}(x_0) = \frac{\partial^2 f}{\partial x_j \partial x_i}(x_0)$$
>
> **Wersja mocniejsza (Younga/Schwarza):** wystarczy, aby w otoczeniu $x_0$ istniały $\dfrac{\partial f}{\partial x_i}$, $\dfrac{\partial f}{\partial x_j}$ oraz jedna z pochodnych mieszanych (np. $\dfrac{\partial^2 f}{\partial x_i \partial x_j}$) i była ona ciągła w $x_0$ — wówczas druga pochodna mieszana $\dfrac{\partial^2 f}{\partial x_j \partial x_i}(x_0)$ również istnieje i jest jej równa.

> [!info] Najważniejsze konsekwencje twierdzenia Schwarza
> - **Symetria macierzy Hessa:** dla każdej funkcji klasy $C^2(U)$ macierz Hessa $H_f(x)$ jest macierzą symetryczną ($H_f(x)^T = H_f(x)$) w każdym punkcie $x \in U$.
> - **Uogólnienie na wyższe rzędy ($f \in C^k(U)$):** jeśli funkcja ma ciągłe pochodne cząstkowe do rzędu $k$, to wartość pochodnej mieszanej rzędu $\leqslant k$ zależy wyłącznie od tego, ile razy różniczkujemy po każdej zmiennej, a nie od kolejności różniczkowania (podstawa wielowskaźnikowego [[Twierdzenie - Pochodna n-tego rzędu i wzór Taylora|wzoru Taylora]]).
> - **Związek z polami zachowawczymi:** dla potencjału $U \in C^2$ zachodzi $U_{xy} = U_{yx}$, co daje warunek konieczny zachowawczości pola $\dfrac{\partial P}{\partial y} = \dfrac{\partial Q}{\partial x}$ (tzn. $\operatorname{rot}(\nabla U) = \vec{0}$).

> [!warning] Kiedy pochodne mieszane NIE są równe (klasyczny kontrprzykład Peano)
> Samo istnienie obu pochodnych mieszanych w punkcie $x_0$ **nie wystarcza**, jeśli nie są one w tym punkcie ciągłe!
> Dla funkcji Peano:
> $$f(x, y) = \begin{cases} xy \dfrac{x^2 - y^2}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$$
> zachodzi $f_x(0, y) = -y$ oraz $f_y(x, 0) = x$, skąd:
> $$\frac{\partial^2 f}{\partial y \partial x}(0, 0) = -1 \neq 1 = \frac{\partial^2 f}{\partial x \partial y}(0, 0)$$
> Powód: pochodne mieszane istnieją wszędzie, ale nie są ciągłe w $(0, 0)$.

> [!tip]- Po ludzku (intuicja)
> Dla „porządnych” (gładkich) powierzchni nie ma znaczenia, czy najpierw sprawdzisz nachylenie w kierunku $x$ i zobaczysz, jak zmienia się ono przy przesunięciu wzdłuż $y$, czy zrobisz to w odwrotnej kolejności — wynik jest taki sam ($f_{xy} = f_{yx}$). Warunek ciągłości drugich pochodnych chroni przed patologicznymi „skręconymi” wykresami (jak funkcja Peano), na których kolejność jednak ma znaczenie.

> [!tip]- Szkic dowodu twierdzenia Schwarza (dla $f: U \subseteq \mathbb{R}^2 \to \mathbb{R}$ w punkcie $(x_0, y_0)$)
> Dla małych przyrostów $h, k \neq 0$ rozważamy drugą różnicę symetryczną:
> $$\Delta(h, k) = f(x_0 + h, y_0 + k) - f(x_0 + h, y_0) - f(x_0, y_0 + k) + f(x_0, y_0)$$
> 1. Definiujemy $\varphi(x) = f(x, y_0 + k) - f(x, y_0)$, wtedy $\Delta(h, k) = \varphi(x_0 + h) - \varphi(x_0)$. Z twierdzenia Lagrange'a o wartości średniej (dwukrotnie — najpierw dla $\varphi$, potem dla $y \mapsto f_x(x_0 + \theta_1 h, y)$) istnieją $\theta_1, \theta_2 \in (0, 1)$ takie, że:
>    $$\Delta(h, k) = h \cdot \big(f_x(x_0 + \theta_1 h, y_0 + k) - f_x(x_0 + \theta_1 h, y_0)\big) = h k \cdot f_{xy}(x_0 + \theta_1 h, y_0 + \theta_2 k)$$
> 2. Analogicznie dla $\psi(y) = f(x_0 + h, y) - f(x_0, y)$ istnieją $\eta_1, \eta_2 \in (0, 1)$ takie, że:
>    $$\Delta(h, k) = h k \cdot f_{yx}(x_0 + \eta_1 h, y_0 + \eta_2 k)$$
> 3. Dzieląc przez $hk \neq 0$ dostajemy $f_{xy}(x_0 + \theta_1 h, y_0 + \theta_2 k) = f_{yx}(x_0 + \eta_1 h, y_0 + \eta_2 k)$. Przechodząc do granicy $(h, k) \to (0, 0)$ i korzystając z **ciągłości** $f_{xy}$ i $f_{yx}$ w $(x_0, y_0)$, otrzymujemy $f_{xy}(x_0, y_0) = f_{yx}(x_0, y_0)$.

> [!example]- Zastosowanie praktyczne (weryfikacja obliczeń)
> Dla funkcji $f(x, y) = x^2 e^{3y} + \sin(xy)$ ($f \in C^\infty(\mathbb{R}^2)$):
> - $f_x = 2x e^{3y} + y\cos(xy) \implies f_{xy} = 6x e^{3y} + \cos(xy) - xy\sin(xy)$,
> - $f_y = 3x^2 e^{3y} + x\cos(xy) \implies f_{yx} = 6x e^{3y} + \cos(xy) - xy\sin(xy)$.
> Zgodność $f_{xy} = f_{yx}$ potwierdza poprawność różniczkowania.

---

← [[Definicja - Pochodna cząstkowa|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Gradient funkcji|Następna]] →
