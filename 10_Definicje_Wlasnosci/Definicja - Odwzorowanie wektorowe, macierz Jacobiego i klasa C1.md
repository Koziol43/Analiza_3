---
typ: definicja
tags:
  - analiza3
  - definicja
  - macierz_jacobiego
  - klasa_C1
  - rachunek_rozniczkowy
aliases:
  - "Jakobian"
  - "Macierz Jacobiego"
  - "Klasa C1"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Twierdzenie - Reguła łańcucha (pochodna złożenia)]]"
  - "[[Twierdzenie - O funkcji uwikłanej]]"
  - "[[Twierdzenie - O lokalnym odwracaniu odwzorowań]]"
---
# Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1

> [!abstract] Pochodna odwzorowania $f: U \to \mathbb{R}^M$, macierz Jacobiego i klasa $C^1$
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $x_0 \in U$, a $f = (f_1, \dots, f_M): U \to \mathbb{R}^M$ odwzorowaniem wektorowym.
>
> 1. **Różniczkowalność i jednoznaczność pochodnej:** $f$ jest różniczkowalne w $x_0$, jeżeli istnieje przekształcenie liniowe $L \in \mathcal{L}(\mathbb{R}^N, \mathbb{R}^M)$ takie, że:
>    $$\lim_{h \to 0} \frac{\|f(x_0 + h) - f(x_0) - L(h)\|_{\mathbb{R}^M}}{\|h\|_{\mathbb{R}^N}} = 0$$
>    Jeżeli takie przekształcenie $L$ istnieje, jest wyznaczone **jednoznacznie** — oznaczamy je $f'(x_0)$ lub $Df(x_0)$.
>
> 2. **Macierz Jacobiego $J_f(x_0)$ (wymiar $M \times N$):** macierz przekształcenia liniowego $f'(x_0)$ w bazach kanonicznych (wiersze to gradienty kolejnych składowych $f_i$):
>    $$J_f(x_0) = \begin{bmatrix} \dfrac{\partial f_1}{\partial x_1}(x_0) & \dfrac{\partial f_1}{\partial x_2}(x_0) & \dots & \dfrac{\partial f_1}{\partial x_N}(x_0) \\[8pt] \vdots & \vdots & \ddots & \vdots \\[6pt] \dfrac{\partial f_M}{\partial x_1}(x_0) & \dfrac{\partial f_M}{\partial x_2}(x_0) & \dots & \dfrac{\partial f_M}{\partial x_N}(x_0) \end{bmatrix}$$
>
> 3. **Klasa $C^1(U, \mathbb{R}^M)$:** odwzorowanie $f$ jest klasy $C^1$ na $U$, jeśli wszystkie pochodne cząstkowe $\dfrac{\partial f_i}{\partial x_j}$ ($1 \leqslant i \leqslant M, \; 1 \leqslant j \leqslant N$) istnieją i są **ciągłe** na $U$ (równoważnie: $f$ jest różniczkowalne na $U$ i odwzorowanie $x \mapsto f'(x)$ jest ciągłe).

> [!info] Różniczkowalność po współrzędnych i przypadki szczególne
> - **Różniczkowalność po współrzędnych:** odwzorowanie $f = (f_1, \dots, f_M)$ jest różniczkowalne w $x_0$ **wtedy i tylko wtedy**, gdy każda funkcja składowa $f_i: U \to \mathbb{R}$ jest różniczkowalna w $x_0$.
> - **Działanie pochodnej:** dla wektora kolumnowego $h \in \mathbb{R}^N$ zachodzi $f'(x_0)(h) = J_f(x_0) \cdot h$.

| Wymiary $f: \mathbb{R}^N \to \mathbb{R}^M$ | Wymiar macierzy $J_f$ | Interpretacja |
| :--- | :--- | :--- |
| $M = 1$ (funkcja skalarna) | $1 \times N$ *(wiersz)* | Wiersz współrzędnych gradientu $\nabla f(x_0)$ |
| $N = 1$ (krzywa w $\mathbb{R}^M$) | $M \times 1$ *(kolumna)* | Wektor styczny (prędkości) $r'(t_0)$ |
| $M = N$ (odwzorowanie kwadratowe) | $N \times N$ *(kwadratowa)* | Istnieje **jakobian** $\det J_f(x_0)$ |

> [!warning] Pułapki kolokwialne
> - **Kolejność wymiarów $M \times N$:** **wiersze** odpowiadają funkcjom składowym ($f_1, \dots, f_M$), a **kolumny** zmiennym ($x_1, \dots, x_N$). Transpozycja macierzy psuje mnożenie macierzy w regule łańcucha.
> - **Macierz Jacobiego $\neq$ jakobian:** $J_f(x_0)$ to **macierz** wymiaru $M \times N$, natomiast **jakobian** to liczba $\det J_f(x_0)$, zdefiniowana wyłącznie dla $M = N$.

> [!tip]- Po ludzku (intuicja)
> Dla funkcji z $\mathbb{R}^N$ w $\mathbb{R}^M$ macierz Jacobiego $J_f(x_0)$ to najlepsze lokalne „przybliżenie liniowe” całego odwzorowania — po powiększeniu okolicy punktu $x_0$ pod mikroskopem nawet krzywoliniowa transformacja wygląda jak mnożenie przez stałą macierz $J_f(x_0)$. Jej wyznacznik (jakobian) mówi, ile razy ta transformacja rozciąga lub ściska małe pola i objętości.

> [!tip]- Idea dowodu jednoznaczności $f'(x_0)$
> Podstawiając do definicji przyrost wzdłuż ustalonego wektora $h = t v$ ($t \to 0$) i korzystając z liniowości $L(tv) = t L(v)$, otrzymujemy $L(v) = \lim_{t \to 0} \dfrac{f(x_0 + tv) - f(x_0)}{t}$ dla każdego $v \in \mathbb{R}^N$. Ponieważ wartości $L$ na wszystkich wektorach (w szczególności na bazie kanonicznej $e_1, \dots, e_N$) są jednoznacznie wyznaczone przez $f$, przekształcenie $L = f'(x_0)$ jest jedyne.

> [!example]- Macierz Jacobiego i jakobian współrzędnych biegunowych (z wykładu)
> Rozważmy odwzorowanie $g: (0, +\infty) \times (0, 2\pi) \to \mathbb{R}^2$ dane wzorem $g(r, \alpha) = (r\cos\alpha, \; r\sin\alpha)$:
> - Funkcje składowe: $g_1(r, \alpha) = r\cos\alpha$ oraz $g_2(r, \alpha) = r\sin\alpha$ (wszystkie pochodne cząstkowe są ciągłe $\implies g \in C^1$).
> - Macierz Jacobiego ($2 \times 2$):
>   $$J_g(r, \alpha) = \begin{bmatrix} \dfrac{\partial g_1}{\partial r} & \dfrac{\partial g_1}{\partial \alpha} \\[8pt] \dfrac{\partial g_2}{\partial r} & \dfrac{\partial g_2}{\partial \alpha} \end{bmatrix} = \begin{bmatrix} \cos\alpha & -r\sin\alpha \\ \sin\alpha & r\cos\alpha \end{bmatrix}$$
> - Jakobian: $\det J_g(r, \alpha) = r\cos^2\alpha - (-r\sin^2\alpha) = r(\cos^2\alpha + \sin^2\alpha) = \mathbf{r} \neq 0$ dla $r > 0$.

---

← [[Definicja - Różniczkowalność funkcji w punkcie|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Macierz Hessa|Następna]] →
