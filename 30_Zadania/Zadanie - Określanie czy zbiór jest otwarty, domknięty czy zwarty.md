---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - topologia_Rn
  - zbiory_otwarte_domkniete_zwarte
  - lista1
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
  - "[[Schemat - Określanie cech topologicznych zbiorów]]"
  - "[[Listy zadań]]"
---
# Zadanie - Określanie czy zbiór jest otwarty, domknięty czy zwarty

> [!abstract] Treść zadania (Lista 1, zad. 8)
> Określić, czy podane zbiory w $\mathbb{R}^2$ i $\mathbb{R}^3$ są otwarte, domknięte, zwarte:
> - **a)** $D = (0, 1) \times (1, 2)$,
> - **b)** $D = \{(x, y) \in \mathbb{R}^2 : 1 \leqslant x^2 + y^2 \leqslant 4\}$,
> - **c)** $D = \{(x, y) \in \mathbb{R}^2 : \lvert x \rvert \leqslant 1, \; \lvert y \rvert \geqslant 2\}$,
> - **d)** $D = \{(x, y) \in \mathbb{R}^2 : 2x \leqslant x^2 + y^2 \leqslant 4x\}$,
> - **e)** $D = [0, 1] \times [0, 1] \times [0, 1]$,
> - **f)** $D = \{(x, y, z) \in \mathbb{R}^3 : z \geqslant x^2 + y^2, \; z \leqslant 9\}$,
> - **g)** $D = \{(x, y, z) \in \mathbb{R}^3 : \lvert x \rvert + \lvert y \rvert + \lvert z \rvert = 2\}$,
> - **h)** $D = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 < 4, \; z \geqslant -3\}$.

> [!info] Metodologia badania (3 etapy)
> 1. **Otwartość / domkniętość:** użyj topologicznej charakteryzacji ciągłości — przeciwobrazy zbiorów otwartych (np. $(a, b)$) przez funkcje ciągłe są otwarte, a domkniętych (np. $[a, b]$, $\{c\}$) są domknięte. Brak otwartości wykazujesz punktem brzegowym należącym do $D$, a brak domkniętości ciągiem z $D$ zbiegającym poza $D$.
> 2. **Ograniczoność:** sprawdź, czy istnieje $M > 0$ takie, że $\|x\| \leqslant M$ dla wszystkich $x \in D$ (lub wskaż ciąg o normie dążącej do $+\infty$).
> 3. **Zwartość (Tw. Heinego-Borela w $\mathbb{R}^N$):** zbiór $D$ jest zwarty $\iff$ jest jednocześnie **domknięty i ograniczony**.

> [!warning] Najczęstsze pułapki
> - **Podpunkt d):** nierówność $2x \leqslant x^2 + y^2 \leqslant 4x$ uzupełnij do kwadratów: $(x - 1)^2 + y^2 \geqslant 1$ oraz $(x - 2)^2 + y^2 \leqslant 4$ (księżyc między dwoma kołami stycznymi w $(0, 0)$ — ograniczony i domknięty, więc zwarty!).
> - **Podpunkt h):** mieszanka nierówności ostrej ($x^2 + y^2 < 4$) i nieostrej ($z \geqslant -3$) sprawia, że zbiór nie jest **ani otwarty, ani domknięty**!

> [!example]- Rozwiązania szczegółowe dla wybranych podpunktów (b, c, f, h)
> - **b)** $D = f^{-1}([1, 4])$ dla ciągłej funkcji $f(x, y) = x^2 + y^2$, więc $D$ jest **domknięty**. Ponieważ $\|P\| \leqslant 2$ dla $P \in D$, jest ograniczony $\implies$ **zwarty**. Nie jest otwarty: punkt $(1, 0) \in D$, ale żadna kula $B((1, 0), r)$ nie zawiera się w $D$.
> - **c)** Przekrój zbiorów domkniętych $\{\lvert x \rvert \leqslant 1\}$ i $\{\lvert y \rvert \geqslant 2\}$ jest **domknięty**, lecz ciąg $(0, n) \in D$ ($n \geqslant 2$) ma normę $n \to +\infty$, więc $D$ jest nieograniczony $\implies$ **niezwarty** (i nieotwarty).
> - **f)** $D = \{(x, y, z) : x^2 + y^2 - z \leqslant 0\} \cap \{z \leqslant 9\}$ jest przekrojem zbiorów domkniętych, więc jest **domknięty**. Ponadto $0 \leqslant x^2 + y^2 \leqslant z \leqslant 9 \implies x^2 + y^2 + z^2 \leqslant 9 + 81 = 90$, więc jest ograniczony $\implies$ **zwarty**.
> - **h)** Nie jest otwarty: punkt $(0, 0, -3) \in D$, lecz $(0, 0, -3 - \frac{1}{n}) \notin D$. Nie jest domknięty: ciąg $(2 - \frac{1}{n}, 0, 0) \in D$ zbiega do $(2, 0, 0) \notin D$. Nie jest ograniczony: $(0, 0, n) \in D$.

> [!success]- Zestawienie odpowiedzi końcowych
>
> | Podpunkt | Otwarty / Domknięty | Zwarty |
> | :--- | :--- | :--- |
> | **a)** $(0, 1) \times (1, 2)$ | Otwarty, niedomknięty | Nie (niedomknięty) |
> | **b), d), e), f), g)** | Nieotwarty, **domknięty** | **Tak** (domknięty i ograniczony) |
> | **c)** $\lvert x \rvert \leqslant 1, \; \lvert y \rvert \geqslant 2$ | Nieotwarty, domknięty | Nie (nieograniczony) |
> | **h)** $x^2 + y^2 < 4, \; z \geqslant -3$ | Ani otwarty, ani domknięty | Nie |

---

← [[Schemat - Określanie cech topologicznych zbiorów|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Dziedzina funkcji wielu zmiennych|Następna]] →
