---
typ: schemat
tags:
  - analiza3
  - schemat
  - pochodna_czastkowa
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Definicja - Macierz Hessa]]"
  - "[[Schemat - Wyznaczanie macierzy Hessa]]"
---
# Algorytm: Wyznaczanie pochodnych cząstkowych I i II rzędu

```mermaid
flowchart TD
    A["Wyznacz pochodne cząstkowe funkcji $$f$$"] --> B{"Czy zadanie dotyczy<br/>punktu sklejenia / klamry?"}
    B -->|"Tak (np. $$(0, 0)$$ w zad. 2 i 3g)"| C["Policz z DEFINICJI:<br/>$$\frac{\partial f}{\partial x}(x_0, y_0) = \lim_{x \to x_0} \frac{f(x, y_0) - f(x_0, y_0)}{x - x_0}$$"]
    B -->|"Nie (obszar gładki)"| D["Traktuj pozostałe zmienne<br/>jak STAŁE i różniczkuj<br/>ze wzorów Analizy 1"]
    D --> E{"Czy wymagany II rząd<br/>(zad. 4)?"}
    E -->|Tak| F["Zróżniczkuj $$f_x, f_y, f_z$$ ponownie<br/>i sprawdź symetrię $$f_{xy} = f_{yx}$$"]
    E -->|Nie| G["Zapisz wynik<br/>(dla klamry: w klamrze!)"]
    C --> G
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D,F,G start
    class B,E dec
```

> [!info] Wzorce różniczkowania złożonych wyrażeń (Lista 2, zad. 3)

| Typ wyrażenia | Jak traktować podczas $\dfrac{\partial}{\partial x}$ | Wzór roboczy |
| :--- | :--- | :--- |
| **$\operatorname{arctg}\dfrac{u}{v}$** *(zad. 3c)* | Złożenie z ilorazem $\dfrac{u}{v}$ | $\dfrac{1}{1 + (u/v)^2} \cdot \dfrac{u'_x v - u v'_x}{v^2}$ *(uprość ułamek!)* |
| **$e^{g(x,y,z)} \cdot \sin h(x,y,z)$** *(zad. 3e)* | Iloczyn dwóch funkcji zależnych od $x$ | $(e^g)'_x \sin h \mathbf{+} e^g (\sin h)'_x$ *(plus w środku!)* |
| **$x^{y^z}$** *(zad. 3f)* | Po $x$: potęgowa $x^\alpha$<br/>Po $y, z$: wykładnicza $a^{u(y,z)}$ | $\left(x^{y^z}\right)'_x = y^z x^{y^z - 1}$<br/>$\left(x^{y^z}\right)'_y = x^{y^z} \ln x \cdot z y^{z-1}$<br/>$\left(x^{y^z}\right)'_z = x^{y^z} \ln x \cdot y^z \ln y$ |

> [!warning] Pułapki kolokwialne (z Twoich ćwiczeń)
> - **Niezależność pochodnych w punkcie (zad. 2b):** jeśli $\frac{\partial f}{\partial x}(0, 0)$ nie istnieje, w zadaniu o pochodne cząstkowe **musisz również odnieść się do $\frac{\partial f}{\partial y}(0, 0)$** (wystarczy jedno zdanie z powołaniem na symetrię wzoru).
> - **Zakaz de l'Hospitala w prostych definicjach (zad. 2c):** przy $f(x, y) = \frac{y}{x}$ w $(1, 1)$ sprowadź licznik $\frac{1}{x} - 1$ do wspólnego mianownika i skróć $(x - 1)$, zamiast używać de l'Hospitala.
> - **Pełna odpowiedź dla funkcji klamrowej (zad. 3g):** samo policzenie pochodnej w $(0, 0)$ z definicji to połowa zadania — policz także pochodne ze wzorów dla $(x, y) \neq (0, 0)$ i zapisz odpowiedź końcową w klamrze.
> - **Wykładnik przy $x \to 0$ w $e^{-1/x^2}$:** gdy $x \to 0$, wykładnik $-\frac{1}{x^2} \to -\infty$, więc $e^{-1/x^2} \to 0$ (nie $1$!). Symbol $\left[\frac{0}{0}\right]$ w $\lim_{x \to 0} \frac{e^{-1/x^2}}{x}$ rozwiąż podstawieniem $t = \frac{1}{x} \to \pm\infty$ i regułą de l'Hospitala.

