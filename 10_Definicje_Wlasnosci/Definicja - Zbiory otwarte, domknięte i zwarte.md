---
typ: definicja
tags:
  - analiza3
  - definicja
  - topologia
  - zbiory
  - przestrzen_Rn
aliases:
  - "Twierdzenie Heinego-Borela"
  - "Topologia RN"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Schemat - Badanie zbieżności ciągów w przestrzeni euklidesowej]]"
  - "[[Schemat - Określanie cech topologicznych zbiorów]]"
---
# Definicja - Zbiory otwarte, domknięte i zwarte

> [!abstract] Kule i struktura zbioru $D \subseteq \mathbb{R}^N$
> Dla $x_0 \in \mathbb{R}^N$ oraz $r > 0$:
> - **Kula otwarta:** $B(x_0, r) = \{x \in \mathbb{R}^N : \Vert{}x - x_0\Vert{} < r\}$ *(często też $K(x_0, r)$)*.
> - **Kula domknięta:** $\overline{B}(x_0, r) = \{x \in \mathbb{R}^N : \Vert{}x - x_0\Vert{} \leqslant r\}$.
> - **Wnętrze ($\operatorname{int} D$):** zbiór punktów wewnętrznych, tzn. $x_0 \in \operatorname{int} D \iff \exists r > 0 : B(x_0, r) \subseteq D$.
> - **Brzeg ($\partial D$):** $x_0 \in \partial D \iff \forall r > 0 : B(x_0, r) \cap D \neq \emptyset \;\land\; B(x_0, r) \cap (\mathbb{R}^N \setminus D) \neq \emptyset$.
> - **Domknięcie ($\overline{D}$):** $\overline{D} = D \cup \partial D$ (zbiór wszystkich granic zbieżnych ciągów o wyrazach z $D$).

<svg viewBox="0 0 360 170" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <path d="M 65 45 C 120 15, 235 20, 265 70 C 290 115, 225 155, 145 148 C 75 142, 35 85, 65 45 Z" fill="#4ea8de" fill-opacity="0.16" stroke="#4ea8de" stroke-width="2.2"/>
  <circle cx="135" cy="88" r="28" fill="#22c55e" fill-opacity="0.18" stroke="#22c55e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <circle cx="135" cy="88" r="3.5" fill="#22c55e"/>
  <line x1="135" y1="88" x2="159" y2="74" stroke="#22c55e" stroke-width="1.4"/>
  <circle cx="263" cy="70" r="24" fill="#ef4444" fill-opacity="0.16" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="4,3"/>
  <circle cx="263" cy="70" r="3.5" fill="#ef4444"/>
  <text x="82" y="54" fill="#4ea8de" font-size="14" font-weight="bold">D</text>
  <text x="108" y="132" fill="#22c55e" font-size="12">x₀ ∈ int D</text>
  <text x="148" y="75" fill="#22c55e" font-size="11">r</text>
  <text x="275" y="108" fill="#ef4444" font-size="12">x_b ∈ ∂D</text>
  <text x="295" y="40" fill="currentColor" font-size="12">ℝᴺ \ D</text>
</svg>

## Formalne klasyfikacje zbiorów

| Typ zbioru | Definicja formalna | Równoważna charakteryzacja |
| :--- | :--- | :--- |
| **Otwarty** | $\forall x_0 \in D \; \exists r > 0 :$<br/>$B(x_0, r) \subseteq D$ | $D = \operatorname{int} D$<br/>(dopełnienie $D^c$ jest domknięte) |
| **Domknięty** | Dopełnienie $D^c = \mathbb{R}^N \setminus D$<br/>jest zbiorem otwartym | **Ciągowa:** $\forall (x_n) \subseteq D :$<br/>$(\lim x_n = x_0 \implies x_0 \in D)$<br/>oraz $D = \overline{D}$ ($\partial D \subseteq D$) |
| **Ograniczony** | $\exists R > 0 \; \forall x \in D :$<br/>$\Vert{}x\Vert{} \leqslant R$ | $D \subseteq \overline{B}(0, R)$<br/>(mieści się w skończonej kuli) |
| **Zwarty** | **Ciągowa:** każdy ciąg $(x_n) \subseteq D$<br/>ma podciąg $(x_{n_k})$ zbieżny<br/>do $x_0 \in D$ | **Tw. Heinego-Borela (w $\mathbb{R}^N$):**<br/>$D$ jest jednocześnie<br/>**domknięty i ograniczony** |

