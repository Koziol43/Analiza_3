---
typ: definicja
tags:
  - analiza3
  - definicja
  - macierz_hessa
  - pochodne_czastkowe
  - ekstrema
aliases:
  - "Hesjan"
  - "Druga pochodna"
  - "Funkcja dwukrotnie różniczkowalna"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Twierdzenie - Schwarza o pochodnych mieszanych]]"
  - "[[Twierdzenie - Pochodna n-tego rzędu i wzór Taylora]]"
  - "[[Schemat - Wyznaczanie macierzy Hessa]]"
  - "[[Definicja - Ekstremum lokalne]]"
---
# Definicja - Macierz Hessa

> [!abstract] Funkcja dwukrotnie różniczkowalna, pochodna drugiego rzędu i macierz Hessa
> Niech $f: U \to \mathbb{R}$ ($U \subseteq \mathbb{R}^N$ otwarty) będzie różniczkowalna w otoczeniu punktu $x_0 \in U$. Wówczas jej pierwsza pochodna wyznacza odwzorowanie $f': U \to (\mathbb{R}^N)^* \cong \mathbb{R}^N$ (utożsamiane z gradientem $\nabla f$).
>
> - **Funkcja dwukrotnie różniczkowalna:** mówimy, że $f$ jest **dwukrotnie różniczkowalna w punkcie** $x_0$, jeżeli odwzorowanie $f': U \to (\mathbb{R}^N)^*$ jest różniczkowalne w $x_0$.
> - **Pochodna drugiego rzędu $f''(x_0)$:** pochodną odwzorowania $f'$ w punkcie $x_0$ utożsamiamy w sposób kanoniczny z formą dwuliniową $f''(x_0): \mathbb{R}^N \times \mathbb{R}^N \to \mathbb{R}$ daną wzorem:
>   $$f''(x_0)(h, k) = \sum_{i=1}^{N} \sum_{j=1}^{N} \frac{\partial^2 f}{\partial x_i \partial x_j}(x_0) \, h_i k_j = h^T H_f(x_0) k$$
>   Dla $k = h$ otrzymujemy **drugą różniczkę (formę kwadratową)** $f''(x_0)(h, h) = h^T H_f(x_0) h$.
> - **Macierz Hessa (hesjan):** macierz kwadratowa wymiaru $N \times N$ zbudowana z pochodnych cząstkowych drugiego rzędu w punkcie $x_0$:
>   $$H_f(x_0) = \left[ \frac{\partial^2 f}{\partial x_i \partial x_j}(x_0) \right]_{i,j=1}^{N} = \begin{bmatrix} \dfrac{\partial^2 f}{\partial x_1^2}(x_0) & \dots & \dfrac{\partial^2 f}{\partial x_1 \partial x_N}(x_0) \\[8pt] \vdots & \ddots & \vdots \\[6pt] \dfrac{\partial^2 f}{\partial x_N \partial x_1}(x_0) & \dots & \dfrac{\partial^2 f}{\partial x_N^2}(x_0) \end{bmatrix}$$

> [!info] Kluczowe własności i zastosowania
> - **Symetria dla klasy $C^2$ (Twierdzenie Schwarza):** jeśli $f \in C^2$ w otoczeniu $x_0$, macierz Hessa jest **symetryczna** ($H_f(x_0)^T = H_f(x_0)$, czyli $f_{x_i x_j} = f_{x_j x_i}$).
> - **Związek z macierzą Jacobiego:** $H_f(x_0) = J_{\nabla f}(x_0)$ (hesjan funkcji skalarnej to macierz Jacobiego jej gradientu).
> - **Zastosowanie główne:** badanie określoności formy $f''(x_0)(h, h)$ ([[Definicja - Ekstremum lokalne|Kryterium Sylvestera]]) pozwala rozstrzygnąć istnienie ekstremów lokalnych oraz warunkowych.

> [!warning] Pułapki kolokwialne
> - **Punkt czy wzór ogólny:** sprawdź w poleceniu, czy masz wyznaczyć ogólną macierz $H_f(x, y)$, czy macierz liczbową $H_f(x_0, y_0)$ w konkretnym punkcie (w zad. 7 z Listy 2 trzeba na końcu podstawić $(1, 1)$).
> - **Wbudowany test rachunków:** dla funkcji klasy $C^2$ policz obie pochodne mieszane ($f_{xy}$ i $f_{yx}$) niezależnie — brak symetrii natychmiast wskazuje błąd rachunkowy.

> [!tip]- Intuicja
> Macierz Hessa jest wielowymiarowym odpowiednikiem drugiej pochodnej $f''(x)$ z Analizy 1: koduje krzywiznę powierzchni we wszystkich kierunkach naraz (czy wykres wygina się wszędzie w górę jak miska, wszędzie w dół jak kopuła, czy w przeciwnych kierunkach jak siodło).

> [!example]- Lista 2, zad. 7 – Wyznaczenie macierzy Hessa $f(x, y) = \operatorname{arctg}\dfrac{x}{y}$ w punkcie $(1, 1)$
> 1. **Pochodne I rzędu:**
>    $$f_x = \frac{1}{1 + (x/y)^2} \cdot \frac{1}{y} = \frac{y}{x^2 + y^2}, \qquad f_y = \frac{1}{1 + (x/y)^2} \cdot \left(-\frac{x}{y^2}\right) = \frac{-x}{x^2 + y^2}$$
> 2. **Pochodne II rzędu:**
>    $$f_{xx} = \frac{-2xy}{(x^2 + y^2)^2}, \qquad f_{yy} = \frac{2xy}{(x^2 + y^2)^2}, \qquad f_{xy} = f_{yx} = \frac{x^2 - y^2}{(x^2 + y^2)^2}$$
> 3. **Podstawienie punktu $(1, 1)$** (mianownik $(1^2 + 1^2)^2 = 4$):
>    $$H_f(1, 1) = \begin{bmatrix} -\dfrac{1}{2} & 0 \\[8pt] 0 & \dfrac{1}{2} \end{bmatrix}$$

---

← [[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Pochodna n-tego rzędu i wzór Taylora|Następna]] →
