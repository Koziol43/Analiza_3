---
typ: schemat
tags:
  - analiza3
  - schemat
  - ekstrema
  - ekstrema_warunkowe
  - mnozniki_lagrangea
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Ekstremum warunkowe]]"
  - "[[Definicja - Wartość najmniejsza i największa funkcji na zbiorze]]"
---
# Algorytm: Wyznaczanie ekstremów warunkowych

```mermaid
flowchart TD
    A["Sprawdź, czy warunek $$g(x) = \vec{0}$$<br/>pozwala wyznaczyć zmienną (np. $$y = \frac{5}{3}x$$)"] --> B{"Da się łatwo podstawić<br/>(np. zad. 13a)?"}
    B -->|"Tak"| C["Podstaw do $$f$$ i rozwiąż jako<br/>ekstremum bezwarunkowe 1 zmiennej"]
    B -->|"Nie"| D["Krok 1: Sprawdź rangę $$\operatorname{rk}(J_g(x)) = M$$<br/>(punkty nieregularne zbadaj osobno)"]
    D --> E["Krok 2: Zbuduj $$L(x, \lambda) = f(x) + \sum \lambda_k g_k(x)$$<br/>i rozwiąż $$\nabla_x L = \vec{0},\, g(x) = \vec{0}$$"]
    E --> F{"Krok 3: Jak najprościej rozstrzygnąć<br/>typ ekstremum?"}
    F -->|"Zbiór $$H$$ jest ZWARTY<br/>(okrąg, sfera, elipsoida)"| G["SKRÓT (Tw. Weierstrassa):<br/>porównaj wartości $$f$$ w kandydatach<br/>($$\max$$ i $$\min$$ globalne = lokalne)"]
    F -->|"Zbiór $$H$$ nieograniczony lub<br/>wymagany dowód lokalny"| H["Zbadaj znak formy $$h^T H_{xx} L(x_0, \lambda) h$$<br/>dla $$h \neq \vec{0}$$ z przestrzeni stycznej<br/>$$J_g(x_0) \cdot h = \vec{0}$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D,E,H start
    class B,F dec
    class G ok
```

> [!abstract] Wybór najszybszej metody rozstrzygania typu ekstremum

| Sytuacja w zadaniu | Zalecana metoda | Dlaczego to działa |
| :--- | :--- | :--- |
| Warunek jest funkcją liniową<br/>*(np. $3y - 5x = 0$ w zad. 13a)* | **Metoda podstawienia** | Sprowadza problem do funkcji 1 zmiennej<br/>$g(x) = x^2 + \frac{25}{9}x^2 = \frac{34}{9}x^2$ |
| Zbiór $H$ jest **zwarty**<br/>*(okrąg w 13b–c, elipsoida w 13d,<br/>przecięcie w 13e)* | **Twierdzenie Weierstrassa**<br/>*(porównanie wartości $f$)* | Skoro $f$ na pewno osiąga $\min$ i $\max$ na $H$,<br/>a kandydatów jest skończenie wielu,<br/>największa/najmniejsza wartość to szukane ekstrema |
| Zbiór $H$ nieograniczony lub<br/>wymagana analiza lokalna | **Druga różniczka $L''_{xx}(x_0, \lambda)(h, h)$**<br/>na przestrzeni stycznej $J_g(x_0) h = \vec{0}$ | Wyznaczasz zależność między $h_1, h_2, \dots$<br/>z równania $\nabla g(x_0) \cdot h = 0$ i podstawiasz<br/>do formy kwadratowej $h^T H_{xx} L \, h$ |

> [!warning] Pułapki kolokwialne
> - **Nie zapomnij o warunku $\operatorname{rk}(J_g(x)) = M$:** napisz jawnie $\nabla g(x) = \vec{0} \iff \dots$ i pokaż, że na zbiorze $H$ ranga nigdy nie spada (a jeśli spada — jak w zad. 13e, gdyby zbiory nie były transwersalne — wypisz te punkty osobno).
> - **Dzielenie przez $\lambda$ lub $x$ w układzie Lagrange'a:** nigdy nie dziel przez niewiadomą bez rozpatrzenia przypadku, gdy jest ona równa $0$ (w zad. 13c dla $f = x^2 - y^2$ na okręgu $x^2 + y^2 = 4$ punkty $(0, \pm 2)$ dają $x = 0$, a $(\pm 2, 0)$ dają $y = 0$).
> - **Ograniczenie $h$ w drugiej różniczce:** w zad. 13b macierz $H_{xx} L = \begin{bmatrix} 2\lambda & 1 \\ 1 & 2\lambda \end{bmatrix}$ ma dla $\lambda = -\frac{1}{2}$ wyznacznik $0$ na całym $\mathbb{R}^2$, ale po podstawieniu warunku styczności $h_2 = -h_1$ dostajemy $-4h_1^2 < 0$ (jednoznaczne maksimum warunkowe!).

