---
typ: schemat
tags:
  - analiza3
  - schemat
  - granice
  - funkcje_wielu_zmiennych
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Granica funkcji w sensie Heinego]]"
  - "[[Definicja - Granica funkcji w sensie Cauchy'ego]]"
  - "[[Schemat - Badanie ciągłości funkcji]]"
---
# Algorytm: Badanie istnienia granicy funkcji wielu zmiennych

```mermaid
flowchart TD
    A["Granica $$\lim_{(x,y) \to P_0} f(x,y)$$"] --> B{"Czy podstawienie $$P_0$$<br/>daje wynik skończony?"}
    B -->|"Tak"| C["Skorzystaj z ciągłości<br/>funkcji elementarnej"]
    B -->|"Nie, np. $$\frac{0}{0}$$"| D{"Czy we wzorze jest<br/>$$\sqrt{A} - B$$?"}
    D -->|"Tak"| E["Pomnóż licznik i mianownik<br/>przez sprzężenie $$\sqrt{A} + B$$"]
    D -->|"Nie"| F{"Porównaj stopnie<br/>$$\deg L$$ i $$\deg M$$"}
    E --> F
    F -->|"$$\deg L \gt \deg M$$ lub<br/>$$0 \cdot \text{ograniczona}$$"| G["Podejrzenie: ISTNIEJE ($$= 0$$)<br/>Udowodnij: Tw. o 3 funkcjach<br/>lub współrzędne biegunowe"]
    F -->|"$$\deg L \leqslant \deg M$$"| H["Podejrzenie: NIE ISTNIEJE<br/>Obal z def. Heinego<br/>(dwa ciągi $$P_n, Q_n \to P_0$$)"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,E start
    class B,D,F dec
    class G ok
    class H warn
```

> [!abstract] Dobór metody dowodowej

| Sytuacja / Postać wzoru | Podejrzenie | Formalne narzędzie dowodowe |
| :--- | :--- | :--- |
| Brak symbolu nieoznaczonego<br/>(mianownik $\neq 0$) | Granica istnieje ($= f(P_0)$) | Ciągłość funkcji elementarnych<br/>(bezpośrednie podstawienie) |
| $\deg(\text{licznik}) > \deg(\text{mianownik})$<br/>lub $\to 0 \cdot \text{ograniczona}$ | Granica istnieje ($= 0$) | **Twierdzenie o 3 funkcjach**<br/>lub **współrzędne biegunowe** |
| $\deg(\text{licznik}) \leqslant \deg(\text{mianownik})$<br/>(po uproszczeniu) | Granica **nie istnieje** | **Definicja Heinego:** dwa ciągi<br/>$P_n, Q_n \to P_0$ z różnymi granicami |

> [!info] Złote nierówności do twierdzenia o trzech funkcjach
> - **Ułamki z sumą kwadratów w mianowniku:**
>   $$0 \leqslant \frac{x^2}{x^2 + y^2} \leqslant 1, \qquad 0 \leqslant \frac{y^2}{x^2 + y^2} \leqslant 1, \qquad 0 \leqslant \frac{x^2}{x^2 + y^8} \leqslant 1$$
> - **Oszacowanie modułów przez normę:**
>   $$\lvert x \rvert \leqslant \sqrt{x^2 + y^2}, \qquad \lvert y \rvert \leqslant \sqrt{x^2 + y^2}, \qquad \lvert xy \rvert \leqslant \frac{1}{2}(x^2 + y^2)$$
> - **Mianownik z iloczynem mieszanym (np. zad. 9f):**
>   $$x^2 - xy + y^2 = \frac{1}{2}(x^2 + y^2) + \frac{1}{2}(x - y)^2 \geqslant \frac{1}{2}(x^2 + y^2)$$

> [!warning] Pułapki kolokwialne
> - **Test prostych $y = mx$ nie wystarcza na TAK:** dla $f(x, y) = \dfrac{x^2 y}{x^4 + y^2}$ w punkcie $(0, 0)$ wzdłuż każdej prostej $y = mx$ granica wynosi $0$, ale wzdłuż paraboli $y = x^2$ wynosi $\dfrac{1}{2}$ — granica nie istnieje!
> - **Współrzędne biegunowe ($x = r\cos\alpha, \; y = r\sin\alpha$):** aby granica istniała, wyrażenie musi dać się ograniczyć przez funkcję zależną **wyłącznie od $r$** (np. $\lvert g(r, \alpha) \rvert \leqslant C \cdot r^k \xrightarrow{r \to 0^+} 0$), niezależnie od kąta $\alpha$.
> - **Ciągi w def. Heinego:** każdy wyraz ciągu musi należeć do dziedziny i spełniać $P_n \neq P_0$ (nigdy nie bierz $P_n = (0, 0)$).

