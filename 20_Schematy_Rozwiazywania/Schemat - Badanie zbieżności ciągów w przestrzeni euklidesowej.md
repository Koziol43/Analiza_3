---
typ: schemat
tags:
  - analiza3
  - schemat
  - ciagi
  - zbieznosc
  - przestrzen_Rn
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
---
# Algorytm: Badanie zbieżności ciągów w przestrzeni euklidesowej

> [!abstract] Zbieżność po współrzędnych w $\mathbb{R}^N$
> Ciąg punktów $P_n = (x_n^{(1)}, \dots, x_n^{(N)}) \in \mathbb{R}^N$ jest zbieżny do granicy $P = (g_1, \dots, g_N) \in \mathbb{R}^N$ (tzn. $\lim_{n \to \infty} \|P_n - P\| = 0$) **wtedy i tylko wtedy**, gdy każda jego współrzędna zbiega do skończonej granicy:
> $$\lim_{n \to \infty} P_n = P \iff \forall_{k \in \{1,\dots,N\}} \; \lim_{n \to \infty} x_n^{(k)} = g_k \in \mathbb{R}$$

```mermaid
flowchart TD
    A["Rozbij ciąg na osobne współrzędne:<br/>$$x_n,\, y_n,\, z_n, \dots$$"] --> B["Oblicz osobno granice<br/>$$\lim_{n \to \infty} x_n,\, \lim_{n \to \infty} y_n, \dots$$"]
    B --> C{"Czy KAŻDA współrzędna ma<br/>skończoną granicę w $$\mathbb{R}$$?"}
    C -->|"Tak"| D["Ciąg JEST ZBIEŻNY<br/>do wektora granic<br/>$$(g_1, g_2, \dots, g_N)$$"]
    C -->|"Nie"| E["Ciąg JEST ROZBIEŻNY<br/>(wystarczy 1 rozbieżna<br/>współrzędna)"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,B start
    class C dec
    class D ok
    class E warn
```

> [!info] Szybki zestaw narzędzi z Analizy 1

| Typ współrzędnej | Kluczowa metoda | Wzór / szacowanie |
| :--- | :--- | :--- |
| **$\sqrt[n]{w(n)}$ lub $\lfloor \cdot \rfloor$** | Twierdzenie o trzech ciągach | $\lim_{n\to\infty}\sqrt[n]{n} = 1$, $\lim_{n\to\infty}\sqrt[n]{a} = 1$ ($a>0$)<br/>$u - 1 < \lfloor u \rfloor \leqslant u$ |
| **Ograniczona / potęga $n$** | Ograniczenie licznika | $\lvert \dfrac{\cos(n+1)}{n^2} \rvert \leqslant \dfrac{1}{n^2} \to 0$ |
| **Logarytm o zmiennej<br/>podstawie lub wykładnicza** | Zamiana podstawy /<br/>hierarchia wzrostu | $\log_{n+1} 2 = \dfrac{\ln 2}{\ln(n+1)} \to 0$<br/>$\dfrac{a^n}{n^k} \to +\infty$ dla $a > 1$ |

> [!warning] Pułapki kolokwialne
> - Jeśli choć jedna współrzędna dąży do $+\infty$ lub $-\infty$ (jak w zad. 7c i 7d), cały ciąg w $\mathbb{R}^N$ jest **rozbieżny** — nie pisz, że granicą w $\mathbb{R}^2$ jest np. $(+\infty, +\infty)$.
> - Przy ciągach typu $\sqrt[n]{7n^2 + 3n + 1}$ nie trzeba liczyć granicy z definicji — wystarczy oszacować od dołu przez $1$, a od góry przez $\sqrt[n]{11n^2} = \sqrt[n]{11}\cdot(\sqrt[n]{n})^2 \to 1$.

> [!example]- Lista 1, zad. 7 – Rozwiązania wzorcowe (7b, 7d, 7e, 7f)
> - **7b)** $(x_n, y_n) = \left(\sqrt[n]{7n^2 + 3n + 1}, \; \dfrac{\cos(n+1)}{n^2}\right)$:
>   - $1 \leqslant \sqrt[n]{7n^2 + 3n + 1} \leqslant \sqrt[n]{7n^2 + 3n^2 + n^2} = \sqrt[n]{11}\cdot(\sqrt[n]{n})^2 \to 1 \cdot 1^2 = 1$,
>   - $\left|\dfrac{\cos(n+1)}{n^2}\right| \leqslant \dfrac{1}{n^2} \to 0$.
>   - **Wniosek:** ciąg zbieżny do $(1, 0)$.
> - **7d)** $(x_n, y_n) = \left(1 - \dfrac{3^n}{n}, \; \log_{n+1} 2\right)$:
>   - $x_n = 1 - \dfrac{3^n}{n} \to -\infty$ (funkcja wykładnicza $3^n$ rośnie szybciej niż $n$),
>   - $y_n = \dfrac{\ln 2}{\ln(n+1)} \to 0$.
>   - **Wniosek:** pierwsza współrzędna nie ma granicy skończonej $\implies$ ciąg **rozbieżny**.
> - **7e)** $(x_n, y_n, z_n) = \left(\arcsin\dfrac{2n-1}{2n}, \; 2\operatorname{arctg}\dfrac{n^2}{n^2+1}, \; \dfrac{2^n}{3^n+5^n}\right)$:
>   - $x_n \to \arcsin(1) = \dfrac{\pi}{2}$, $\quad y_n \to 2\operatorname{arctg}(1) = 2\cdot\dfrac{\pi}{4} = \dfrac{\pi}{2}$, $\quad z_n = \dfrac{(2/5)^n}{(3/5)^n + 1} \to 0$.
>   - **Wniosek:** ciąg zbieżny do $\left(\dfrac{\pi}{2}, \; \dfrac{\pi}{2}, \; 0\right)$.
> - **7f)** $(x_n, y_n, z_n, t_n) = \left(\sqrt[n]{n}, \; \sqrt[2n]{n}, \; (-1)^n + (-1)^{n+1}, \; \dfrac{\lfloor n/3 \rfloor + \lfloor n/6 \rfloor}{n}\right)$:
>   - $x_n \to 1$, $\quad y_n = \sqrt{\sqrt[n]{n}} \to 1$, $\quad z_n = (-1)^n(1 - 1) = 0 \to 0$,
>   - z tw. o trzech ciągach: $\dfrac{(n/3 - 1) + (n/6 - 1)}{n} < t_n \leqslant \dfrac{n/3 + n/6}{n} \implies \dfrac{1}{2} - \dfrac{2}{n} < t_n \leqslant \dfrac{1}{2} \implies t_n \to \dfrac{1}{2}$.
>   - **Wniosek:** ciąg zbieżny do $\left(1, \; 1, \; 0, \; \dfrac{1}{2}\right)$.

---

← [[Schemat - Parametryzacja krzywych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Określanie cech topologicznych zbiorów|Następna]] →