> [!example]- Lista 2, zad. 13b i 13d – Pełne rozwiązania krok po kroku
> - **Zad. 13b) $f(x, y) = xy$ przy warunku $g(x, y) = x^2 + y^2 - 8 = 0$:**
>   1. **Ranga:** $\nabla g(x, y) = (2x, 2y) = (0, 0) \iff (x, y) = (0, 0) \notin H \implies \operatorname{rk}(J_g) = 1$ na całym okręgu $H$.
>   2. **Układ Lagrange'a** dla $L(x, y, \lambda) = xy + \lambda(x^2 + y^2 - 8)$:
>      $$\begin{cases} L_x = y + 2\lambda x = 0 \implies y = -2\lambda x \\ L_y = x + 2\lambda y = 0 \implies x(1 - 4\lambda^2) = 0 \\ x^2 + y^2 = 8 \end{cases}$$
>      Gdyby $x = 0$, to $y = 0$, co przeczy $x^2 + y^2 = 8$. Zatem $1 - 4\lambda^2 = 0 \implies \lambda = \pm\dfrac{1}{2}$:
>      - dla $\lambda = -\dfrac{1}{2}$: $y = x \implies 2x^2 = 8 \implies P_1(2, 2), \; P_2(-2, -2)$ (wartość $f = \mathbf{4}$),
>      - dla $\lambda = \dfrac{1}{2}$: $y = -x \implies 2x^2 = 8 \implies P_3(2, -2), \; P_4(-2, 2)$ (wartość $f = \mathbf{-4}$).
>   3. **Rozstrzygnięcie (dwie drogi):**
>      - *Przez drugą różniczkę na przestrzeni stycznej $2x_0 h_1 + 2y_0 h_2 = 0$:*
>        $L''_{xx}(h, h) = 2\lambda h_1^2 + 2h_1 h_2 + 2\lambda h_2^2$.
>        Dla $P_1, P_2$ ($\lambda = -\frac{1}{2}$, $h_2 = -h_1$): $L''_{xx}(h, h) = -h_1^2 - 2h_1^2 - h_1^2 = -4h_1^2 < 0$ ($h \neq \vec{0}$) $\implies$ **maksimum warunkowe** równe **$4$**.
>        Dla $P_3, P_4$ ($\lambda = \frac{1}{2}$, $h_2 = h_1$): $L''_{xx}(h, h) = h_1^2 + 2h_1^2 + h_1^2 = 4h_1^2 > 0$ ($h \neq \vec{0}$) $\implies$ **minimum warunkowe** równe **$-4$**.
>      - *Skrótem Weierstrassa:* okrąg $H$ jest zwarty, $f$ ciągła $\implies$ największa z wartości ($4$) to maksimum, najmniejsza ($-4$) to minimum.
>
> - **Zad. 13d) $f(x, y, z) = x + y + z + 1$ na elipsoidzie $g(x, y, z) = x^2 + y^2 + 4z^2 - 4 = 0$:**
>   1. **Ranga:** $\nabla g(x, y, z) = (2x, 2y, 8z) = \vec{0} \iff (x, y, z) = (0, 0, 0) \notin H \implies \operatorname{rk}(J_g) = 1$ na elipsoidzie.
>   2. **Układ Lagrange'a** dla $L = x + y + z + 1 + \lambda(x^2 + y^2 + 4z^2 - 4)$:
>      $$\begin{cases} 1 + 2\lambda x = 0 \implies x = -\dfrac{1}{2\lambda} \\ 1 + 2\lambda y = 0 \implies y = -\dfrac{1}{2\lambda} \\ 1 + 8\lambda z = 0 \implies z = -\dfrac{1}{8\lambda} \\ x^2 + y^2 + 4z^2 = 4 \end{cases} \quad (\lambda \neq 0)$$
>      Podstawiamy do równania elipsoidy:
>      $$\frac{1}{4\lambda^2} + \frac{1}{4\lambda^2} + 4 \cdot \frac{1}{64\lambda^2} = 4 \implies \frac{9}{16\lambda^2} = 4 \implies \lambda^2 = \frac{9}{64} \implies \lambda = \pm\frac{3}{8}$$
>   3. **Kandydaci i wniosek z Twierdzenia Weierstrassa:**
>      - Dla $\lambda = -\dfrac{3}{8}$: $P_1 = \left(\dfrac{4}{3}, \dfrac{4}{3}, \dfrac{1}{3}\right)$, wartość $f(P_1) = \dfrac{4}{3} + \dfrac{4}{3} + \dfrac{1}{3} + 1 = \mathbf{4}$.
>      - Dla $\lambda = \dfrac{3}{8}$: $P_2 = \left(-\dfrac{4}{3}, -\dfrac{4}{3}, -\dfrac{1}{3}\right)$, wartość $f(P_2) = -\dfrac{4}{3} - \dfrac{4}{3} - \dfrac{1}{3} + 1 = \mathbf{-2}$.
>      Ponieważ elipsoida $H$ jest zbiorem **zwartym** (domkniętym i ograniczonym), a funkcja liniowa $f$ jest ciągła, osiąga na $H$ kres dolny i górny — zatem w $P_1$ jest **maksimum warunkowe** równe **$4$**, a w $P_2$ **minimum warunkowe** równe **$-2$**.

---

← [[Schemat - Wyznaczanie wartości najmniejszej i największej na obszarze domkniętym|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie z treścią - Podział liczby|Następna]] →