> [!info] Narzędzia dowodowe (przeciwobrazy i operacje)
> 1. **Przeciwobraz funkcji ciągłej $f: \mathbb{R}^N \to \mathbb{R}$:**
>    - $U \subseteq \mathbb{R}$ otwarty $\implies f^{-1}(U)$ jest **otwarty**,
>    - $F \subseteq \mathbb{R}$ domknięty $\implies f^{-1}(F)$ jest **domknięty**.
> 2. **Operacje zachowujące własność:**
>    - **Otwarte:** dowolna suma, **skończony** przekrój, iloczyn kartezjański.
>    - **Domknięte:** **skończona** suma, dowolny przekrój, iloczyn kartezjański.

> [!warning] Pułapki kolokwialne
> - „Nieotwarty” **nie oznacza** „domknięty”. Zbiór może nie być ani otwarty, ani domknięty (np. $[0, 1)$), a zbiory $\emptyset$ oraz $\mathbb{R}^N$ są **jednocześnie** otwarte i domknięte.
> - Twierdzenie Heinego-Borela (zwartość $\iff$ domkniętość + ograniczoność) działa w przestrzeniach skończenie wymiarowych $\mathbb{R}^N$ — na Analizie 3 możesz z niego korzystać wprost.

> [!tip]- Po ludzku (intuicja)
> Zbiór **otwarty** to pokój bez ścian — stojąc w dowolnym jego punkcie, zawsze możesz zrobić mały krok w każdą stronę i nadal zostać w środku. Zbiór **domknięty** zawiera swój cały „płot” (brzeg), więc nie da się z niego uciec ciągiem zbieżnym, a zbiór **zwarty** w $\mathbb{R}^N$ to po prostu zbiór domknięty i „mieszczący się w pudełku” (ograniczony) — na takich zbiorach funkcje ciągłe zawsze osiągają swoje minimum i maksimum.

> [!tip]- Zaprzeczenia do dowodów na „NIE” (ściągawka kwantyfikatorowa)
> - **NIE jest otwarty:** $\exists x_0 \in D \; \forall r > 0 \; \exists y \in B(x_0, r) : y \notin D$ *(wskaż punkt na brzegu należącym do $D$ i punkt tuż poza nim w odległości $< r$)*.
> - **NIE jest domknięty:** $\exists (x_n) \subseteq D : \lim_{n \to \infty} x_n = x_0 \;\land\; x_0 \notin D$ *(wskaż ciąg z $D$ uciekający na brakujący brzeg)*.
> - **NIE jest ograniczony:** $\exists (x_n) \subseteq D : \lim_{n \to \infty} \Vert{}x_n\Vert{} = +\infty$.

> [!example]- Porównanie trzech klasycznych zbiorów w $\mathbb{R}^2$
> - **Otwarty, niezwarty:** $D_1 = \{(x, y) : x^2 + y^2 < 4\}$ (kula otwarta — ciąg $\left(2 - \frac{1}{n}, 0\right) \in D_1$ zbiega do $(2, 0) \notin D_1$, więc nie jest domknięty).
> - **Domknięty i zwarty:** $D_2 = \{(x, y) : 1 \leqslant x^2 + y^2 \leqslant 4\}$ (przeciwobraz $[1, 4]$ przez funkcję ciągłą, ograniczony normą $\leqslant 2$ $\implies$ zwarty z Tw. Heinego-Borela).
> - **Domknięty, ale niezwarty:** $D_3 = \{(x, y) : \lvert x \rvert \leqslant 1, \; \lvert y \rvert \geqslant 2\}$ (domknięty, lecz ciąg $(0, n) \in D_3$ ma normę $n \to +\infty$, więc nieograniczony).

---

← [[Definicja - Zbieżność ciągów w przestrzeni euklidesowej|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Parametryzacja krzywych|Następna]] →
