---
typ: schemat
tags:
  - analiza3
  - schemat
  - rozniczkowalnosc
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Różniczkowalność funkcji w punkcie]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Schemat - Badanie istnienia granicy funkcji wielu zmiennych]]"
---
# Algorytm: Badanie różniczkowalności funkcji w punkcie

```mermaid
flowchart TD
    A["Zbadaj różniczkowalność $$f(x, y)$$<br/>w punkcie $$P_0 = (x_0, y_0)$$"] --> B{"Czy pochodne cząstkowe istnieją<br/>i są ciągłe w otoczeniu $$P_0$$ ($$f \in C^1$$)?"}
    B -->|"Tak (np. zad. 5a)"| C["RÓŻNICZKOWALNA w $$P_0$$<br/>(warunek wystarczający)"]
    B -->|"Nie (punkt podejrzany)"| D["Policz $$f_x(P_0)$$ i $$f_y(P_0)$$<br/>z DEFINICJI"]
    D --> E{"Czy obie pochodne<br/>cząstkowe istnieją?"}
    E -->|"Nie (np. zad. 5b)"| F["NIE JEST różniczkowalna<br/>(warunek konieczny)"]
    E -->|Tak| G["Zbuduj $$L(h_1, h_2) = f_x(P_0)h_1 + f_y(P_0)h_2$$<br/>i policz $$\lim_{h \to 0} \frac{f(P_0 + h) - f(P_0) - L(h)}{\sqrt{h_1^2 + h_2^2}}$$"]
    G --> H{"Czy granica istnieje<br/>i jest równa $$0$$?"}
    H -->|"Tak (np. zad. 5c)"| C
    H -->|"Nie (np. zad. 5d)"| F
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,D,G start
    class B,E,H dec
    class C ok
    class F warn
```

> [!info] Metody liczenia granicy z definicji przy $h = (h_1, h_2) \to (0, 0)$

| Postać wyrażenia po podstawieniu $L(h)$ | Metoda dowodu | Wzór / szacowanie |
| :--- | :--- | :--- |
| $\dfrac{h_1^3}{\sqrt{h_1^2 + h_2^2}}$ lub $\dfrac{h_1^4 + h_2^4}{(h_1^2 + h_2^2)^{3/2}}$ | **Funkcja $\to 0 \times$ ograniczona** | $h_1^2 \cdot \dfrac{h_1}{\sqrt{h_1^2 + h_2^2}} \to 0$, bo $\left\lvert \dfrac{h_1}{\sqrt{h_1^2 + h_2^2}} \right\rvert \leqslant 1$ |
| Potęgi parzyste w liczniku | **Twierdzenie o 3 funkcjach** | $0 \leqslant \dfrac{h_1^4 + h_2^4}{(h_1^2 + h_2^2)^{3/2}} \leqslant \dfrac{(h_1^2 + h_2^2)^2}{(h_1^2 + h_2^2)^{3/2}} = \sqrt{h_1^2 + h_2^2} \to 0$ |
| Licznik i mianownik tego samego stopnia<br/>(np. $\dfrac{h_1 h_2 (h_1 + h_2)}{(h_1^2 + h_2^2)^{3/2}}$) | **Definicja Heinego** (obalenie) | Wskaż dwa ciągi $h_n \to (0, 0)$ dające<br/>różne granice (lub granicę $\neq 0$) |

> [!warning] Pułapki kolokwialne (z Twoich ćwiczeń)
> - **Zapis wniosku końcowego:** nigdy nie pisz *„granica istnieje, więc funkcja jest różniczkowalna”* — napisz wyraźnie: **„granica jest równa $0$, więc funkcja jest różniczkowalna w punkcie $(x_0, y_0)$”**.
> - **„Funkcja”, nie „ciąg”:** przy liczeniu granicy przy $h \to (0, 0)$ uzasadniaj przejście jako *„iloczyn **funkcji** dążącej do $0$ i **funkcji** ograniczonej”* (ciągi zarezerwuj dla $n \to \infty$).
> - **Szybka eliminacja (zad. 5b):** jeśli już pierwsza pochodna cząstkowa $\frac{\partial f}{\partial x}(P_0)$ nie istnieje, **nie musisz** liczyć $\frac{\partial f}{\partial y}(P_0)$ — brak jednej pochodnej od razu wyklucza różniczkowalność.

