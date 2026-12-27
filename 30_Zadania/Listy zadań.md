---
typ: lista_zadan
tags:
  - analiza3
  - lista_zadan
  - lista1
  - lista2
  - lista3
  - klucz_odpowiedzi
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Zagadnienia na egzamin - Analiza Matematyczna 3 (2027)]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Iloczyn skalarny]]"
  - "[[Schemat - Określanie cech topologicznych zbiorów]]"
  - "[[Schemat - Badanie istnienia granicy funkcji wielu zmiennych]]"
  - "[[Schemat - Znajdowanie ekstremów lokalnych funkcji]]"
  - "[[Schemat - Wyznaczanie ekstremów warunkowych]]"
  - "[[Schemat - Obliczanie całek podwójnych po obszarach normalnych]]"
  - "[[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne]]"
---
# Analiza Matematyczna 3 – Listy zadań

> [!info]- Lista 1: Podzbiory przestrzeni euklidesowej. Funkcje wielu zmiennych
> **1. Uzasadnić, że:**
> - **a)** dla każdego $x \in \mathbb{R}^N$ zachodzi $\|x\| \geqslant 0$ oraz $\|x\| = 0 \iff x = (0, \dots, 0)$,
> - **b)** dla każdego $x \in \mathbb{R}^N$ i $a \in \mathbb{R}$ zachodzi $\|ax\| = \lvert a \rvert \cdot \|x\|$.
>
> **2. Wyznaczyć i narysować w układzie współrzędnych dziedzinę funkcji:**
> - **a)** $f(x, y) = \sqrt{y - x^2}$,
> - **b)** $f(x, y) = \dfrac{x - y}{\ln(1 - x^2 - y^2)}$,
> - **c)** $f(x, y) = \arcsin\sqrt[4]{\dfrac{y}{x}}$,
> - **d)** $f(x, y) = 2 + \dfrac{1}{\sqrt[4]{3 - x^2}} + \dfrac{1}{\sqrt[4]{y^2 - 5}}$.
>
> **3. Znaleźć poziomice wykresów podanych funkcji i na tej podstawie naszkicować wykresy tych funkcji:**
> - **a)** $f(x, y) = x^2 + y^2$,
> - **b)** $f(x, y) = 2 - x^2 - y^2$,
> - **c)** $f(x, y) = x + y - 1$,
> - **d)** $f(x, y) = \dfrac{1}{1 + x^2 + y^2}$,
> - **e)** $f(x, y) = -\sqrt{9 - y^2}$,
> - **f)** $f(x, y) = x^2 - y^2$,
> - **g)** $z = -\sqrt{x^2 + y^2}$.
>
> **4. Naszkicować krzywe o parametryzacjach:**
> - **a)** $r(t) = (2 - 3t, -4t), \quad t \in \left[-\frac{1}{2}, \frac{1}{2}\right]$,
> - **b)** $r(t) = (2\sin t, 2\cos t), \quad t \in [0, 2\pi]$,
> - **c)** $r(t) = (t, t^2), \quad t \in [0, 2]$,
> - **d)** $r(t) = (\cos t, \sin t, t), \quad t \in [0, 4\pi]$.
>
> **5. Podać parametryzację:**
> - **a)** odcinka łączącego punkty $(1, 1)$ i $(3, 4)$,
> - **b)** części okręgu $x^2 + y^2 = 1$ zawartej w trzeciej ćwiartce układu współrzędnych,
> - **c)** fragmentu paraboli $y = 1 - x^2$ pomiędzy punktami $(-1, 0)$ i $(1, 0)$.
>
> **6. Uzasadnić, że:**
> - **a)** $\langle x_1 + x_2, y \rangle = \langle x_1, y \rangle + \langle x_2, y \rangle$,
> - **b)** jeżeli $x, y$ są niezerowymi wektorami oraz $\alpha$ jest kątem między nimi, to $\cos\alpha = \dfrac{\langle x, y \rangle}{\|x\| \cdot \|y\|}$,
> - **c)** $\langle x, y \rangle = \dfrac{\|x + y\|^2 - \|x - y\|^2}{4}$.
>
> **7. Zbadać zbieżność ciągu:**
> - **a)** $(x_n, y_n) = \left(\dfrac{n}{n^2 + 1}, \; \dfrac{(n + 2)(n + 3)}{n^2}\right)$,
> - **b)** $(x_n, y_n) = \left(\sqrt[n]{7n^2 + 3n + 1}, \; \dfrac{\cos(n + 1)}{n^2}\right)$,
> - **c)** $(x_n, y_n) = \left(\sqrt{n^2 + 1}, \; \sqrt{n^2 - 1}\right)$,
> - **d)** $(x_n, y_n) = \left(1 - \dfrac{3^n}{n}, \; \log_{n+1} 2\right)$,
> - **e)** $(x_n, y_n, z_n) = \left(\arcsin\dfrac{2n - 1}{2n}, \; 2\operatorname{arctg}\dfrac{n^2}{n^2 + 1}, \; \dfrac{2^n}{3^n + 5^n}\right)$,
> - **f)** $(x_n, y_n, z_n, t_n) = \left(\sqrt[n]{n}, \; \sqrt[2n]{n}, \; (-1)^n + (-1)^{n+1}, \; \dfrac{\lfloor n/3 \rfloor + \lfloor n/6 \rfloor}{n}\right)$.
>
> **8. Określić, czy podane zbiory są otwarte, domknięte, zwarte:**
> - **a)** $D = (0, 1) \times (1, 2)$,
> - **b)** $D = \{(x, y) \in \mathbb{R}^2 : 1 \leqslant x^2 + y^2 \leqslant 4\}$,
> - **c)** $D = \{(x, y) \in \mathbb{R}^2 : \lvert x \rvert \leqslant 1, \; \lvert y \rvert \geqslant 2\}$,
> - **d)** $D = \{(x, y) \in \mathbb{R}^2 : 2x \leqslant x^2 + y^2 \leqslant 4x\}$,
> - **e)** $D = [0, 1] \times [0, 1] \times [0, 1]$,
> - **f)** $D = \{(x, y, z) \in \mathbb{R}^3 : z \geqslant x^2 + y^2, \; z \leqslant 9\}$,
> - **g)** $D = \{(x, y, z) \in \mathbb{R}^3 : \lvert x \rvert + \lvert y \rvert + \lvert z \rvert = 2\}$,
> - **h)** $D = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 < 4, \; z \geqslant -3\}$.
>
> ---
> *Granice funkcji wielu zmiennych, ciągłość*
>
> **9. Zbadać istnienie granicy funkcji $f: \mathbb{R}^2 \to \mathbb{R}$:**
> - **a)** $f(x, y) = \dfrac{17 - xy}{x^2 + y^2}$ w punkcie $(3, 4)$,
> - **b)** $f(x, y) = \dfrac{xy}{x^2 + y^2}$ w punkcie $(0, 0)$,
> - **c)** $f(x, y) = (x + y)\sin\dfrac{1}{x}\sin\dfrac{1}{y}$ w punkcie $(0, 0)$,
> - **d)** $f(x, y) = \dfrac{x^4 + y^4}{x^2 + y^2}$ w punkcie $(0, 0)$,
> - **e)** $f(x, y) = \dfrac{\sqrt{25 + x^2 + y^2} - 5}{x^2 + y^2}$ w punkcie $(0, 0)$,
> - **f)** $f(x, y) = \dfrac{x + y}{x^2 - xy + y^2}$ w punkcie $(+\infty, +\infty)$.
>
> **10. Zbadać ciągłość funkcji $f: \mathbb{R}^2 \to \mathbb{R}$, gdzie:**
> - **a)** $f(x, y) = \begin{cases} \frac{x^2 y^2}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$
> - **b)** $f(x, y) = \begin{cases} \frac{\sin(x - y)^2}{x - y} & \text{dla } x \neq y \\ 0 & \text{dla } x = y \end{cases}$
> - **c)** $f(x, y) = \begin{cases} \frac{\sqrt{1 + x^2} - \sqrt{1 + y^2}}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ \frac{1}{2} & \text{dla } (x, y) = (0, 0) \end{cases}$
> - **d)** $f(x, y) = \begin{cases} \sqrt{x^2 + y^2} & \text{dla } x \geqslant 0 \\ 2 & \text{dla } x < 0 \end{cases}$
>
> **11. Wyznaczyć wartość parametru $a$ tak, aby podana funkcja była ciągła:**
> $$f(x, y) = \begin{cases} \frac{x^2 y^4}{x^2 + y^8} & \text{dla } (x, y) \neq (0, 0) \\ a & \text{dla } (x, y) = (0, 0) \end{cases}$$

