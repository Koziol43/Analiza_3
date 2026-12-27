---
typ: definicja
tags:
  - analiza3
  - definicja
  - calka_riemanna
  - kostka
  - calka_wielokrotna
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana]]"
  - "[[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności]]"
---
# Definicja - Kostka $N$-wymiarowa i jej objętość

> [!abstract] Kostka domknięta w $\mathbb{R}^N$, jej objętość oraz całka na kostce
> 1. **Kostką $N$-wymiarową (domkniętą)** nazywamy iloczyn kartezjański $N$ domkniętych przedziałów ograniczonych:
>    $$C = [a_1, b_1] \times [a_2, b_2] \times \dots \times [a_N, b_N] \subset \mathbb{R}^N \qquad (a_i \leqslant b_i)$$
> 2. **Objętością ($N$-wymiarową miarą)** kostki $C$ nazywamy iloczyn długości jej krawędzi:
>    $$\lvert C \rvert = \prod_{i=1}^{N} (b_i - a_i) = (b_1 - a_1)(b_2 - a_2)\cdots(b_N - a_N)$$
> 3. **Całka Riemanna na kostce $C$:** funkcja ograniczona $f: C \to \mathbb{R}$ jest **całkowalna w sensie Riemanna** na kostce $C$, jeżeli jej całka dolna i górna Darboux są sobie równe:
>    $$\underline{\int_{C}} f(x)\,dx = \overline{\int_{C}} f(x)\,dx =: \int_{C} f(x)\,dx$$
>    *(Równoważne kryterium Darboux: $\forall \varepsilon > 0$ istnieje podział $\mathcal{P}$ kostki $C$ na podkostki $C_k$ taki, że $U(f, \mathcal{P}) - L(f, \mathcal{P}) < \varepsilon$).*

> [!info] Własności użytkowe całki na kostce
> - **Liniowość:** $\int_C (\alpha f + \beta g)(x)\,dx = \alpha \int_C f(x)\,dx + \beta \int_C g(x)\,dx$.
> - **Monotoniczność:** $f(x) \leqslant g(x)$ na $C \implies \int_C f(x)\,dx \leqslant \int_C g(x)\,dx$, w szczególności $\left\lvert \int_C f(x)\,dx \right\rvert \leqslant \int_C \lvert f(x) \rvert\,dx$.
> - **Kostka zdegenerowana:** jeżeli dla pewnego $i$ zachodzi $a_i = b_i$, to $\lvert C \rvert = 0$ i całka po takiej kostce wynosi $0$.

> [!warning] Pułapki kolokwialne
> - **Ograniczoność funkcji jest konieczna:** w definicji całki Riemanna na kostce funkcja $f$ **musi być ograniczona** na $C$ (całki niewłaściwe wymagają osobnego przejścia granicznego).
> - **Całkę na kostce liczymy iteracyjnie:** w praktyce nie budujemy sum Darboux — przechodzimy na całki iterowane z [[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności|Twierdzenia Fubiniego]].