> [!tip]- Szybka reguła stopni jednorodności w punkcie $(0, 0)$
> Jeśli licznik jest wielomianem jednorodnym stopnia $p$, a mianownik stopnia $q$ (np. $x^2 + y^2$ ma stopień $2$):
> - dla **$p > q$** granica w $(0, 0)$ zazwyczaj wynosi **$0$** (szacuj z tw. o 3 funkcjach),
> - dla **$p \leqslant q$** granica zazwyczaj **nie istnieje** (dobierz dwa ciągi tak, by w mianowniku wyrównać potęgi, np. jeśli masz $x^2 + y^4$, weź ciąg $P_n = \left(\frac{1}{n^2}, \frac{1}{n}\right)$).

> [!example]- Lista 1, zad. 9 – Pełne rozwiązania wszystkich podpunktów (9a–9f)
> - **9a) $\lim_{(x,y) \to (3,4)} \dfrac{17 - xy}{x^2 + y^2}$:**
>   Mianownik w punkcie $(3, 4)$ wynosi $3^2 + 4^2 = 25 \neq 0$, więc funkcja wymierna jest ciągła:
>   $$\lim_{(x,y) \to (3,4)} \frac{17 - xy}{x^2 + y^2} = \frac{17 - 3 \cdot 4}{3^2 + 4^2} = \frac{5}{25} = \frac{1}{5}$$
> - **9b) $\lim_{(x,y) \to (0,0)} \dfrac{xy}{x^2 + y^2}$:**
>   Stopień licznika ($2$) $=$ stopień mianownika ($2$) $\implies$ obalamy z def. Heinego:
>   - $P_n = \left(\frac{1}{n}, 0\right) \to (0, 0) \implies f(P_n) = 0 \to 0$,
>   - $Q_n = \left(\frac{1}{n}, \frac{1}{n}\right) \to (0, 0) \implies f(Q_n) = \frac{1/n^2}{2/n^2} = \frac{1}{2} \to \frac{1}{2}$.
>   Ponieważ $0 \neq \frac{1}{2}$, granica **nie istnieje**.
> - **9c) $\lim_{(x,y) \to (0,0)} (x + y)\sin\dfrac{1}{x}\sin\dfrac{1}{y}$:**
>   Korzystamy z $\left\lvert \sin\frac{1}{x}\sin\frac{1}{y} \right\rvert \leqslant 1$:
>   $$0 \leqslant \left\lvert (x + y)\sin\frac{1}{x}\sin\frac{1}{y} \right\rvert \leqslant \lvert x + y \rvert \xrightarrow{(x,y) \to (0,0)} 0 \implies \text{granica wynosi } \mathbf{0}$$
> - **9d) $\lim_{(x,y) \to (0,0)} \dfrac{x^4 + y^4}{x^2 + y^2}$:**
>   Szacujemy z twierdzenia o trzech funkcjach:
>   $$0 \leqslant \frac{x^4 + y^4}{x^2 + y^2} = x^2 \cdot \frac{x^2}{x^2 + y^2} + y^2 \cdot \frac{y^2}{x^2 + y^2} \leqslant x^2 \cdot 1 + y^2 \cdot 1 = x^2 + y^2 \xrightarrow{(x,y) \to (0,0)} 0$$
>   Zatem granica wynosi **$0$**.
> - **9e) $\lim_{(x,y) \to (0,0)} \dfrac{\sqrt{25 + x^2 + y^2} - 5}{x^2 + y^2}$:**
>   Mnożymy licznik i mianownik przez sprzężenie $\sqrt{25 + x^2 + y^2} + 5$:
>   $$\lim_{(x,y) \to (0,0)} \frac{(25 + x^2 + y^2) - 25}{(x^2 + y^2)\left(\sqrt{25 + x^2 + y^2} + 5\right)} = \lim_{(x,y) \to (0,0)} \frac{1}{\sqrt{25 + x^2 + y^2} + 5} = \frac{1}{5 + 5} = \frac{1}{10}$$
> - **9f) $\lim_{(x,y) \to (+\infty, +\infty)} \dfrac{x + y}{x^2 - xy + y^2}$:**
>   Dla $x, y > 0$ mamy $x^2 - xy + y^2 \geqslant \frac{1}{2}(x^2 + y^2)$, więc z tw. o trzech funkcjach:
>   $$0 \leqslant \frac{x + y}{x^2 - xy + y^2} \leqslant \frac{2(x + y)}{x^2 + y^2} = \frac{2x}{x^2 + y^2} + \frac{2y}{x^2 + y^2} \leqslant \frac{2x}{x^2} + \frac{2y}{y^2} = \frac{2}{x} + \frac{2}{y} \xrightarrow{(x,y) \to (+\infty,+\infty)} 0$$
>   Zatem granica wynosi **$0$**.

---

← [[Schemat - Szkicowanie wykresów na podstawie poziomic|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Badanie ciągłości funkcji|Następna]] →