> [!info]- Lista 2: Pochodne kierunkowe i cząstkowe, różniczkowalność, ekstrema
> **1. Zbadać istnienie pochodnej kierunkowej funkcji $f$ w punkcie $(x_0, y_0)$ w kierunku wektora $h$:**
> - **a)** $f(x, y) = x^2 + xy + y^2, \quad (x_0, y_0) = (1, 1), \quad h = (3, 2)$,
> - **b)** $f(x, y) = \sqrt{x^2 + y^2}, \quad (x_0, y_0) = (0, 0), \quad h = \left(\dfrac{\sqrt{2}}{2}, \dfrac{\sqrt{2}}{2}\right)$.
>
> **2. Korzystając z definicji, obliczyć (o ile istnieją) pochodne cząstkowe w punkcie $(x_0, y_0)$:**
> - **a)** $f(x, y) = \sqrt{x^4 + y^4}, \quad (x_0, y_0) = (0, 0)$,
> - **b)** $f(x, y) = \sqrt{x^2 + y^2}, \quad (x_0, y_0) = (0, 0)$,
> - **c)** $f(x, y) = \dfrac{y}{x}, \quad (x_0, y_0) = (1, 1)$.
>
> **3. Wyznaczyć pochodne cząstkowe:**
> - **a)** $f(x, y) = 4x^3 y + 5xy^2 - 4xy + 17y + 3$,
> - **b)** $f(x, y) = \sin^2(2y) + 5\cos(x - y)$,
> - **c)** $f(x, y) = \operatorname{arctg}\dfrac{x + y}{1 - xy}$,
> - **d)** $f(x, y, z) = x^2 y^3 z + 3xyz + 3xz^2 + 5$,
> - **e)** $f(x, y, z) = e^{x^2 yz} \cdot \sin(xy^3 z^2)$,
> - **f)** $f(x, y, z) = x^{y^z}$,
> - **g)** $f(x, y) = \begin{cases} e^{-\frac{1}{x^2 + y^2}} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$
>
> **4. Obliczyć pochodne cząstkowe drugiego rzędu funkcji:**
> - **a)** $f(x, y) = xy + \dfrac{x^2}{y^3}$,
> - **b)** $f(x, y, z) = e^{3x + 4y}\cos 5z$.
>
> **5. Zbadać różniczkowalność funkcji $f$ w punkcie $(x_0, y_0)$:**
> - **a)** $f(x, y) = x^3 + y^3$ w punkcie $(1, 1)$,
> - **b)** $f(x, y) = \sqrt{x^2 + y^2}$ w punkcie $(x_0, y_0) = (0, 0)$,
> - **c)** $f(x, y) = \begin{cases} \frac{x^4 + y^4}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$ w punkcie $(x_0, y_0) = (0, 0)$,
> - **d)** $f(x, y) = \begin{cases} \frac{xy(x + y)}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$ w punkcie $(x_0, y_0) = (0, 0)$.
>
> **6. Obliczyć, wykorzystując pochodną w punkcie, pochodne kierunkowe podanych funkcji w punkcie $(x_0, y_0)$ (lub $(x_0, y_0, z_0)$) w kierunku wektora $h$:**
> - **a)** $f(x, y) = \sin x \cos y, \quad (x_0, y_0) = (0, \pi), \quad h = \left(-\dfrac{1}{2}, \dfrac{\sqrt{3}}{2}\right)$,
> - **b)** $f(x, y, z) = \dfrac{z - x}{z + y}, \quad (x_0, y_0, z_0) = (1, 0, -3), \quad h = \left(-\dfrac{6}{7}, \dfrac{3}{7}, -\dfrac{2}{7}\right)$.
>
> **7. Wyznaczyć macierz Hessa funkcji $f(x, y) = \operatorname{arctg}\dfrac{x}{y}$ w punkcie $(1, 1)$.**
>
> **8. Znaleźć ekstrema lokalne funkcji $f$ danej wzorem:**
> - **a)** $f(x, y) = x^2 + y^2 - 4x + 6y$,
> - **b)** $f(x, y) = x^4 + y^4 - 2x^2 - 2y^2 + 4xy$,
> - **c)** $f(x, y) = 3xy - x^3 - y^3$,
> - **d)** $f(x, y) = 10xy e^{-(x^2 + y^2)}$,
> - **e)** $f(x, y) = x + y \ln x$,
> - **f)** $f(x, y, z) = x + \dfrac{y^2}{2x} + \dfrac{z^2}{y} + \dfrac{2}{z}$,
> - **g)** $f(x, y, z) = -2x^2 - y^2 - z^2 + 4xy + x - 4z + 1$.
>
> **9. Wyznaczyć wartość najmniejszą i największą:**
> - **a)** funkcji $f(x, y) = 2 + 2x + 4y - x^2 - y^2$ na trójkącie ograniczonym prostymi $x = 0$, $y = 0$, $y = 9 - x$,
> - **b)** funkcji $f(x, y) = (4x - x^2)\cos y$ na prostokącie $1 \leqslant x \leqslant 3, \; -\frac{\pi}{4} \leqslant y \leqslant \frac{\pi}{4}$,
> - **c)** funkcji $f(x, y) = x^2 + 2y^2 + xy$ na zbiorze $D = \{(x, y) \in \mathbb{R}^2 : \lvert x \rvert + \lvert y \rvert \leqslant 4\}$,
> - **d)** funkcji $f(x, y) = \sin x + \sin y + \sin(x + y)$ na zbiorze $D = \left[0, \frac{\pi}{2}\right] \times \left[0, \frac{\pi}{2}\right]$.
>
> **10. Rozłożyć liczbę $8$ na sumę czterech liczb nieujemnych tak, aby suma ich kwadratów była najmniejsza.**
>
> **11. Firma kurierska akceptuje tylko opakowania prostopadłościenne, których suma długości wszystkich krawędzi nie przekracza $270\text{ cm}$. Wyznaczyć takie wymiary opakowania, aby ich suma wynosiła dokładnie $270\text{ cm}$, a objętość była możliwie największa. Podać tę objętość. Uzasadnić, że jest to maksymalna możliwa objętość spośród wszystkich opakowań dopuszczanych przez tę firmę.**
>
> **12. Znaleźć punkt na płaszczyźnie $3x + 2y + z = 6$, który jest najbliżej początku układu współrzędnych.**
>
> **13. Wyznaczyć ekstrema warunkowe funkcji:**
> - **a)** $f(x, y) = x^2 + y^2$ przy warunku $3y - 5x = 0$,
> - **b)** $f(x, y) = xy$ przy warunku $x^2 + y^2 = 8$,
> - **c)** $f(x, y) = x^2 - y^2$ przy warunku $x^2 + y^2 = 4$,
> - **d)** $f(x, y, z) = x + y + z + 1$ na elipsoidzie $x^2 + y^2 + 4z^2 = 4$,
> - **e)** $f(x, y, z) = x^2 + y^2 + z^2$ przy warunkach $x^2 + y^2 + z - 1 = 0$, $x^2 + 2y^2 + 3z - 6 = 0$.
>
> **14. Spośród wszystkich trójkątów o danym obwodzie $2p$ znaleźć ten, który ma największe pole.** *Wskazówka: skorzystaj ze wzoru Herona $P = \sqrt{p(p - a)(p - b)(p - c)}$.*

