---
typ: definicja
tags:
  - analiza3
  - definicja
  - przestrzen_Rn
  - przestrzen_euklidesowa
  - algebra_liniowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Iloczyn skalarny]]"
  - "[[Definicja - Zbieżność ciągów w przestrzeni euklidesowej]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
---
# Definicja - Przestrzeń euklidesowa RN

> [!abstract] $\mathbb{R}^N$ jako przestrzeń wektorowa z iloczynem skalarnym i normą euklidesową
> Niech $N \in \mathbb{N}_+$. Zbiór uporządkowanych $N$-tek liczb rzeczywistych:
> $$\mathbb{R}^N = \left\{ x = (x_1, x_2, \dots, x_N) : x_1, x_2, \dots, x_N \in \mathbb{R} \right\}$$
> wyposażony w działania **dodawania wektorów** oraz **mnożenia przez skalar** $\alpha \in \mathbb{R}$ (wykonywane po współrzędnych):
> $$x + y = (x_1 + y_1, \, x_2 + y_2, \, \dots, \, x_N + y_N), \qquad \alpha x = (\alpha x_1, \, \alpha x_2, \, \dots, \, \alpha x_N)$$
> tworzy $N$-wymiarową **przestrzeń wektorową nad $\mathbb{R}$** z wektorem zerowym $\theta = \vec{0} = (0, \dots, 0)$ i wektorem przeciwnym $-x = (-x_1, \dots, -x_N)$.
>
> **Przestrzenią euklidesową** nazywamy przestrzeń wektorową $\mathbb{R}^N$ wyposażoną w standardowy [[Definicja - Iloczyn skalarny|iloczyn skalarny]] $\langle x, y \rangle = \sum_{i=1}^{N} x_i y_i$ oraz indukowaną przez niego [[Definicja - Norma wektora i jej własności|normę euklidesową]] $\|x\| = \sqrt{\langle x, x \rangle} = \sqrt{\sum_{i=1}^{N} x_i^2}$ i **metrykę (odległość) euklidesową**:
> $$d(x, y) = \|x - y\| = \sqrt{\sum_{i=1}^{N} (x_i - y_i)^2}$$

> [!info] Struktura przestrzeni euklidesowej i baza kanoniczna
> - **Baza kanoniczna (standardowa):** wektory $e_1 = (1, 0, \dots, 0)$, $e_2 = (0, 1, \dots, 0)$, $\dots$, $e_N = (0, \dots, 0, 1)$ tworzą bazę ortonormalną ($\langle e_i, e_j \rangle = \delta_{ij}$), a każdy wektor zapisuje się jednoznacznie jako $x = \sum_{i=1}^{N} x_i e_i$.
> - **Aksjomaty metryki $d(x, y) = \|x - y\|$:**
>   1. $d(x, y) \geqslant 0$ oraz $d(x, y) = 0 \iff x = y$,
>   2. symetria: $d(x, y) = d(y, x)$,
>   3. nierówność trójkąta: $d(x, z) \leqslant d(x, y) + d(y, z)$.
> - **Kluczowe oszacowanie współrzędnych przez normę:** dla każdego $k \in \{1, \dots, N\}$ zachodzi:
>   $$\lvert x_k \rvert \leqslant \|x\| \leqslant \sum_{i=1}^{N} \lvert x_i \rvert \leqslant \sqrt{N} \cdot \max_{1 \leqslant i \leqslant N} \lvert x_i \rvert$$
> - **Zupełność przestrzeni $\mathbb{R}^N$:** każdy ciąg Cauchy'ego w $\mathbb{R}^N$ jest zbieżny do granicy w $\mathbb{R}^N$ (wynika z zupełności $\mathbb{R}$ i zbieżności po współrzędnych).

> [!warning] Pułapki egzaminacyjne
> - **Punkt vs wektor:** w Analizie 3 elementy $\mathbb{R}^N$ traktujemy zamiennie jako punkty (np. $P_0 = (x_0, y_0)$) oraz wektory wodzące (np. kierunek $h \in \mathbb{R}^N$ w pochodnej kierunkowej) — rozróżniaj rolę punktu zaczepienia od wektora przyrostu $h$.
> - **Równoważność norm w $\mathbb{R}^N$:** na przestrzeni skończenie wymiarowej $\mathbb{R}^N$ wszystkie normy (np. euklidesowa $\|x\|_2$, taksówkowa $\|x\|_1 = \sum |x_i|$, maksimum $\|x\|_\infty = \max |x_i|$) generują tę samą zbieżność i te same zbiory otwarte/domknięte/zwarte, lecz tylko norma euklidesowa pochodzi od standardowego iloczynu skalarnego (spełnia tożsamość równoległoboku).

> [!tip]- Po ludzku (intuicja)
> Przestrzeń $\mathbb{R}^N$ to po prostu nasza zwykła płaszczyzna ($N = 2$) lub przestrzeń 3D ($N = 3$) uogólniona na dowolną liczbę $N$ współrzędnych. Dodając iloczyn skalarny i normę, zyskujemy w niej „linijkę” (odległość między punktami) oraz „kątomierz” (kąt między wektorami), dzięki czemu można badać granice, ciągłość i pochodne w wielu wymiarach.

> [!tip]- Zestawienie trzech kluczowych struktur na $\mathbb{R}^N$
>
> | Struktura | Wzór | Zastosowanie w Analizie 3 |
> | :--- | :--- | :--- |
> | **Iloczyn skalarny** | $\langle x, y \rangle = \sum_{i=1}^N x_i y_i$ | Kąty, prostopadłość, gradient $\langle \nabla f, h \rangle$, praca pola sił |
> | **Norma euklidesowa** | $\|x\| = \sqrt{\sum_{i=1}^N x_i^2}$ | Długość wektora, definicja różniczkowalności, kule $B(x_0, r)$ |
> | **Metryka euklidesowa** | $d(x, y) = \|x - y\|$ | Zbieżność ciągów, granice i ciągłość funkcji, topologia $\mathbb{R}^N$ |

> [!example]- Zastosowanie nierówności współrzędnych w dowodzie
> Pokaż, że jeśli $\|x - x_0\| < \delta$, to dla każdej współrzędnej zachodzi $\lvert x_k - x_{0,k} \rvert < \delta$:
> $$\lvert x_k - x_{0,k} \rvert = \sqrt{(x_k - x_{0,k})^2} \leqslant \sqrt{\sum_{i=1}^{N} (x_i - x_{0,i})^2} = \|x - x_0\| < \delta$$
> W drugą stronę: jeśli $\lvert x_i - x_{0,i} \rvert < \frac{\varepsilon}{\sqrt{N}}$ dla każdego $i = 1, \dots, N$, to:
> $$\|x - x_0\| = \sqrt{\sum_{i=1}^{N} (x_i - x_{0,i})^2} < \sqrt{N \cdot \frac{\varepsilon^2}{N}} = \varepsilon$$

---

[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Norma wektora i jej własności|Następna]] →
