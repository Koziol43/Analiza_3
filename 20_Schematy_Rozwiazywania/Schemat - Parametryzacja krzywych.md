---
typ: schemat
tags:
  - analiza3
  - schemat
  - krzywe
  - parametryzacja
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
---
# Algorytm: Parametryzacja krzywych

> [!abstract] Podstawowe wzory parametryzacji

| Typ krzywej | Parametryzacja $r(t)$ | Standardowy przedział $t$ |
| :--- | :--- | :--- |
| **Odcinek od $A$ do $B$** | $r(t) = A + t(B - A)$ | $t \in [0, 1]$ |
| **Okrąg o środku $(x_0, y_0)$<br/>i promieniu $R$** | $x(t) = x_0 + R\cos t$<br/>$y(t) = y_0 + R\sin t$ | $t \in [0, 2\pi]$ *(pełny)*<br/>lub kąt ćwiartki |
| **Wykres funkcji $y = f(x)$** | $r(t) = \big(t, \; f(t)\big)$ | $t \in [a, b]$ *(zakres $x$)* |
| **Linia śrubowa (helisa)** | $r(t) = (R\cos t, \; R\sin t, \; at)$ | zadany przedział<br/>(np. $t \in [0, 4\pi]$) |

<svg viewBox="0 0 340 165" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-ax" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
    <marker id="arr-o" markerWidth="7" markerHeight="7" refX="5" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#f97316"/>
    </marker>
  </defs>
  <line x1="25" y1="75" x2="155" y2="75" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-ax)"/>
  <line x1="90" y1="145" x2="90" y2="15" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-ax)"/>
  <circle cx="90" cy="75" r="48" fill="none" stroke="currentColor" stroke-width="1" stroke-dasharray="3,3" opacity="0.5"/>
  <path d="M 42 75 A 48 48 0 0 0 90 123" fill="none" stroke="#f97316" stroke-width="3"/>
  <path d="M 52 104 L 58 111" stroke="#f97316" stroke-width="2.5" marker-end="url(#arr-o)"/>
  <circle cx="42" cy="75" r="3.5" fill="#f97316"/>
  <circle cx="90" cy="123" r="3.5" fill="#f97316"/>
  <text x="150" y="70" fill="currentColor" font-size="11">x</text>
  <text x="95" y="22" fill="currentColor" font-size="11">y</text>
  <text x="16" y="92" fill="#f97316" font-size="11">t=π</text>
  <text x="95" y="136" fill="#f97316" font-size="11">t=3π/2</text>
  <line x1="205" y1="130" x2="310" y2="35" stroke="#4ea8de" stroke-width="2.8"/>
  <line x1="250" y1="89" x2="263" y2="77" stroke="#4ea8de" stroke-width="2.5" marker-end="url(#arr-ax)"/>
  <circle cx="205" cy="130" r="4" fill="#22c55e"/>
  <circle cx="310" cy="35" r="4" fill="#ef4444"/>
  <text x="192" y="148" fill="#22c55e" font-size="12">A (t=0)</text>
  <text x="275" y="26" fill="#ef4444" font-size="12">B (t=1)</text>
</svg>

> [!info] Procedura krok po kroku
> 1. **Rozpoznaj typ krzywej** (odcinek, okrąg/łuk, wykres $y = f(x)$, krzywa 3D).
> 2. **Dobierz równania $r(t)$** z tabeli powyżej (przy szkieletowaniu gotowej parametryzacji wyeliminuj $t$, aby odczytać równanie kartezjańskie).
> 3. **Wyznacz dokładny przedział parametru $t$** i sprawdź punkty końcowe (zaznacz strzałką kierunek wzrostu $t$, czyli orientację krzywej).

> [!warning] Pułapki kolokwialne
> - Zamiana $\cos t$ z $\sin t$ (np. $r(t) = (2\sin t, 2\cos t)$ z zad. 4b) nadal daje ten sam okrąg, ale **zmienia punkt startowy** na $(0, 2)$ oraz **zwrot ruchu** na zgodny ze wskazówkami zegara.
> - Jeśli obie współrzędne są funkcjami liniowymi $t$, krzywa jest **odcinkiem** — wystarczy policzyć wyłącznie oba końce przedziału i połączyć je prostą ze strzałką.

> [!example]- Lista 1, zad. 4 i 5 – Rozwiązania wzorcowe
> - **Zad. 5a (odcinek od $(1, 1)$ do $(3, 4)$):**
>   $$r(t) = (1, 1) + t(3 - 1, 4 - 1) = (1 + 2t, \; 1 + 3t), \quad t \in [0, 1]$$
> - **Zad. 5b (okrąg $x^2 + y^2 = 1$ w III ćwiartce):**
>   $$r(t) = (\cos t, \; \sin t), \quad t \in \left[\pi, \; \frac{3\pi}{2}\right]$$
> - **Zad. 5c (parabola $y = 1 - x^2$ między $(-1, 0)$ a $(1, 0)$):**
>   $$r(t) = (t, \; 1 - t^2), \quad t \in [-1, 1]$$
> - **Zad. 4a (szkic $r(t) = (2 - 3t, -4t)$, $t \in [-\frac{1}{2}, \frac{1}{2}]$):**
>   Funkcje liniowe $\implies$ odcinek od punktu $r\left(-\frac{1}{2}\right) = \left(\frac{7}{2}, 2\right)$ do $r\left(\frac{1}{2}\right) = \left(\frac{1}{2}, -2\right)$, przechodzący przez $(2, 0)$ dla $t = 0$.

---

← [[Definicja - Zbiory otwarte, domknięte i zwarte|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Badanie zbieżności ciągów w przestrzeni euklidesowej|Następna]] →
