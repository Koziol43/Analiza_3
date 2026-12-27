---
typ: definicja
tags:
  - analiza3
  - definicja
  - granice
  - funkcje_wielu_zmiennych
  - heine
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Granica funkcji w sensie Cauchy'ego]]"
  - "[[Definicja - Ciągłość funkcji w punkcie]]"
  - "[[Schemat - Badanie istnienia granicy funkcji wielu zmiennych]]"
---
# Definicja - Granica funkcji w sensie Heinego

> [!abstract] Definicja ciągowa granicy w $\mathbb{R}^N$
> Niech $P_0 \in \mathbb{R}^N$ będzie punktem skupienia dziedziny $D \subseteq \mathbb{R}^N$. Funkcja $f: D \to \mathbb{R}$ ma w punkcie $P_0$ **granicę właściwą** $L \in \mathbb{R}$, co zapisujemy $\lim_{P \to P_0} f(P) = L$, jeżeli:
> $$\forall (P_n)_{n=1}^{\infty} \subseteq D \setminus \{P_0\} : \left( \lim_{n \to \infty} P_n = P_0 \implies \lim_{n \to \infty} f(P_n) = L \right)$$

> [!info] Zastosowanie na kolokwium
> - **Dowodzenie braku granicy (główne narzędzie):** wskaż dwa ciągi $(P_n), (Q_n) \subseteq D \setminus \{P_0\}$ zbieżne do $P_0$, dla których $\lim_{n \to \infty} f(P_n) \neq \lim_{n \to \infty} f(Q_n)$ (lub jeden ciąg, dla którego granica nie istnieje).
> - **Granica w nieskończoności:** dla $\lim_{(x, y) \to (+\infty, +\infty)} f(x, y)$ dobierasz ciągi $P_n = (x_n, y_n)$ takie, że $x_n \to +\infty$ oraz $y_n \to +\infty$.

> [!warning] Pułapki kolokwialne
> - **Każdy wyraz ciągu musi być różny od $P_0$** ($P_n \neq P_0$) — nigdy nie bierz ciągu stałego $P_n = (0, 0)$ przy badaniu granicy w $(0, 0)$.
> - **Ciągi nie wystarczą do dowodu na TAK:** nawet jeśli dla wszystkich prostych $y = mx$ wychodzi ta sama granica, granica funkcji może nie istnieć (np. dla $\frac{x^2 y}{x^4 + y^2}$ w $(0,0)$ wzdłuż prostych $y = mx$ wychodzi $0$, a wzdłuż paraboli $y = x^2$ wychodzi $\frac{1}{2}$).

> [!tip]- Intuicja
> Nieważne, jaką ścieżką (ciągiem kroków) zbliżasz się do punktu $P_0$ — wartości funkcji muszą dążyć zawsze do tej samej liczby $L$. Jeśli dwie różne drogi prowadzą na inne wysokości wykresu, granica nie istnieje.

> [!example]- Lista 1, zad. 9b i 9f – Obalanie granicy z definicji Heinego
> - **9b) $f(x, y) = \dfrac{xy}{x^2 + y^2}$ w punkcie $(0, 0)$:**
>   1. Wybieramy $P_n = \left(\dfrac{1}{n}, 0\right) \neq (0, 0)$, $P_n \to (0, 0)$:
>      $$f(P_n) = \frac{\frac{1}{n} \cdot 0}{\frac{1}{n^2} + 0} = 0 \xrightarrow{n \to \infty} 0$$
>   2. Wybieramy $Q_n = \left(\dfrac{1}{n}, \dfrac{1}{n}\right) \neq (0, 0)$, $Q_n \to (0, 0)$:
>      $$f(Q_n) = \frac{\frac{1}{n^2}}{\frac{1}{n^2} + \frac{1}{n^2}} = \frac{1}{2} \xrightarrow{n \to \infty} \frac{1}{2}$$
>   Ponieważ $0 \neq \frac{1}{2}$, granica funkcji w punkcie $(0, 0)$ **nie istnieje**.
> - **9f) $f(x, y) = \dfrac{x + y}{x^2 - xy + y^2}$ w punkcie $(+\infty, +\infty)$:**
>   Dla dowolnych ciągów $x_n, y_n \to +\infty$ zachodzi $x^2 - xy + y^2 \geqslant \frac{1}{2}(x^2 + y^2)$, więc $0 < \frac{x + y}{x^2 - xy + y^2} \leqslant \frac{2(x + y)}{x^2 + y^2} \to 0$ (granica wynosi $0$).

---

← [[Zestawienie - Popularne wykresy, powierzchnie i bryły|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Granica funkcji w sensie Cauchy'ego|Następna]] →
