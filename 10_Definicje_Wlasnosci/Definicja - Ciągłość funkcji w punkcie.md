---
typ: definicja
tags:
  - analiza3
  - definicja
  - ciaglosc
  - funkcje_wielu_zmiennych
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Granica funkcji w sensie Cauchy'ego]]"
  - "[[Definicja - Granica funkcji w sensie Heinego]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
  - "[[Definicja - Wartość najmniejsza i największa funkcji na zbiorze]]"
  - "[[Schemat - Badanie ciągłości funkcji]]"
---
# Definicja - Ciągłość funkcji w punkcie

> [!abstract] Ciągłość funkcji $f: D \to \mathbb{R}$ w punkcie $P_0 \in D$
> Funkcja $f: D \to \mathbb{R}$ jest **ciągła w punkcie** $P_0 \in D$ (będącym punktem skupienia $D$), jeżeli:
> $$\lim_{P \to P_0} f(P) = f(P_0)$$
>
> - **Zapis Cauchy'ego ($\varepsilon$-$\delta$):**
>   $$\forall \varepsilon > 0 \; \exists \delta > 0 \; \forall P \in D : \big( \|P - P_0\| < \delta \implies |f(P) - f(P_0)| < \varepsilon \big)$$
> - **Zapis Heinego (ciągowy):**
>   $$\forall (P_n)_{n=1}^{\infty} \subseteq D : \left( \lim_{n \to \infty} P_n = P_0 \implies \lim_{n \to \infty} f(P_n) = f(P_0) \right)$$

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-ct" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="20" y1="92" x2="170" y2="92" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-ct)"/>
  <line x1="95" y1="160" x2="95" y2="20" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-ct)"/>
  <circle cx="95" cy="92" r="44" fill="#4ea8de" fill-opacity="0.16" stroke="#4ea8de" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="95" cy="92" r="4" fill="#22c55e"/>
  <circle cx="118" cy="76" r="3" fill="#4ea8de"/>
  <text x="163" y="86" fill="currentColor" font-size="11">x</text>
  <text x="101" y="27" fill="currentColor" font-size="11">y</text>
  <text x="64" y="108" fill="#22c55e" font-size="11">P₀ ∈ D</text>
  <text x="123" y="74" fill="#4ea8de" font-size="11">P</text>
  <text x="54" y="44" fill="#4ea8de" font-size="11">B(P₀, δ)</text>

  <path d="M 178 82 Q 210 62 242 82" fill="none" stroke="currentColor" stroke-width="1.5" marker-end="url(#arr-ct)"/>
  <text x="206" y="65" fill="currentColor" font-size="12" font-style="italic">f</text>

  <line x1="275" y1="160" x2="275" y2="20" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-ct)"/>
  <line x1="275" y1="52" x2="275" y2="132" stroke="#22c55e" stroke-width="4" opacity="0.5"/>
  <line x1="267" y1="52" x2="283" y2="52" stroke="#22c55e" stroke-width="1.8"/>
  <line x1="267" y1="132" x2="283" y2="132" stroke="#22c55e" stroke-width="1.8"/>
  <circle cx="275" cy="92" r="4" fill="#22c55e"/>
  <circle cx="275" cy="72" r="3" fill="#4ea8de"/>
  <text x="281" y="27" fill="currentColor" font-size="11">ℝ</text>
  <text x="288" y="56" fill="#22c55e" font-size="11">f(P₀) + ε</text>
  <text x="288" y="96" fill="#22c55e" font-size="11">f(P₀)</text>
  <text x="288" y="136" fill="#22c55e" font-size="11">f(P₀) − ε</text>
  <text x="242" y="75" fill="#4ea8de" font-size="11">f(P)</text>
</svg>