> [!example]- Lista 2, zad. 5a i 5d – Pełne rozwiązania krok po kroku
> - **5a) $f(x, y) = x^3 + y^3$ w punkcie $(1, 1)$ (z definicji):**
>   1. Pochodne cząstkowe: $f_x(1, 1) = 3 \cdot 1^2 = 3$, $\quad f_y(1, 1) = 3 \cdot 1^2 = 3$, $\quad f(1, 1) = 2$.
>   2. Kandydat na różniczkę: $L(h_1, h_2) = 3h_1 + 3h_2$.
>   3. Rozpisujemy licznik definicji:
>      $$f(1 + h_1, 1 + h_2) - f(1, 1) - L(h_1, h_2) = (1 + 3h_1 + 3h_1^2 + h_1^3) + (1 + 3h_2 + 3h_2^2 + h_2^3) - 2 - 3h_1 - 3h_2 = 3h_1^2 + h_1^3 + 3h_2^2 + h_2^3$$
>   4. Liczymy granicę przy $(h_1, h_2) \to (0, 0)$:
>      $$\lim_{h \to 0} \left( 3h_1 \cdot \frac{h_1}{\sqrt{h_1^2 + h_2^2}} + h_1^2 \cdot \frac{h_1}{\sqrt{h_1^2 + h_2^2}} + 3h_2 \cdot \frac{h_2}{\sqrt{h_1^2 + h_2^2}} + h_2^2 \cdot \frac{h_2}{\sqrt{h_1^2 + h_2^2}} \right) = 0$$
>      *(każdy składnik to iloczyn funkcji dążącej do $0$ i funkcji ograniczonej przez $1$)*.
>   5. **Wniosek:** granica jest równa **$0$**, więc funkcja $f$ **jest różniczkowalna w punkcie $(1, 1)$** *(alternatywnie w 1 linijce: $f$ jako wielomian jest klasy $C^1(\mathbb{R}^2)$)*.
>
> - **5d) $f(x, y) = \begin{cases} \dfrac{xy(x + y)}{x^2 + y^2} & \text{dla } (x, y) \neq (0, 0) \\ 0 & \text{dla } (x, y) = (0, 0) \end{cases}$ w punkcie $(0, 0)$:**
>   1. Pochodne cząstkowe w $(0, 0)$ z definicji:
>      $$\frac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \frac{0 - 0}{x} = 0, \qquad \frac{\partial f}{\partial y}(0, 0) = \lim_{y \to 0} \frac{0 - 0}{y} = 0$$
>   2. Jedyny kandydat na różniczkę: $L(h_1, h_2) = 0 \cdot h_1 + 0 \cdot h_2 = 0$.
>   3. Badamy granicę z definicji różniczkowalności:
>      $$\lim_{(h_1, h_2) \to (0, 0)} \frac{f(h_1, h_2) - f(0, 0) - 0}{\sqrt{h_1^2 + h_2^2}} = \lim_{(h_1, h_2) \to (0, 0)} \frac{h_1 h_2 (h_1 + h_2)}{(h_1^2 + h_2^2)^{3/2}}$$
>   4. Dobieramy ciąg $h_n = \left(\frac{1}{n}, \frac{1}{n}\right) \to (0, 0)$ ($n \geqslant 1$):
>      $$\frac{\frac{1}{n} \cdot \frac{1}{n} \cdot \frac{2}{n}}{\left(\frac{1}{n^2} + \frac{1}{n^2}\right)^{3/2}} = \frac{\frac{2}{n^3}}{\frac{2\sqrt{2}}{n^3}} = \frac{1}{\sqrt{2}} \neq 0$$
>   5. **Wniosek:** granica nie jest równa $0$ (dla $q_n = (\frac{1}{n}, 0)$ wynosi $0$, więc w ogóle nie istnieje) $\implies$ funkcja **nie jest różniczkowalna w punkcie $(0, 0)$**.

---

← [[Schemat - Wyznaczanie pochodnych cząstkowych pierwszego i drugiego rzędu|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie macierzy Hessa|Następna]] →
