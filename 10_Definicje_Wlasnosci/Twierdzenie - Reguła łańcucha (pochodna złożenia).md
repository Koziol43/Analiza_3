---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - regula_lancucha
  - pochodna_zlozenia
  - rachunek_rozniczkowy
aliases:
  - "Reguła łańcucha"
  - "Pochodna złożenia"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Definicja - Gradient funkcji]]"
---
# Twierdzenie - Reguła łańcucha (pochodna złożenia)

> [!abstract] Twierdzenie o pochodnej odwzorowania złożonego
> Niech $U \subseteq \mathbb{R}^N$ oraz $V \subseteq \mathbb{R}^M$ będą zbiorami otwartymi, $f: U \to \mathbb{R}^M$ odwzorowaniem spełniającym $f(U) \subseteq V$, a $g: V \to \mathbb{R}^K$.
>
> Jeżeli $f$ jest różniczkowalne w punkcie $x_0 \in U$, a $g$ jest różniczkowalne w punkcie $y_0 = f(x_0) \in V$, to złożenie $g \circ f: U \to \mathbb{R}^K$ jest **różniczkowalne w punkcie $x_0$** oraz jego pochodna jest złożeniem przekształceń liniowych:
> $$(g \circ f)'(x_0) = g'\big(f(x_0)\big) \circ f'(x_0)$$
>
> **Postać macierzowa (iloczyn macierzy Jacobiego wymiarów $(K \times M) \cdot (M \times N)$):**
> $$J_{g \circ f}(x_0) = J_g\big(f(x_0)\big) \cdot J_f(x_0)$$

> [!info] Wzory robocze w zadaniach rachunkowych

| Przypadek złożenia | Wzór na pochodną | Zastosowanie |
| :--- | :--- | :--- |
| **Funkcja skalarna wielu zmiennych**<br/>$z = g(y_1, \dots, y_M)$, $y_i = f_i(x_1, \dots, x_N)$ | $\dfrac{\partial (g \circ f)}{\partial x_j}(x_0) = \sum_{i=1}^{M} \dfrac{\partial g}{\partial y_i}(f(x_0)) \cdot \dfrac{\partial f_i}{\partial x_j}(x_0)$ | Pochodne cząstkowe po<br/>zamianie zmiennych |
| **Funkcja skalarna wzdłuż krzywej**<br/>$h(t) = g\big(r(t)\big)$, $r: I \to \mathbb{R}^M$ | $h'(t_0) = \left\langle \nabla g\big(r(t_0)\big), \, r'(t_0) \right\rangle$ | Pochodna wzdłuż ścieżki,<br/>dowód $\nabla g \perp$ poziomica |
| **Krzywa po odwzorowaniu**<br/>$\gamma(t) = f\big(r(t)\big)$ | $\gamma'(t_0) = J_f\big(r(t_0)\big) \cdot r'(t_0)$ | Obraz wektora stycznego<br/>przy przekształceniu |

> [!warning] Pułapki kolokwialne
> - **Kolejność mnożenia macierzy:** zawsze $J_g$ po lewej, $J_f$ po prawej ($J_g \cdot J_f$) — mnożenie macierzy nie jest przemienne (a w przeciwną stronę wymiary często nawet nie pasują).
> - **Punkt podstawienia w zewnętrznej pochodnej:** macierz $J_g$ obliczamy w punkcie **$y_0 = f(x_0)$**, a nie w punkcie $x_0$.
> - **Różniczkowalność zamiast samych pochodnych cząstkowych:** reguła łańcucha wymaga, aby obie funkcje były **różniczkowalne** (w praktyce klasy $C^1$), samo istnienie pochodnych cząstkowych nie wystarcza.

> [!tip]- Po ludzku (intuicja)
> Jeśli jedna funkcja zależy od drugiej (np. temperatura w przestrzeni mierzona wzdłuż lecącego drona $f(r(t))$), to tempo zmiany całości jest sumą wpływów płynących wszystkimi pośrednimi zmiennymi. W zapisie macierzowym działa to identycznie jak w Analizie 1: zamiast mnożyć liczby $g'(y)\cdot f'(x)$, mnożysz macierze Jacobiego $J_g(f(x)) \cdot J_f(x)$.

> [!tip]- Idea dowodu
> Rozpisujemy przyrost wewnętrzny $k = f(x_0 + h) - f(x_0) = f'(x_0)(h) + r_f(h)$ oraz przyrost zewnętrzny $g(y_0 + k) - g(y_0) = g'(y_0)(k) + r_g(k)$. Po podstawieniu $k$ do wzoru na $g$ otrzymujemy część liniową $g'(y_0)\big(f'(x_0)(h)\big)$ oraz resztę $R(h) = g'(y_0)(r_f(h)) + r_g(k)$, dla której iloraz $\frac{\Vert{}R(h)\Vert{}}{\Vert{}h\Vert{}} \to 0$ przy $h \to 0$.

> [!example]- Przykład rachunkowy – Pochodna złożenia macierzowo i po współrzędnych
> Niech $f(x, y) = (x^2 y, \; x + y)$ oraz $g(u, v) = u^2 + \sin v$. Wyznacz $J_{g \circ f}(1, 0)$:
> 1. **Obraz punktu:** $y_0 = f(1, 0) = (1^2 \cdot 0, \; 1 + 0) = (0, 1)$.
> 2. **Macierze Jacobiego:**
>    $$J_f(x, y) = \begin{bmatrix} 2xy & x^2 \\ 1 & 1 \end{bmatrix} \implies J_f(1, 0) = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$$
>    $$J_g(u, v) = \begin{bmatrix} 2u & \cos v \end{bmatrix} \implies J_g(0, 1) = \begin{bmatrix} 0 & \cos 1 \end{bmatrix}$$
> 3. **Mnożenie macierzy:**
>    $$J_{g \circ f}(1, 0) = J_g(0, 1) \cdot J_f(1, 0) = \begin{bmatrix} 0 & \cos 1 \end{bmatrix} \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix} = \begin{bmatrix} \cos 1 & \cos 1 \end{bmatrix}$$

---

← [[Twierdzenie - Pochodna n-tego rzędu i wzór Taylora|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - O funkcji uwikłanej|Następna]] →