> [!info]- Lista 3: Całki funkcji wielu zmiennych
> **1. Obliczyć całki:**
> - **1)** $\iint_R \dfrac{x}{y^2}\,dx\,dy$, gdzie $R = [1, 2] \times [4, 6]$,
> - **2)** $\iint_R y^3 e^{x^2}\,dx\,dy$, gdzie $R = [0, 2] \times [-1, 1]$,
> - **3)** $\iint_R \sin(x - 2y)\,dx\,dy$, gdzie $R = [0, \pi] \times \left[-\frac{\pi}{2}, 0\right]$,
> - **4)** $\iiint_R \dfrac{1}{\sqrt{x + y + z + 1}}\,dx\,dy\,dz$, gdzie $R = [0, 1] \times [0, 2] \times [0, 3]$.
>
> **2. Obliczyć całkę $\iint_D f(x, y)\,dx\,dy$, gdzie:**
> - **1)** $f(x, y) = x^2 + y$, a $D$ jest zbiorem ograniczonym prostą $x + y = 1$ oraz osiami układu współrzędnych,
> - **2)** $f(x, y) = 3 + 2y$, a $D = \{(x, y) : y \geqslant 0, \; x^2 + y^2 \leqslant 1\}$,
> - **3)** $f(x, y) = 15x$, a $D$ jest zbiorem ograniczonym prostą $y = -x + 2$, osią $Ox$ oraz krzywą $y = \sqrt{x}$,
> - **4)** $f(x, y) = x + 2y$, a $D$ jest trójkątem o wierzchołkach $(0, 0)$, $(4, 2)$, $(2, 4)$,
> - **5)** $f(x, y) = x^2 + y$, a $D$ jest ograniczony parabolami $y = 2x^2$ i $y = x^2 + 1$.
>
> **3. Obliczyć całkę $\iiint_V f(x, y, z)\,dx\,dy\,dz$, gdzie:**
> - **1)** $f(x, y, z) = x + y + z$, a $V$ jest czworościanem ograniczonym płaszczyznami $x = 0$, $y = 0$, $z = 0$, $x + y + z = 1$,
> - **2)** $f(x, y, z) = 3z^2 + 1$, a $V$ jest kulą $x^2 + y^2 + z^2 \leqslant 1$,
> - **3)** $f(x, y, z) = z\sqrt{x^2 + y^2}$, a $V$ jest obszarem ograniczonym paraboloidą $x^2 + y^2 = 2z$ i płaszczyzną $z = 3$,
> - **4)** $f(x, y, z) = xyz$, a $V$ jest ograniczony przez $y \geqslant x^2$, $x \geqslant y^2$, $0 \leqslant z \leqslant xy$,
> - **5)** $f(x, y, z) = \sqrt{x}$, a $V$ jest ograniczony przez $0 \leqslant x \leqslant 4$, $0 \leqslant y \leqslant \pi$, $0 \leqslant z \leqslant \sin y$.
>
> **4. Obliczyć całkę $\iint_D f(x, y)\,dx\,dy$, gdzie:**
> - **1)** $f(x, y) = x$, a $D$ jest ograniczony górną połową okręgu $x^2 + y^2 = 1$ oraz osią $Ox$,
> - **2)** $f(x, y) = \dfrac{1}{x^2 + y^2}$, a $D$ leży w półpłaszczyźnie $x \geqslant 0$ i jest ograniczony okręgami $x^2 + y^2 = 1$ i $x^2 + y^2 = 9$,
> - **3)** $f(x, y) = x^2 + y^2$, a $D$ jest określony przez $x^2 + y^2 - 2y \leqslant 0$,
> - **4)** $f(x, y) = \sqrt{x^2 + y^2}$, a $D$ jest ograniczony okręgiem $x^2 + y^2 = 2x$,
> - **5)** $f(x, y) = y\sqrt{x^2 + y^2}$, a $D$ leży w półpłaszczyźnie $y \geqslant -x$ oraz jest ograniczony okręgiem $x^2 + y^2 - 2y = 0$,
> - **6)** $f(x, y) = \cos\sqrt{x^2 + y^2}$, a zbiór $D$ jest ograniczony okręgami $x^2 + y^2 = \dfrac{\pi^2}{36}$ i $x^2 + y^2 = \dfrac{\pi^2}{4}$.
>
> **5. Obliczyć całkę $\iiint_V f(x, y, z)\,dx\,dy\,dz$, gdzie:**
> - **1)** $f(x, y, z) = \dfrac{1}{x^2 + y^2 + z^2 + 1}$, a $V$ jest kulą $x^2 + y^2 + z^2 \leqslant 1$,
> - **2)** $f(x, y, z) = x^2 + y^2$, a $V$ jest zbiorem punktów spełniających warunek $\sqrt{x^2 + y^2} \leqslant z \leqslant 1$,
> - **3)** $f(x, y, z) = x^2$, a $V$ jest zbiorem punktów spełniających warunek $0 \leqslant z \leqslant 9 - x^2 - y^2$.
>
> **6. Obliczyć pole obszaru:**
> - **a)** ograniczonego parabolą $y = x^2$, hiperbolą $xy = -1$ oraz prostą $y = 4$,
> - **b)** leżącego w części płaszczyzny ograniczonej nierównością $y \geqslant \lvert x \rvert$ i ograniczonego przez $x^2 + y^2 - 2y = 0$,
> - **c)** ograniczonego krzywą o równaniu $(x^2 + y^2)^3 = 4(x^4 + y^4)$.
>
> **7. Obliczyć objętość:**
> - **a)** bryły ograniczonej płaszczyznami $2y + z - 6 = 0$, $x = 0$, $x = 4$, $y = 0$, $y = 2$, $z = 0$,
> - **b)** obszaru ograniczonego przez $z = 1 - x^2 - y^2$ oraz $z = 1 - y$,
> - **c)** obszaru $V$ wyciętego powierzchnią $x^2 + y^2 = Ry$ ze zbioru danego przez $x^2 + y^2 + z^2 \leqslant R^2$.
>
> **8. Obliczyć pole powierzchni będącej częścią powierzchni $z^2 = x^2 + y^2$ ograniczonej płaszczyznami $z = 1$ i $z = 5$.**

