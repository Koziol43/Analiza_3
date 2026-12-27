---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - wzor_taylora
  - pochodne_wyzszych_rzedow
  - rachunek_rozniczkowy
aliases:
  - "Wzór Taylora"
  - "Pochodne wyższych rzędów"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Twierdzenie - Schwarza o pochodnych mieszanych]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Definicja - Ekstremum lokalne]]"
---
# Twierdzenie - Pochodna n-tego rzędu i wzór Taylora

> [!abstract] Pochodna $n$-tego rzędu, zapis wielowskaźnikowy i Wzór Taylora w $\mathbb{R}^N$
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $f: U \to \mathbb{R}$.
>
> **Pochodna $n$-tego rzędu (indukcyjnie):**
> - Funkcja $f$ jest **$n$-krotnie różniczkowalna** w punkcie $x_0 \in U$, jeśli istnieje $(n-1)$-sza pochodna $f^{(n-1)}$ w pewnym otoczeniu $x_0$ i odwzorowanie $f^{(n-1)}$ jest różniczkowalne w $x_0$.
> - $n$-tą różniczkę (pochodną $n$-tego rzędu na wektorze $h = (h_1, \dots, h_N) \in \mathbb{R}^N$) dla $f \in C^n(U)$ zapisujemy równoważnie jako:
>   $$d^n f(x_0)(h) = f^{(n)}(x_0)(h, \dots, h) = \left( h_1 \frac{\partial}{\partial x_1} + \dots + h_N \frac{\partial}{\partial x_N} \right)^n f(x_0) = \sum_{|\alpha| = n} \frac{n!}{\alpha!} D^\alpha f(x_0) \, h^\alpha$$
>   gdzie dla **wielowskaźnika** $\alpha = (\alpha_1, \dots, \alpha_N) \in \mathbb{N}_0^N$:
>   $$|\alpha| = \alpha_1 + \dots + \alpha_N, \qquad \alpha! = \alpha_1! \cdots \alpha_N!, \qquad h^\alpha = h_1^{\alpha_1} \cdots h_N^{\alpha_N}, \qquad D^\alpha f = \frac{\partial^{|\alpha|} f}{\partial x_1^{\alpha_1} \cdots \partial x_N^{\alpha_N}}$$
>
> **Twierdzenie (Wzór Taylora z resztą Lagrange'a):**
> Niech $f \in C^{n+1}(U)$ oraz niech cały odcinek $[x_0, x_0 + h] = \{x_0 + th : t \in [0, 1]\}$ zawiera się w $U$. Wówczas istnieje liczba $\theta \in (0, 1)$ taka, że:
> $$f(x_0 + h) = f(x_0) + \sum_{k=1}^{n} \frac{1}{k!} d^k f(x_0)(h) + \frac{1}{(n+1)!} d^{n+1} f(x_0 + \theta h)(h)$$
>
> **Wzór Taylora z resztą Peano (wystarczy $f \in C^n(U)$ lub $n$-krotna różniczkowalność w $x_0$):**
> $$f(x_0 + h) = \sum_{|\alpha| \leqslant n} \frac{1}{\alpha!} D^\alpha f(x_0) \, h^\alpha + o(\|h\|^n), \qquad \text{gdzie } \lim_{h \to \vec{0}} \frac{o(\|h\|^n)}{\|h\|^n} = 0$$

> [!info] Najważniejszy przypadek egzaminacyjny: rozwinięcie do rzędu $n = 2$
> Dla $f \in C^2(U)$ w otoczeniu punktu $x_0 \in U$:
> $$f(x_0 + h) = f(x_0) + \langle \nabla f(x_0), h \rangle + \frac{1}{2} h^T H_f(x_0) h + o(\|h\|^2)$$
> Dla dwóch zmiennych $f(x_0 + h_1, y_0 + h_2)$:
> $$f(x_0 + h_1, y_0 + h_2) = f(x_0, y_0) + f_x h_1 + f_y h_2 + \frac{1}{2}\!\left(f_{xx} h_1^2 + 2 f_{xy} h_1 h_2 + f_{yy} h_2^2\right) + o(h_1^2 + h_2^2)$$
> **Zastosowanie do ekstremów:** w punkcie stacjonarnym ($\nabla f(x_0) = \vec{0}$) znak przyrostu $f(x_0 + h) - f(x_0)$ dla małych $h$ jest wyznaczony przez znak formy kwadratowej $\frac{1}{2} h^T H_f(x_0) h$ — stąd bezpośrednio wynika warunek wystarczający istnienia [[Definicja - Ekstremum lokalne|ekstremum lokalnego]] (Kryterium Sylvestera)!

> [!warning] Pułapki egzaminacyjne
> - **Założenie o odcinku $[x_0, x_0 + h] \subseteq U$:** w wersji z resztą Lagrange'a cały odcinek łączący $x_0$ i $x_0 + h$ musi leżeć w dziedzinie $U$ (np. $U$ wypukły lub kula $B(x_0, r) \subseteq U$).
> - **Czynnik $\frac{1}{k!}$ vs $\frac{1}{\alpha!}$:** w zapisie z różniczką $d^k f$ stoi $\frac{1}{k!}$ i wewnątrz pojawiają się współczynniki wielomianowe $\frac{k!}{\alpha!}$ (np. $2 f_{xy} h_1 h_2$), natomiast w zapisie wielowskaźnikowym $\sum_{|\alpha| \leqslant n} \frac{1}{\alpha!} D^\alpha f(x_0) h^\alpha$ czynnik $k!$ już się skrócił (więc przed $f_{xy} h_1 h_2$ stoi $\frac{1}{1!\cdot 1!} = 1$, a przed $f_{xx} h_1^2$ stoi $\frac{1}{2!} = \frac{1}{2}$).

> [!tip]- Po ludzku (intuicja)
> Wzór Taylora pozwala zastąpić skomplikowaną funkcję wielu zmiennych w okolicach punktu $x_0$ znacznie prostszym wielomianem: najpierw stałą (wysokość), potem płaszczyzną styczną (gradient), potem paraboloidą dopasowaną do krzywizny (macierz Hessa) i kolejnymi poprawkami wyższych rzędów. To właśnie z drugiego wyrazu Taylora wynika cały test na ekstrema lokalne.

> [!tip]- Szkic dowodu wzoru Taylora (redukcja do funkcji 1 zmiennej)
> Definiujemy funkcję pomocniczą jednej zmiennej $\varphi: [0, 1] \to \mathbb{R}$ wzorem $\varphi(t) = f(x_0 + th)$.
> Ponieważ $f \in C^{n+1}(U)$ i odcinek $[x_0, x_0 + h] \subseteq U$, mamy $\varphi \in C^{n+1}([0, 1])$.
> Stosując wielokrotnie [[Twierdzenie - Reguła łańcucha (pochodna złożenia)|regułę łańcucha]], otrzymujemy indukcyjnie dla $k = 1, \dots, n + 1$:
> $$\varphi^{(k)}(t) = \sum_{i_1, \dots, i_k = 1}^{N} \frac{\partial^k f}{\partial x_{i_1} \cdots \partial x_{i_k}}(x_0 + th) \, h_{i_1} \cdots h_{i_k} = d^k f(x_0 + th)(h)$$
> Stosujemy klasyczny wzór Maclaurina dla $\varphi(1)$ w punkcie $t = 0$ z resztą Lagrange'a: istnieje $\theta \in (0, 1)$ takie, że:
> $$f(x_0 + h) = \varphi(1) = \varphi(0) + \sum_{k=1}^{n} \frac{\varphi^{(k)}(0)}{k!} + \frac{\varphi^{(n+1)}(\theta)}{(n+1)!}$$
> Podstawiając $\varphi^{(k)}(0) = d^k f(x_0)(h)$ oraz $\varphi^{(n+1)}(\theta) = d^{n+1} f(x_0 + \theta h)(h)$, dostajemy tezę.

> [!example]- Rozwinięcie Taylora rzędu 2 dla $f(x, y) = e^x \cos y$ w punkcie $(0, 0)$
> Obliczamy wartości funkcji i pochodnych w $(0, 0)$:
> - $f(0, 0) = 1$,
> - $f_x(0, 0) = e^0 \cos 0 = 1$, $\quad f_y(0, 0) = -e^0 \sin 0 = 0$,
> - $f_{xx}(0, 0) = 1$, $\quad f_{xy}(0, 0) = 0$, $\quad f_{yy}(0, 0) = -1$.
> Podstawiając do wzoru Taylora w punkcie $(0, 0)$ ($h_1 = x, \; h_2 = y$):
> $$e^x \cos y = 1 + x + \frac{1}{2}x^2 - \frac{1}{2}y^2 + o(x^2 + y^2)$$

---

← [[Definicja - Macierz Hessa|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Reguła łańcucha (pochodna złożenia)|Następna]] →
