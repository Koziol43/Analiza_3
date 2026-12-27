---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_riemanna
  - miara_jordana
  - zbior_nieistotny
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Kostka N-wymiarowa i jej objętość]]"
  - "[[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności]]"
---
# Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana

> [!abstract] Zbiór nieistotny, zbiór mierzalny w sensie Jordana i całka na zbiorze
> 1. **Zbiór nieistotny (miary zero w sensie Lebesgue'a):** podzbiór $A \subseteq \mathbb{R}^N$ jest nieistotny, jeżeli dla każdego $\varepsilon > 0$ istnieje **co najwyżej przeliczalne** pokrycie zbioru $A$ kostkami $N$-wymiarowymi $\{C_i\}_{i=1}^{\infty}$ takie, że:
>    $$A \subseteq \bigcup_{i=1}^{\infty} C_i \quad \land \quad \sum_{i=1}^{\infty} \lvert C_i \rvert < \varepsilon$$
> 2. **Zbiór miary zero (objętości zero) w sensie Jordana:** istnieje **skończone** pokrycie kostkami $C_1, \dots, C_k$ takie, że $A \subseteq \bigcup_{i=1}^k C_i$ oraz $\sum_{i=1}^k \lvert C_i \rvert < \varepsilon$.
> 3. **Zbiór mierzalny w sensie Jordana:** zbiór **ograniczony** $A \subset \mathbb{R}^N$ jest mierzalny w sensie Jordana, jeżeli jego **funkcja charakterystyczna**:
>    $$\chi_A(x) = \begin{cases} 1 & \text{gdy } x \in A \\ 0 & \text{gdy } x \notin A \end{cases}$$
>    jest całkowalna na dowolnej kostce $C \supseteq A$ *(równoważnie: brzeg $\partial A$ ma miarę Jordana zero)*. Wówczas objętość zbioru $A$ wynosi $\lvert A \rvert = \int_C \chi_A(x)\,dx$.
> 4. **Całka funkcji na zbiorze mierzalnym $A \subseteq C$:** dla $f: A \to \mathbb{R}$ rozszerzamy ją zerem poza $A$:
>    $$f_A(x) = \begin{cases} f(x) & \text{gdy } x \in A \\ 0 & \text{gdy } x \notin A \end{cases} \quad (x \in C)$$
>    Jeśli $f_A$ jest całkowalna na $C$, to $f$ jest całkowalna na $A$ oraz:
>    $$\int_A f(x)\,dx = \int_C f_A(x)\,dx$$
>    *(Wartość całki **nie zależy** od wyboru kostki $C \supseteq A$).*

> [!info] Kluczowe przykłady z wykładu
> - **Zbiory nieistotne w $\mathbb{R}^N$:** każdy zbiór skończony lub przeliczalny (np. $\mathbb{Q} \cap [0, 1]$), pojedynczy punkt, odcinek w $\mathbb{R}^2$, wykres funkcji ciągłej $y = \varphi(x)$ na $[a, b]$ w $\mathbb{R}^2$ (ma nawet miarę Jordana zero!).
> - **Modyfikacja funkcji na zbiorze miary zero:** zmiana wartości funkcji na brzegu $\partial A$ (np. zamiana nierówności $<$ na $\leqslant$ przy kole lub półkolu) **nie zmienia** wartości całki $\int_A f(x)\,dx$.

> [!warning] Pułapki kolokwialne (ważne rozróżnienie na egzamin)
> - **Przeliczalne vs skończone pokrycie:**
>   - pokrycie **co najwyżej przeliczalne** $\implies$ **zbiór nieistotny** (miary zero Lebesgue'a, używany w Twierdzeniu Lebesgue'a o całkowalności),
>   - pokrycie **skończone** $\implies$ **zbiór miary zero Jordana** (np. zbiór $\mathbb{Q} \cap [0, 1]$ jest nieistotny, ale **nie** jest mierzalny w sensie Jordana, bo jego brzeg to cały odcinek $[0, 1]$ o długości $1 > 0$).
> - **Ograniczoność zbioru $A$:** zbiór nieograniczony (np. cała płaszczyzna $\mathbb{R}^2$) nie może być zamknięty w żadnej kostce $C$, więc nie jest mierzalny w sensie Jordana.

> [!tip]- Po ludzku (intuicja)
> Zbiór **nieistotny** jest tak „cienki” (jak punkty czy krzywe na płaszczyźnie), że można go przykryć klockami o dowolnie małej łącznej objętości — dlatego wartości funkcji na nim w ogóle nie wpływają na całkę. Zbiór **mierzalny w sensie Jordana** to taki ograniczony kształt, który nie ma „rozmazanego” brzegu (jego brzeg ma zerową powierzchnię/objętość), więc jego pole lub objętość da się jednoznacznie zmierzyć od środka i od zewnątrz.

> [!example]- Dowód nieistotności zbioru przeliczalnego $A = \{a_1, a_2, \dots\} \subset \mathbb{R}^N$ oraz brak mierzalności $\mathbb{Q} \cap [0, 1]$
> - **Nieistotność zbioru przeliczalnego:** ustalmy $\varepsilon > 0$. Każdy punkt $a_k$ pokrywamy kostką $C_k$ o środku w $a_k$ i objętości $\lvert C_k \rvert = \dfrac{\varepsilon}{2^{k+1}}$. Wówczas $A \subseteq \bigcup_{k=1}^{\infty} C_k$ oraz $\sum_{k=1}^{\infty} \lvert C_k \rvert = \dfrac{\varepsilon}{2} < \varepsilon \implies A$ jest **nieistotny**.
> - **Brak mierzalności w sensie Jordana zbioru $B = \mathbb{Q} \cap [0, 1]$:** dla każdego podziału odcinka $[0, 1]$ na każdym podprzedziale funkcja $\chi_B$ przyjmuje zarówno $0$, jak i $1$, więc całka dolna wynosi $0$, a górna $1$ ($0 \neq 1 \implies B$ nie jest mierzalny w sensie Jordana).

---

← [[Definicja - Kostka N-wymiarowa i jej objętość|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Zbiór normalny i regularny|Następna]] →