---

## Klucz odpowiedzi

> [!success]- Lista 1 – Zadania 1–5 (Norma, dziedziny, poziomice, parametryzacja)
> - **Zad. 1:** dowód z definicji normy (zob. [[Definicja - Norma wektora i jej własności]]).
> - **Zad. 2 (Dziedziny):**
>   - **a)** $D_f = \{(x, y) \in \mathbb{R}^2 : y \geqslant x^2\}$ (nad parabolą wraz z brzegiem),
>   - **b)** $D_f = \{(x, y) \in \mathbb{R}^2 : 0 < x^2 + y^2 < 1\}$ (wnętrze koła bez okręgu i bez $(0, 0)$),
>   - **c)** $D_f = \{(x, y) \in \mathbb{R}^2 : (x > 0 \land 0 \leqslant y \leqslant x) \lor (x < 0 \land x \leqslant y \leqslant 0)\}$ (kliny w I i III ćw. z brzegiem ciągłym, bez $(0, 0)$),
>   - **d)** $D_f = \{(x, y) \in \mathbb{R}^2 : -\sqrt{3} < x < \sqrt{3} \land (y < -\sqrt{5} \lor y > \sqrt{5})\}$.
> - **Zad. 3 (Poziomice i wykresy 3D):**
>   - **a)** okręgi $x^2 + y^2 = c$ ($c > 0$), punkt $(0,0)$ ($c = 0$) $\to$ paraboloida obrotowa w górę,
>   - **b)** okręgi $x^2 + y^2 = 2 - c$ ($c < 2$), punkt $(0,0)$ ($c = 2$) $\to$ odwrócona paraboloida obrotowa,
>   - **c)** proste $y = -x + c + 1$ ($c \in \mathbb{R}$) $\to$ płaszczyzna ukośna,
>   - **d)** okręgi $x^2 + y^2 = \frac{1-c}{c}$ ($0 < c < 1$), punkt $(0,0)$ ($c = 1$) $\to$ powierzchnia dzwonowata nad $OXY$,
>   - **e)** proste $y = \pm\sqrt{9 - c^2}$ ($c \in [-3, 0]$) $\to$ dolna połowa walca o promieniu $3$ wzdłuż $OX$,
>   - **f)** hiperbole $x^2 - y^2 = c$ ($c \neq 0$), proste $y = \pm x$ ($c = 0$) $\to$ paraboloida hiperboliczna (siodło),
>   - **g)** okręgi $x^2 + y^2 = c^2$ ($c < 0$), punkt $(0,0)$ ($c = 0$) $\to$ dolna powłoka stożka kołowego.
> - **Zad. 4 (Szkic krzywych):**
>   - **a)** odcinek od $\left(\frac{7}{2}, 2\right)$ do $\left(\frac{1}{2}, -2\right)$,
>   - **b)** pełny okrąg o środku $(0, 0)$ i promieniu $2$ (start w $(0, 2)$, ruch zgodny ze wskazówkami zegara),
>   - **c)** łuk paraboli $y = x^2$ od $(0, 0)$ do $(2, 4)$,
>   - **d)** dwa pełne zwoje linii śrubowej na walcu $x^2 + y^2 = 1$ od $(1, 0, 0)$ do $(1, 0, 4\pi)$.
> - **Zad. 5 (Parametryzacje):**
>   - **a)** $r(t) = (1 + 2t, \; 1 + 3t), \quad t \in [0, 1]$,
>   - **b)** $r(t) = (\cos t, \; \sin t), \quad t \in \left[\pi, \frac{3\pi}{2}\right]$,
>   - **c)** $r(t) = (t, \; 1 - t^2), \quad t \in [-1, 1]$.