> [!example]- Lista 2, zad. 2b, 3c, 3g – Kluczowe rozwiązania krok po kroku
> - **Zad. 2b) $f(x, y) = \sqrt{x^2 + y^2}$ w $(0, 0)$:**
>   $$\frac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \frac{\sqrt{x^2} - 0}{x} = \lim_{x \to 0} \frac{\lvert x \rvert}{x} \implies \text{nie istnieje } (1 \neq -1)$$
>   Z pełnej symetrii funkcji względem $x$ i $y$ pochodna $\dfrac{\partial f}{\partial y}(0, 0)$ **również nie istnieje**.
> - **Zad. 3c) $f(x, y) = \operatorname{arctg}\dfrac{x + y}{1 - xy}$:**
>   $$\frac{\partial f}{\partial x} = \frac{1}{1 + \left(\frac{x+y}{1-xy}\right)^2} \cdot \frac{1\cdot(1 - xy) - (x + y)(-y)}{(1 - xy)^2} = \frac{(1 - xy)^2}{(1 + x^2)(1 + y^2)} \cdot \frac{1 + y^2}{(1 - xy)^2} = \mathbf{\frac{1}{1 + x^2}}$$
>   Analogicznie z symetrii: $\dfrac{\partial f}{\partial y} = \mathbf{\dfrac{1}{1 + y^2}}$.
> - **Zad. 3g) $f(x, y) = \begin{cases} e^{-\frac{1}{x^2 + y^2}} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$:**
>   1. W punkcie $(0, 0)$ z definicji (podstawienie $t = \frac{1}{x} \to \pm\infty$):
>      $$\frac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \frac{e^{-\frac{1}{x^2}}}{x} = \lim_{t \to \pm\infty} \frac{t}{e^{t^2}} \stackrel{H}{=} \lim_{t \to \pm\infty} \frac{1}{2t e^{t^2}} = 0 \quad (\text{analogicznie } f_y(0, 0) = 0)$$
>   2. Dla $(x, y) \neq (0, 0)$ ze wzorów: $f_x = \dfrac{2x}{(x^2 + y^2)^2} e^{-\frac{1}{x^2 + y^2}}$, $f_y = \dfrac{2y}{(x^2 + y^2)^2} e^{-\frac{1}{x^2 + y^2}}$.
>   3. Odpowiedź końcowa (analogicznie dla $\frac{\partial f}{\partial y}$ z $2y$ w liczniku):
>      $$\frac{\partial f}{\partial x}(x, y) = \begin{cases} \dfrac{2x}{(x^2 + y^2)^2} e^{-\frac{1}{x^2 + y^2}} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$$

> [!example]- Lista 2, zad. 4 – Pochodne cząstkowe drugiego rzędu (4a i 4b)
> - **4a) $f(x, y) = xy + \dfrac{x^2}{y^3} = xy + x^2 y^{-3}$:**
>   - I rząd: $f_x = y + 2x y^{-3}$, $\quad f_y = x - 3x^2 y^{-4}$.
>   - II rząd: $f_{xx} = \dfrac{2}{y^3}$, $\quad f_{yy} = \dfrac{12x^2}{y^5}$, $\quad f_{xy} = f_{yx} = 1 - \dfrac{6x}{y^4}$.
> - **4b) $f(x, y, z) = e^{3x + 4y}\cos 5z$:**
>   - I rząd: $f_x = 3e^{3x+4y}\cos 5z$, $\quad f_y = 4e^{3x+4y}\cos 5z$, $\quad f_z = -5e^{3x+4y}\sin 5z$.
>   - II rząd (czyste): $f_{xx} = 9e^{3x+4y}\cos 5z$, $\quad f_{yy} = 16e^{3x+4y}\cos 5z$, $\quad f_{zz} = -25e^{3x+4y}\cos 5z$.
>   - II rząd (mieszane): $f_{xy} = f_{yx} = 12e^{3x+4y}\cos 5z$, $\quad f_{xz} = f_{zx} = -15e^{3x+4y}\sin 5z$, $\quad f_{yz} = f_{zy} = -20e^{3x+4y}\sin 5z$.

---

← [[Schemat - Obliczanie pochodnych kierunkowych z definicji|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Badanie różniczkowalności funkcji w punkcie|Następna]] →
