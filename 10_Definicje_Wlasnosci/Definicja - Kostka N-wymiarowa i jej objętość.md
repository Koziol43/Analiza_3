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
# Definicja - Kostka N-wymiarowa i jej objętość

> [!abstract] Kostka domknięta w $\mathbb{R}^N$, jej objętość oraz całka na kostce
> 1. **Kostką $N$-wymiarową (domkniętą)** nazywamy iloczyn kartezjański $N$ domkniętych przedziałów ograniczonych:
>    $$C = [a_1, b_1] \times [a_2, b_2] \times \dots \times [a_N, b_N] \subset \mathbb{R}^N \qquad (a_i \leqslant b_i)$$
> 2. **Objętością ($N$-wymiarową miarą)** kostki $C$ nazywamy iloczyn długości jej krawędzi:
>    $$\lvert C \rvert = \prod_{i=1}^{N} (b_i - a_i) = (b_1 - a_1)(b_2 - a_2)\cdots(b_N - a_N)$$
> 3. **Całka Riemanna na kostce $C$:** funkcja ograniczona $f: C \to \mathbb{R}$ jest **całkowalna w sensie Riemanna** na kostce $C$, jeżeli jej całka dolna i górna Darboux są sobie równe:
>    $$\underline{\int_{C}} f(x)\,dx = \overline{\int_{C}} f(x)\,dx =: \int_{C} f(x)\,dx$$
>    *(Równoważne kryterium Darboux: $\forall \varepsilon > 0$ istnieje podział $\mathcal{P}$ kostki $C$ na podkostki $C_k$ taki, że $U(f, \mathcal{P}) - L(f, \mathcal{P}) < \varepsilon$).*

<svg viewBox="0 0 360 165" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-kst" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="42" y1="138" x2="318" y2="138" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-kst)"/>
  <line x1="60" y1="152" x2="60" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-kst)"/>
  <rect x="92" y="34" width="184" height="84" fill="#4ea8de" fill-opacity="0.14" stroke="#4ea8de" stroke-width="2.2"/>
  <rect x="184" y="62" width="46" height="28" fill="#22c55e" fill-opacity="0.32" stroke="#22c55e" stroke-width="2"/>
  <line x1="138" y1="34" x2="138" y2="118" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="184" y1="34" x2="184" y2="118" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="230" y1="34" x2="230" y2="118" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="92" y1="62" x2="276" y2="62" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="92" y1="90" x2="276" y2="90" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="3,2"/>
  <line x1="92" y1="118" x2="92" y2="138" stroke="currentColor" stroke-width="1" stroke-dasharray="2,2"/>
  <line x1="276" y1="118" x2="276" y2="138" stroke="currentColor" stroke-width="1" stroke-dasharray="2,2"/>
  <line x1="60" y1="34" x2="92" y2="34" stroke="currentColor" stroke-width="1" stroke-dasharray="2,2"/>
  <line x1="60" y1="118" x2="92" y2="118" stroke="currentColor" stroke-width="1" stroke-dasharray="2,2"/>
  <text x="312" y="132" fill="currentColor" font-size="11">x₁</text>
  <text x="66" y="23" fill="currentColor" font-size="11">x₂</text>
  <text x="86" y="152" fill="currentColor" font-size="11">a₁</text>
  <text x="270" y="152" fill="currentColor" font-size="11">b₁</text>
  <text x="40" y="38" fill="currentColor" font-size="11">b₂</text>
  <text x="40" y="122" fill="currentColor" font-size="11">a₂</text>
  <text x="199" y="80" fill="#22c55e" font-size="12" font-weight="bold">Cₖ</text>
  <text x="102" y="26" fill="#4ea8de" font-size="11" font-weight="bold">Kostka C = [a₁, b₁] × [a₂, b₂] i podział P</text>
</svg>

> [!info] Własności użytkowe całki na kostce
> - **Liniowość:** $\int_C (\alpha f + \beta g)(x)\,dx = \alpha \int_C f(x)\,dx + \beta \int_C g(x)\,dx$.
> - **Monotoniczność:** $f(x) \leqslant g(x)$ na $C \implies \int_C f(x)\,dx \leqslant \int_C g(x)\,dx$, w szczególności $\left\lvert \int_C f(x)\,dx \right\rvert \leqslant \int_C \lvert f(x) \rvert\,dx$.
> - **Kostka zdegenerowana:** jeżeli dla pewnego $i$ zachodzi $a_i = b_i$, to $\lvert C \rvert = 0$ i całka po takiej kostce wynosi $0$.

> [!warning] Pułapki kolokwialne
> - **Ograniczoność funkcji jest konieczna:** w definicji całki Riemanna na kostce funkcja $f$ **musi być ograniczona** na $C$ (całki niewłaściwe wymagają osobnego przejścia granicznego).
> - **Całkę na kostce liczymy iteracyjnie:** w praktyce nie budujemy sum Darboux — przechodzimy na całki iterowane z [[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności|Twierdzenia Fubiniego]].

> [!tip]- Po ludzku (intuicja)
> Kostka $N$-wymiarowa to uogólnienie odcinka (1D), prostokąta (2D) i prostopadłościanu (3D) — najprostszy „klocek”, którego objętość liczy się mnożąc długości krawędzi. Całka Riemanna na kostce działa jak budowanie bryły pod wykresem $z = f(x, y)$ z coraz drobniejszych kolumn (sumy dolne od środka, sumy górne od zewnątrz): jeśli przy zagęszczaniu siatki oba przybliżenia spotkają się w jednej liczbie, funkcja jest całkowalna.

> [!example]- Lista 3, zad. 1.1 – Całka Riemanna na prostokącie $R = [1, 2] \times [4, 6]$
> Objętość (pole) kostki $R$ wynosi $\lvert R \rvert = (2 - 1)(6 - 4) = 2$. Ponieważ funkcja $f(x, y) = \dfrac{x}{y^2}$ jest ciągła na zwartej kostce $R$, jest całkowalna w sensie Riemanna, a z Twierdzenia Fubiniego:
> $$\iint_R \frac{x}{y^2}\,dx\,dy = \left(\int_1^2 x\,dx\right)\left(\int_4^6 \frac{1}{y^2}\,dy\right) = \left[\frac{x^2}{2}\right]_1^2 \cdot \left[-\frac{1}{y}\right]_4^6 = \frac{3}{2} \cdot \left(\frac{1}{4} - \frac{1}{6}\right) = \frac{3}{2}\cdot\frac{1}{12} = \mathbf{\frac{1}{8}}$$

---

← [[Zadanie z treścią - Maksymalizacja pola trójkąta|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Zbiór nieistotny i zbiór mierzalny w sensie Jordana|Następna]] →