> [!success]- Lista 1 – Zadania 6–11 (Iloczyn skalarny, ciągi, zbiory, granice i ciągłość)
> - **Zad. 6:** dowody z własności sumy i tw. cosinusów (zob. [[Definicja - Iloczyn skalarny]]).
> - **Zad. 7 (Zbieżność ciągów):**
>   - **a)** zbieżny do $(0, 1)$,
>   - **b)** zbieżny do $(1, 0)$,
>   - **c)** rozbieżny ($x_n, y_n \to +\infty$),
>   - **d)** rozbieżny ($x_n \to -\infty, \; y_n \to 0$),
>   - **e)** zbieżny do $\left(\frac{\pi}{2}, \frac{\pi}{2}, 0\right)$,
>   - **f)** zbieżny do $\left(1, 1, 0, \frac{1}{2}\right)$.
> - **Zad. 8 (Cechy topologiczne):**
>   - **a)** otwarty, niedomknięty, niezwarty (ograniczony),
>   - **b)** nieotwarty, domknięty, **zwarty**,
>   - **c)** nieotwarty, domknięty, niezwarty (nieograniczony),
>   - **d)** nieotwarty, domknięty, **zwarty**,
>   - **e)** nieotwarty, domknięty, **zwarty**,
>   - **f)** nieotwarty, domknięty, **zwarty**,
>   - **g)** nieotwarty, domknięty, **zwarty**,
>   - **h)** nieotwarty, niedomknięty, niezwarty (nieograniczony).
> - **Zad. 9 (Granice):**
>   - **a)** $\frac{1}{5}$, $\quad$ **b)** nie istnieje, $\quad$ **c)** $0$, $\quad$ **d)** $0$, $\quad$ **e)** $\frac{1}{10}$, $\quad$ **f)** $0$.
> - **Zad. 10 (Ciągłość):**
>   - **a)** ciągła w $\mathbb{R}^2$,
>   - **b)** ciągła w $\mathbb{R}^2$,
>   - **c)** ciągła w $\mathbb{R}^2 \setminus \{(0, 0)\}$ (nieciągła w $(0, 0)$),
>   - **d)** ciągła w $\mathbb{R}^2 \setminus \{(0, y) : y \in \mathbb{R} \setminus \{-2, 2\}\}$ (na osi $OY$ ciągła tylko w $(0, 2)$ i $(0, -2)$).
> - **Zad. 11:** $a = 0$.

