---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - lokalne_odwracanie
  - dyfeomorfizm
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Twierdzenie - Reguła łańcucha (pochodna złożenia)]]"
  - "[[Twierdzenie - O funkcji uwikłanej]]"
  - "[[Twierdzenie - O zamianie zmiennych w całce wielokrotnej]]"
---
# Twierdzenie - O lokalnym odwracaniu odwzorowań

> [!abstract] Twierdzenie o lokalnym odwracaniu (lokalnym dyfeomorfizmie)
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, $f: U \to \mathbb{R}^N$ odwzorowaniem klasy $C^1(U)$ oraz $x_0 \in U$.
>
> Jeżeli pochodna $f'(x_0): \mathbb{R}^N \to \mathbb{R}^N$ jest izomorfizmem liniowym, tzn. **jakobian w punkcie $x_0$ jest niezerowy**:
> $$\det J_f(x_0) \neq 0$$
> to istnieje otoczenie otwarte $U_0 \subseteq U$ punktu $x_0$ takie, że:
> 1. obraz $V_0 = f(U_0)$ jest zbiorem otwartym (otoczeniem punktu $y_0 = f(x_0)$),
> 2. zawężenie $f|_{U_0}: U_0 \to V_0$ jest bijekcją (odwzorowaniem wzajemnie jednoznacznym),
> 3. odwzorowanie odwrotne $g = (f|_{U_0})^{-1}: V_0 \to U_0$ jest **klasy $C^1(V_0)$**,
> 4. dla każdego $y = f(x) \in V_0$ pochodna odwzorowania odwrotnego wyraża się wzorem:
>    $$g'(y) = \big[f'(x)\big]^{-1}, \qquad J_g(y_0) = \big[J_f(x_0)\big]^{-1}$$

<svg viewBox="0 0 350 155" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-inv-b" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#4ea8de"/>
    </marker>
    <marker id="arr-inv-g" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#22c55e"/>
    </marker>
  </defs>
  <ellipse cx="75" cy="82" rx="52" ry="44" fill="#4ea8de" fill-opacity="0.16" stroke="#4ea8de" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="75" cy="82" r="4" fill="#4ea8de"/>
  <text x="42" y="32" fill="#4ea8de" font-size="12" font-weight="bold">U₀ ⊆ U</text>
  <text x="66" y="100" fill="#4ea8de" font-size="12">x₀</text>
  <path d="M 134 62 Q 175 36 216 62" fill="none" stroke="#4ea8de" stroke-width="2.2" marker-end="url(#arr-inv-b)"/>
  <path d="M 216 102 Q 175 128 134 102" fill="none" stroke="#22c55e" stroke-width="2.2" marker-end="url(#arr-inv-g)"/>
  <text x="152" y="42" fill="#4ea8de" font-size="11" font-weight="bold">f (det J_f ≠ 0)</text>
  <text x="148" y="134" fill="#22c55e" font-size="11" font-weight="bold">g = f⁻¹ ∈ C¹</text>
  <ellipse cx="275" cy="82" rx="54" ry="44" fill="#22c55e" fill-opacity="0.16" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="275" cy="82" r="4" fill="#22c55e"/>
  <text x="236" y="32" fill="#22c55e" font-size="12" font-weight="bold">V₀ = f(U₀)</text>
  <text x="252" y="100" fill="#22c55e" font-size="12">y₀ = f(x₀)</text>
</svg>

> [!info] Wzory pomocnicze do zadań
> - **Macierz odwrotna $2 \times 2$:** dla $A = \begin{bmatrix} a & b \\ c & d \end{bmatrix}$ o wyznaczniku $\det A = ad - bc \neq 0$:
>   $$A^{-1} = \frac{1}{ad - bc} \begin{bmatrix} d & -b \\ -c & a \end{bmatrix}$$
> - **Zastosowanie do całek:** odwzorowanie $g \in C^1(U)$ różnowartościowe z warunkiem $\det J_g(x) \neq 0$ jest lokalnym dyfeomorfizmem na każdym podzbiorze otwartym — to dokładnie założenie [[Twierdzenie - O zamianie zmiennych w całce wielokrotnej|twierdzenia o zamianie zmiennych]].

