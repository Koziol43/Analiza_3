---
typ: definicja
tags:
  - analiza3
  - definicja
  - pochodna_czastkowa
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna kierunkowa]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Schemat - Wyznaczanie pochodnych cząstkowych pierwszego i drugiego rzędu]]"
---
# Definicja - Pochodna cząstkowa

> [!abstract] Pochodne cząstkowe I i II rzędu oraz Twierdzenie Schwarza
> Niech $f: U \to \mathbb{R}$ ($U \subseteq \mathbb{R}^N$ otwarty), $x_0 \in U$. **Pochodną cząstkową pierwszego rzędu** względem zmiennej $x_i$ w punkcie $x_0$ nazywamy granicę skończoną (o ile istnieje):
> $$\frac{\partial f}{\partial x_i}(x_0) = \lim_{t \to 0} \frac{f(x_0 + t e_i) - f(x_0)}{t}$$
> gdzie $e_i = (0, \dots, 1, \dots, 0)$ to $i$-ty wersor bazy kanonicznej.
>
> **Zapis równoważny w $\mathbb{R}^2$ (wygodny w rachunkach):**
> $$\frac{\partial f}{\partial x}(x_0, y_0) = \lim_{x \to x_0} \frac{f(x, y_0) - f(x_0, y_0)}{x - x_0}, \qquad \frac{\partial f}{\partial y}(x_0, y_0) = \lim_{y \to y_0} \frac{f(x_0, y) - f(x_0, y_0)}{y - y_0}$$
>
> **Pochodne cząstkowe drugiego rzędu** to pochodne cząstkowe pochodnych pierwszego rzędu:
> - **czyste:** $\dfrac{\partial^2 f}{\partial x_i^2} = \dfrac{\partial}{\partial x_i}\!\left(\dfrac{\partial f}{\partial x_i}\right) = f_{x_i x_i}$,
> - **mieszane:** $\dfrac{\partial^2 f}{\partial x_i \partial x_j} = \dfrac{\partial}{\partial x_j}\!\left(\dfrac{\partial f}{\partial x_i}\right) = f_{x_i x_j}$.
>
> **Twierdzenie Schwarza (o równości pochodnych mieszanych):** Jeśli w otoczeniu punktu $x_0$ istnieją pochodne mieszane $\dfrac{\partial^2 f}{\partial x_i \partial x_j}$ oraz $\dfrac{\partial^2 f}{\partial x_j \partial x_i}$ i są **ciągłe** w punkcie $x_0$, to:
> $$\frac{\partial^2 f}{\partial x_i \partial x_j}(x_0) = \frac{\partial^2 f}{\partial x_j \partial x_i}(x_0)$$

> [!info] Oznaczenia i praktyczne obliczanie
> - **Równoważne notacje:** $\dfrac{\partial f}{\partial x} = f'_x = f_x = D_1 f$.
> - **Reguła liczenia ze wzorów:** licząc $\dfrac{\partial f}{\partial x_i}$, traktujesz wszystkie pozostałe zmienne jak **stałe parametry** i stosujesz zwykłe wzory z Analizy 1.
> - **Funkcja „piętrowa” $x^{y^z}$:** zapisz ją jako $e^{y^z \ln x}$, aby bezbłędnie zastosować regułę łańcucha dla każdej zmiennej.

> [!warning] Pułapki kolokwialne
> - **Niezależność istnienia pochodnych:** jeśli $\frac{\partial f}{\partial x}(0, 0)$ nie istnieje, to w zadaniu o pochodne cząstkowe **nadal musisz odnieść się do $\frac{\partial f}{\partial y}(0, 0)$** (przy symetrii wystarczy jedno zdanie powołania się na symetrię).
> - **Brak kwadratu w symbolu II rzędu:** zawsze pisz $\dfrac{\partial^2 f}{\partial x \partial y}$ (z dwójką w liczniku), nigdy $\dfrac{\partial f}{\partial x \partial y}$.
> - **Unikaj reguły de l'Hospitala w liczeniu z definicji:** np. dla $f(x, y) = \frac{y}{x}$ w $(1, 1)$ sprowadź ułamek do wspólnego mianownika zamiast używać de l'Hospitala (unikasz błędnego koła).
> - **Funkcje klamrowe (np. zad. 3g):** w punkcie sklejenia $(0, 0)$ pochodną cząstkową wolno policzyć **wyłącznie z definicji**, a poza $(0, 0)$ ze wzorów — odpowiedź końcową zapisz w klamrze.

> [!tip]- Intuicja
> Pochodna cząstkowa $\frac{\partial f}{\partial x}(x_0, y_0)$ to zwykłe nachylenie stycznej do krzywej powstałej z przecięcia wykresu powierzchni pionową płaszczyzną $y = y_0$ (równoległą do osi $OX$).

> [!example]- Lista 2, zad. 2a i 2c – Pochodne cząstkowe z definicji
> - **2a) $f(x, y) = \sqrt{x^4 + y^4}$ w punkcie $(0, 0)$:**
>   - $f(0, 0) = 0$. Ponieważ $\sqrt{x^4} = \lvert x^2 \rvert = x^2$:
>     $$\frac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \frac{\sqrt{x^4 + 0} - 0}{x - 0} = \lim_{x \to 0} \frac{x^2}{x} = \lim_{x \to 0} x = 0$$
>   - Analogicznie z symetrii: $\dfrac{\partial f}{\partial y}(0, 0) = 0$.
> - **2c) $f(x, y) = \dfrac{y}{x}$ w punkcie $(1, 1)$:**
>   - $\dfrac{\partial f}{\partial x}(1, 1) = \lim_{x \to 1} \dfrac{\frac{1}{x} - 1}{x - 1} = \lim_{x \to 1} \dfrac{-(x - 1)}{x(x - 1)} = \lim_{x \to 1} \left(-\dfrac{1}{x}\right) = -1$.
>   - $\dfrac{\partial f}{\partial y}(1, 1) = \lim_{y \to 1} \dfrac{\frac{y}{1} - 1}{y - 1} = \lim_{y \to 1} 1 = 1$.

---

← [[Definicja - Pochodna kierunkowa|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Schwarza o pochodnych mieszanych|Następna]] →