> [!success]- Lista 2 – Zadania 1–7 (Pochodne kierunkowe, cząstkowe, różniczkowalność, hesjan)
> - **Zad. 1:** **a)** istnieje i wynosi $15$ *(dla wersora $\hat{h}$: $\frac{15}{\sqrt{13}}$)*; **b)** nie istnieje ($1 \neq -1$).
> - **Zad. 2:** **a)** $f_x(0, 0) = 0, \; f_y(0, 0) = 0$; **b)** obie nie istnieją; **c)** $f_x(1, 1) = -1, \; f_y(1, 1) = 1$.
> - **Zad. 3 (Pochodne cząstkowe I rzędu):**
>   - **a)** $f_x = 12x^2 y + 5y^2 - 4y$, $\quad f_y = 4x^3 + 10xy - 4x + 17$,
>   - **b)** $f_x = -5\sin(x - y)$, $\quad f_y = 2\sin(4y) + 5\sin(x - y)$,
>   - **c)** $f_x = \dfrac{1}{1 + x^2}$, $\quad f_y = \dfrac{1}{1 + y^2}$,
>   - **d)** $f_x = 2xy^3 z + 3yz + 3z^2$, $\quad f_y = 3x^2 y^2 z + 3xz$, $\quad f_z = x^2 y^3 + 3xy + 6xz$,
>   - **e)** $f_x = e^{x^2 yz}\big(2xyz\sin(xy^3 z^2) + y^3 z^2\cos(xy^3 z^2)\big)$,
>     $f_y = e^{x^2 yz}\big(x^2 z\sin(xy^3 z^2) + 3xy^2 z^2\cos(xy^3 z^2)\big)$,
>     $f_z = e^{x^2 yz}\big(x^2 y\sin(xy^3 z^2) + 2xy^3 z\cos(xy^3 z^2)\big)$,
>   - **f)** $f_x = y^z x^{y^z - 1}$, $\quad f_y = x^{y^z} \ln x \cdot z y^{z-1}$, $\quad f_z = x^{y^z} \ln x \cdot y^z \ln y$,
>   - **g)** $f_x(x, y) = \dfrac{2x}{(x^2+y^2)^2}e^{-\frac{1}{x^2+y^2}}$ dla $(x,y) \neq (0,0)$ oraz $0$ w $(0,0)$ *(analogicznie $f_y$ z $2y$ w liczniku)*.
> - **Zad. 4 (Pochodne II rzędu):**
>   - **a)** $f_{xx} = \dfrac{2}{y^3}$, $\; f_{yy} = \dfrac{12x^2}{y^5}$, $\; f_{xy} = f_{yx} = 1 - \dfrac{6x}{y^4}$,
>   - **b)** $f_{xx} = 9e^{3x+4y}\cos 5z$, $\; f_{yy} = 16e^{3x+4y}\cos 5z$, $\; f_{zz} = -25e^{3x+4y}\cos 5z$,
>     $f_{xy} = f_{yx} = 12e^{3x+4y}\cos 5z$, $\; f_{xz} = f_{zx} = -15e^{3x+4y}\sin 5z$, $\; f_{yz} = f_{zy} = -20e^{3x+4y}\sin 5z$.
> - **Zad. 5 (Różniczkowalność):** **a)** tak; **b)** nie; **c)** tak; **d)** nie.
> - **Zad. 6:** **a)** $\dfrac{1}{2}$; **b)** $-\dfrac{8}{63}$.
> - **Zad. 7:** $H_f(1, 1) = \begin{bmatrix} -\frac{1}{2} & 0 \\ 0 & \frac{1}{2} \end{bmatrix}$.