> [!warning] Pułapki kolokwialne
> - **Lokalność $\neq$ globalna różnowartościowość:** nawet jeśli $\det J_f(x) \neq 0$ w **każdym** punkcie dziedziny, odwzorowanie nie musi być globalnie różnowartościowe! Klasyczny kontrprzykład: $f(x, y) = (e^x \cos y, e^x \sin y)$ spełnia $\det J_f(x, y) = e^{2x} \neq 0$ wszędzie, ale $f(x, y + 2\pi) = f(x, y)$.
> - **Punkt obliczania macierzy odwrotnej:** aby znaleźć $J_g(y_0)$, najpierw ustal punkt $x_0$ taki, że $f(x_0) = y_0$, policz $J_f(x_0)$, i dopiero tę macierz odwróć.

> [!tip]- Po ludzku (intuicja)
> W Analizie 1 funkcja gładka o niezerowej pochodnej $f'(x_0) \neq 0$ jest lokalnie monotoniczna, więc da się ją odwrócić. W wielu wymiarach tę samą rolę pełni niezerowy jakobian $\det J_f(x_0) \neq 0$: gwarantuje, że transformacja nie „spłaszcza” przestrzeni w pobliżu $x_0$, więc lokalnie można ją jednoznacznie cofnąć (odwrócić), a pochodną odwrotności jest po prostu macierz odwrotna $[J_f(x_0)]^{-1}$.

> [!tip]- Związek z Twierdzeniem o funkcji uwikłanej
> Twierdzenie o lokalnym odwracaniu wynika bezpośrednio z [[Twierdzenie - O funkcji uwikłanej|twierdzenia o funkcji uwikłanej]] zastosowanego do odwzorowania $F(y, x) = f(x) - y = 0$ w punkcie $(y_0, x_0)$: warunek odwracalności $D_x F(y_0, x_0) = f'(x_0)$ daje istnienie lokalnej funkcji $x = g(y)$ klasy $C^1$ takiej, że $f(g(y)) = y$.

> [!example]- Przykład – Odwracalność lokalna współrzędnych biegunowych w $(r_0, \alpha_0) = \left(2, \frac{\pi}{6}\right)$
> Rozważmy $f(r, \alpha) = (r\cos\alpha, \; r\sin\alpha)$ dla $r > 0$.
> 1. $f \in C^1$ oraz $y_0 = f\!\left(2, \frac{\pi}{6}\right) = \left(2\cos\frac{\pi}{6}, 2\sin\frac{\pi}{6}\right) = (\sqrt{3}, 1)$.
> 2. Macierz Jacobiego:
>    $$J_f(r, \alpha) = \begin{bmatrix} \cos\alpha & -r\sin\alpha \\ \sin\alpha & r\cos\alpha \end{bmatrix} \implies J_f\!\left(2, \frac{\pi}{6}\right) = \begin{bmatrix} \frac{\sqrt{3}}{2} & -1 \\ \frac{1}{2} & \sqrt{3} \end{bmatrix}$$
> 3. Wyznacznik: $\det J_f\!\left(2, \frac{\pi}{6}\right) = \frac{3}{2} - \left(-\frac{1}{2}\right) = 2 \neq 0 \implies$ w otoczeniu $(\sqrt{3}, 1)$ istnieje odwzorowanie odwrotne $g = f^{-1}$ klasy $C^1$ oraz:
>    $$J_g(\sqrt{3}, 1) = \left[J_f\!\left(2, \frac{\pi}{6}\right)\right]^{-1} = \frac{1}{2} \begin{bmatrix} \sqrt{3} & 1 \\ -\frac{1}{2} & \frac{\sqrt{3}}{2} \end{bmatrix} = \begin{bmatrix} \frac{\sqrt{3}}{2} & \frac{1}{2} \\ -\frac{1}{4} & \frac{\sqrt{3}}{4} \end{bmatrix}$$

---

← [[Twierdzenie - O funkcji uwikłanej|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Obliczanie pochodnych kierunkowych z definicji|Następna]] →