> [!info] Własności funkcji ciągłych, zbiory zwarte i charakteryzacja topologiczna
> - **Działania na funkcjach ciągłych:** suma, różnica, iloczyn, iloraz (przy mianowniku $\neq 0$) oraz złożenie funkcji ciągłych są funkcjami ciągłymi.
> - **Funkcje elementarne:** wielomiany wielu zmiennych oraz funkcje wymierne (wewnątrz swojej dziedziny) są ciągłe.
> - **Wejście z granicą pod funkcję ciągłą:** $\lim_{n \to \infty} f(P_n) = f\!\left(\lim_{n \to \infty} P_n\right)$.
> - **Własności funkcji ciągłych na zbiorach zwartych** (niech $K \subseteq \mathbb{R}^N$ będzie niepustym zbiorem zwartym, a $f: K \to \mathbb{R}^M$ funkcją ciągłą):
>   1. **Obraz zbioru zwartego jest zwarty:** $f(K)$ jest zbiorem zwartym w $\mathbb{R}^M$ (w szczególności ograniczonym i domkniętym).
>   2. **Twierdzenie Weierstrassa (dla $f: K \to \mathbb{R}$):** $f$ jest ograniczona na $K$ oraz osiąga na $K$ swoją wartość najmniejszą $m = \min_{x \in K} f(x)$ i największą $M = \max_{x \in K} f(x)$.
>   3. **Twierdzenie Cantora (jednostajna ciągłość):** $f$ jest jednostajnie ciągła na $K$, tzn. $\forall \varepsilon > 0 \; \exists \delta > 0 \; \forall x, y \in K : (\|x - y\| < \delta \implies \|f(x) - f(y)\| < \varepsilon)$.
> - **Topologiczna charakteryzacja ciągłości** (dla $f: \mathbb{R}^N \to \mathbb{R}^M$, a ogólniej $f: D \to \mathbb{R}^M$):
>   Funkcja $f$ jest ciągła **wtedy i tylko wtedy**, gdy:
>   - przeciwobraz $f^{-1}(U)$ każdego zbioru **otwartego** $U \subseteq \mathbb{R}^M$ jest zbiorem **otwartym** (w $D$),
>   - równoważnie: przeciwobraz $f^{-1}(F)$ każdego zbioru **domkniętego** $F \subseteq \mathbb{R}^M$ jest zbiorem **domkniętym** (w $D$).
>   *(Praktyczne zastosowanie: zbiór $\{x : g(x) < c\} = g^{-1}((-\infty, c))$ jest otwarty, a $\{x : g(x) \leqslant c\} = g^{-1}((-\infty, c])$ i $\{x : g(x) = c\} = g^{-1}(\{c\})$ są domknięte dla ciągłej $g$.)*

> [!warning] Pułapki kolokwialne
> - **Różnica względem definicji granicy:** tutaj **znika** warunek $0 < \|P - P_0\|$, a ciągi bierzemy z całego $D$ (nie $D \setminus \{P_0\}$), bo punkt $P_0$ musi należeć do dziedziny i wykres trafia dokładnie w $f(P_0)$.
> - **Ciągłość po współrzędnych $\not\implies$ ciągłość funkcji:** funkcja może być ciągła osobno względem $x$ i względem $y$, a mimo to być nieciągła w $\mathbb{R}^2$ (np. $\frac{xy}{x^2 + y^2}$ z wartością $0$ w $(0, 0)$).

> [!tip]- Intuicja
> W punkcie $P_0$ powierzchnia wykresu nie ma ani „dziury” (granica istnieje i jest równa $f(P_0)$), ani „uskoku” (wszystkie drogi prowadzą na tę samą wysokość $f(P_0)$) — mała zmiana punktu na wejściu daje małą zmianę wartości na wyjściu.

> [!example]- Lista 1, zad. 10c i 11 – Przykłady badania ciągłości i doboru parametru
> - **Zad. 10c)** $f(x, y) = \dfrac{\sqrt{1 + x^2} - \sqrt{1 + y^2}}{x^2 + y^2}$ dla $(x, y) \neq (0, 0)$, $f(0, 0) = \dfrac{1}{2}$:
>   - Dla $(x, y) \neq (0, 0)$ funkcja jest ciągła jako iloraz funkcji elementarnych.
>   - W $(0, 0)$: po usunięciu niewymierności dostajemy $\dfrac{x^2 - y^2}{(x^2 + y^2)(\sqrt{1 + x^2} + \sqrt{1 + y^2})}$. Dla $P_n = \left(\frac{1}{n}, 0\right)$ granica wynosi $\frac{1}{2}$, a dla $Q_n = \left(0, \frac{1}{n}\right)$ wynosi $-\frac{1}{2}$. Brak granicy $\implies$ funkcja **nieciągła w $(0, 0)$** (ciągła w $\mathbb{R}^2 \setminus \{(0, 0)\}$).
> - **Zad. 11)** Dobór parametru $a$, aby $f(x, y) = \dfrac{x^2 y^4}{x^2 + y^8}$ dla $(x, y) \neq (0, 0)$ oraz $f(0, 0) = a$ była ciągła w $\mathbb{R}^2$:
>   - Ponieważ $0 \leqslant \dfrac{x^2}{x^2 + y^8} \leqslant 1$, mamy $0 \leqslant \dfrac{x^2 y^4}{x^2 + y^8} \leqslant y^4 \xrightarrow{(x, y) \to (0, 0)} 0$.
>   - Z tw. o trzech funkcjach $\lim_{(x, y) \to (0, 0)} f(x, y) = 0 \implies$ ciągłość zachodzi dla **$a = 0$**.

---

← [[Definicja - Granica funkcji w sensie Cauchy'ego|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Wyznaczanie i rysowanie dziedziny funkcji w układzie współrzędnych|Następna]] →