> [!success]- Lista 2 – Zadania 8–14 (Ekstrema lokalne, globalne, warunkowe i zadania z treścią)
> - **Zad. 8 (Ekstrema lokalne):**
>   - **a)** minimum lokalne właściwe w $(2, -3)$ równe $-13$,
>   - **b)** w $(0, 0)$ brak ekstremum (siodło); minima lokalne właściwe w $(\sqrt{2}, -\sqrt{2})$ i $(-\sqrt{2}, \sqrt{2})$ równe $-8$,
>   - **c)** w $(0, 0)$ brak ekstremum (siodło); maksimum lokalne właściwe w $(1, 1)$ równe $1$,
>   - **d)** w $(0, 0)$ brak ekstremum; maksima lokalne właściwe w $\left(\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2}\right)$ i $\left(-\frac{\sqrt{2}}{2}, -\frac{\sqrt{2}}{2}\right)$ równe $\frac{5}{e}$; minima lokalne właściwe w $\left(\frac{\sqrt{2}}{2}, -\frac{\sqrt{2}}{2}\right)$ i $\left(-\frac{\sqrt{2}}{2}, \frac{\sqrt{2}}{2}\right)$ równe $-\frac{5}{e}$,
>   - **e)** punkt stacjonarny $(1, -1)$ jest punktem siodłowym ($\det H_f(1, -1) = -1 < 0$) $\implies$ brak ekstremów lokalnych,
>   - **f)** minimum lokalne właściwe w $\left(2^{-7/8}, 2^{-3/8}, 2^{-1/8}\right)$ równe $4\sqrt[8]{2}$; maksimum lokalne właściwe w $\left(-2^{-7/8}, -2^{-3/8}, -2^{-1/8}\right)$ równe $-4\sqrt[8]{2}$,
>   - **g)** w $\left(-\frac{1}{4}, -\frac{1}{2}, -2\right)$ znaki minorów $(-, -, +)$ $\implies$ brak ekstremów lokalnych.
> - **Zad. 9 (Wartość najmniejsza i największa):**
>   - **a)** $f_{\max} = 7$ w $(1, 2)$; $\quad f_{\min} = -61$ w $(9, 0)$,
>   - **b)** $f_{\max} = 4$ w $(2, 0)$; $\quad f_{\min} = \frac{3\sqrt{2}}{2}$ w $\left(1, \pm\frac{\pi}{4}\right)$ oraz $\left(3, \pm\frac{\pi}{4}\right)$,
>   - **c)** $f_{\min} = 0$ w $(0, 0)$; $\quad f_{\max} = 32$ w $(0, 4)$ i $(0, -4)$,
>   - **d)** $f_{\min} = 0$ w $(0, 0)$; $\quad f_{\max} = \frac{3\sqrt{3}}{2}$ w $\left(\frac{\pi}{3}, \frac{\pi}{3}\right)$.
> - **Zad. 10:** podział $2 + 2 + 2 + 2$ (najmniejsza suma kwadratów równa $16$).
> - **Zad. 11:** sześcian o wymiarach $22{,}5\text{ cm} \times 22{,}5\text{ cm} \times 22{,}5\text{ cm}$ ($\frac{45}{2}\text{ cm}$), objętość $V_{\max} = 11\,390{,}625\text{ cm}^3$ ($\frac{91\,125}{8}\text{ cm}^3$).
> - **Zad. 12:** punkt $P_0 = \left(\dfrac{9}{7}, \dfrac{6}{7}, \dfrac{3}{7}\right)$.
> - **Zad. 13 (Ekstrema warunkowe):**
>   - **a)** minimum warunkowe równe $0$ w punkcie $(0, 0)$,
>   - **b)** maksima warunkowe równe $4$ w $(2, 2)$ i $(-2, -2)$; minima warunkowe równe $-4$ w $(2, -2)$ i $(-2, 2)$,
>   - **c)** maksima warunkowe równe $4$ w $(2, 0)$ i $(-2, 0)$; minima warunkowe równe $-4$ w $(0, 2)$ i $(0, -2)$,
>   - **d)** maksimum warunkowe równe $4$ w $\left(\frac{4}{3}, \frac{4}{3}, \frac{1}{3}\right)$; minimum warunkowe równe $-2$ w $\left(-\frac{4}{3}, -\frac{4}{3}, -\frac{1}{3}\right)$,
>   - **e)** brak ekstremów — po wyeliminowaniu $z$ z układu warunków dostajemy $3(x^2 + y^2 + z - 1) - (x^2 + 2y^2 + 3z - 6) = 0 \iff 2x^2 + y^2 = -3$, więc zbiór ograniczeń $H = \emptyset$.
> - **Zad. 14:** trójkąt równoboczny o boku $a = b = c = \dfrac{2}{3}p$ (największe pole $P_{\max} = \dfrac{\sqrt{3}}{9}p^2$).

> [!success]- Lista 3 – Zadania 1–4 (Kostki, obszary normalne, całki potrójne, biegunowe)
> - **Zad. 1 (Całki na kostkach):**
>   - **1.1)** $\dfrac{1}{8}$,
>   - **1.2)** $0$ *(nieparzystość $y^3$ na $[-1, 1]$)*,
>   - **1.3)** $0$,
>   - **1.4)** $\dfrac{8}{15}\left(49\sqrt{7} - 36\sqrt{6} - 25\sqrt{5} + 9\sqrt{3} + 4\sqrt{2} - 1\right)$.
> - **Zad. 2 (Całki podwójne po obszarach normalnych):**
>   - **2.1)** $\dfrac{1}{4}$,
>   - **2.2)** $\dfrac{3\pi}{2} + \dfrac{4}{3}$,
>   - **2.3)** $16$,
>   - **2.4)** $36$,
>   - **2.5)** $\dfrac{4}{3}$.
> - **Zad. 3 (Całki potrójne):**
>   - **3.1)** $\dfrac{1}{8}$,
>   - **3.2)** $\dfrac{32\pi}{15}$,
>   - **3.3)** $\dfrac{72\sqrt{6}\pi}{7}$,
>   - **3.4)** $\dfrac{1}{96}$,
>   - **3.5)** $\dfrac{32}{3}$.
> - **Zad. 4 (Całki podwójne – współrzędne biegunowe):**
>   - **4.1)** $0$,
>   - **4.2)** $\pi \ln 3$,
>   - **4.3)** $\dfrac{3\pi}{2}$,
>   - **4.4)** $\dfrac{32}{9}$,
>   - **4.5)** $\dfrac{64 + 43\sqrt{2}}{30}$,
>   - **4.6)** $\dfrac{5\pi^2}{6} - \pi\sqrt{3}$.

> [!success]- Lista 3 – Zadania 5–8 (Walcowe, sferyczne, pola, objętości, pole powierzchni)
> - **Zad. 5 (Całki potrójne – sferyczne i walcowe):**
>   - **5.1)** $4\pi - \pi^2$,
>   - **5.2)** $\dfrac{\pi}{10}$,
>   - **5.3)** $\dfrac{243\pi}{4}$.
> - **Zad. 6 (Pola obszarów 2D):**
>   - **a)** $\dfrac{14}{3} - 2\ln 2$ *(dla obszaru normalnego w II ćw.: $1 \leqslant y \leqslant 4, \; -\sqrt{y} \leqslant x \leqslant -\frac{1}{y}$; dopełniająca część wewnątrz paraboli ma pole $6 + 2\ln 2$)*,
>   - **b)** $\dfrac{\pi}{2} + 1$,
>   - **c)** $3\pi$.
> - **Zad. 7 (Objętości brył 3D):**
>   - **a)** $32$,
>   - **b)** $\dfrac{\pi}{32}$,
>   - **c)** $\dfrac{2R^3}{9}(3\pi - 4) = \left(\dfrac{2\pi}{3} - \dfrac{8}{9}\right)R^3$.
> - **Zad. 8 (Pole powierzchni stożka):** $24\sqrt{2}\pi$.

---

← [[Zestawienie - Kontrprzykłady i ściągawka egzaminacyjna|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadania - Analiza wektorowa (całki krzywoliniowe i powierzchniowe)|Następna]] →
