---
typ: schemat
tags:
  - analiza3
  - schemat
  - topologia
  - zbiory
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
---
# Algorytm: Określanie cech topologicznych zbiorów

```mermaid
flowchart TD
    A["Zbiór $$D \subseteq \mathbb{R}^N$$:<br/>sprawdź nierówności i naszkicuj brzeg"] --> B{"Jakie są znaki<br/>nierówności?"}
    B -->|"Same ostre"| C["OTWARTY (z definicji kuli)<br/>Weź $$x_0 \in D$$, policz $$d_i \gt 0$$<br/>i ustaw $$r = \frac{1}{2}\min(d_i)$$"]
    B -->|"Same nieostre lub równość"| D["DOMKNIĘTY (ciągowo)<br/>Weź zbieżny $$(x_n) \subset D$$,<br/>przejdź z granicą w nierównościach"]
    B -->|"Mieszane"| E["Ani otwarty, ani domknięty<br/>Obal: punkt brzegu + kula<br/>oraz ciąg z $$D$$ do $$x_0 \notin D$$"]
    C --> F["Obal domkniętość ciągiem<br/>$$\implies$$ NIEZWARTY"]
    E --> F
    D --> G{"Czy istnieje $$R \gt 0$$:<br/>$$\Vert x \Vert \leqslant R$$ na $$D$$?"}
    G -->|"Tak"| H["ZWARTY<br/>(Tw. Heinego-Borela)"]
    G -->|"Nie"| I["Nieograniczony i niezwarty<br/>Wskaż $$(x_n) \subset D$$:<br/>$$\Vert x_n \Vert \to +\infty$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A start
    class B,G dec
    class C,D,H ok
    class E,F,I warn
```

<svg viewBox="0 0 380 185" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <polygon points="25,145 125,145 175,45 75,45" fill="#4ea8de" fill-opacity="0.14" stroke="#4ea8de" stroke-width="2" stroke-dasharray="5,4"/>
  <line x1="105" y1="90" x2="105" y2="145" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.7"/>
  <line x1="105" y1="90" x2="105" y2="45" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.7"/>
  <line x1="105" y1="90" x2="63" y2="69" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.7"/>
  <line x1="105" y1="90" x2="143" y2="109" stroke="currentColor" stroke-width="1.2" stroke-dasharray="3,3" opacity="0.7"/>
  <circle cx="105" cy="90" r="20" fill="#22c55e" fill-opacity="0.22" stroke="#22c55e" stroke-width="2"/>
  <circle cx="105" cy="90" r="3" fill="#22c55e"/>
  <text x="16" y="24" fill="#22c55e" font-size="12" font-weight="bold">Otwarty: r = ½ min{dᵢ}</text>
  <text x="109" y="132" fill="currentColor" font-size="10">d₁</text>
  <text x="109" y="61" fill="currentColor" font-size="10">d₂</text>
  <text x="69" y="88" fill="currentColor" font-size="10">d₃</text>
  <text x="131" y="96" fill="currentColor" font-size="10">d₄</text>
  <text x="90" y="168" fill="#4ea8de" font-size="11">B((x₀,y₀), r) ⊂ D</text>

  <polygon points="245,145 325,145 365,65 285,65" fill="#4ea8de" fill-opacity="0.14" stroke="#4ea8de" stroke-width="2"/>
  <circle cx="245" cy="145" r="28" fill="#ef4444" fill-opacity="0.14" stroke="#ef4444" stroke-width="1.8" stroke-dasharray="4,3"/>
  <circle cx="245" cy="145" r="3.5" fill="#ef4444"/>
  <circle cx="231" cy="145" r="3.5" fill="#f97316"/>
  <text x="208" y="24" fill="#ef4444" font-size="12" font-weight="bold">Nieotwarty: (x̃, ỹ) ∉ D</text>
  <text x="249" y="160" fill="#ef4444" font-size="11">(0, 0) ∈ D</text>
  <text x="197" y="136" fill="#f97316" font-size="11">(-r/2, 0)</text>
  <text x="248" y="175" fill="#ef4444" font-size="11">B((0,0), r) ⊄ D</text>
</svg>

> [!abstract] Cztery procedury z ćwiczeń (standard kolokwialny)

| Cecha | Krok 1 (Start) | Krok 2 (Kluczowy dowód) |
| :--- | :--- | :--- |
| **Otwarty** | Weź dowolny punkt<br/>$x_0 \in D$ i policz odległości<br/>$d_1, \dots, d_k > 0$ od brzegów | Ustaw $r = \frac{1}{2}\min\{d_1, \dots, d_k\} > 0$<br/>i wykaż: $\forall \tilde{x} \in B(x_0, r) \implies \tilde{x} \in D$<br/>(punkt nie przekroczy brzegu) |
| **Nieotwarty** | Wybierz konkretny punkt<br/>na brzegu należącym do $D$<br/>(np. $x_0 = (0, 0) \in D$) | Dla dowolnego $r > 0$ wskaż punkt<br/>$\tilde{x}$ (np. przesunięty o $\frac{r}{2}$ poza $D$)<br/>i sprawdź: $\|\tilde{x} - x_0\| < r$ oraz $\tilde{x} \notin D$ |
| **Domknięty** | Weź dowolny **zbieżny** ciąg<br/>$(x_n) \subset D$ o granicy<br/>$x_0 = \lim_{n \to \infty} x_n$ | Przepisz nierówności na postać<br/>$a_n \geqslant a$ lub $a_n \leqslant a$ i przejdź<br/>do granicy: $\lim a_n \geqslant a \implies x_0 \in D$ |
| **Niedomknięty** | Wskaż konkretny ciąg<br/>$(x_n)$ i sprawdź, że<br/>$\forall_n \; x_n \in D$ | Policz granicę $x_0 = \lim_{n \to \infty} x_n$<br/>i pokaż, że $x_0 \notin D$<br/>(łamie ostrą nierówność) |

> [!info] Ograniczoność i zwartość (Twierdzenie Heinego-Borela w $\mathbb{R}^N$)
> - **Ograniczony:** wykaż istnienie stałej $R > 0$ takiej, że $\|x\| \leqslant R$ dla każdego $x \in D$ (lub ogranicz każdą współrzędną osobno).
> - **Nieograniczony:** wskaż ciąg $(x_n) \subset D$ spełniający $\lim_{n \to \infty} \|x_n\| = +\infty$.
> - **Zwarty:** $D$ jest zwarty $\iff$ $D$ jest jednocześnie **domknięty i ograniczony**.

> [!warning] Pułapki kolokwialne
> - **Przejście graniczne zachowuje wyłącznie nierówności nieostre:**
>   $$\forall_n \; a_n \geqslant a \implies \lim_{n \to \infty} a_n \geqslant a \qquad \text{(oraz analogicznie dla } \leqslant\text{)}$$
>   Nierówność ostra ($a_n > a$) w granicy może zamienić się w równość (np. $\frac{1}{n} > 0$, ale $\lim \frac{1}{n} = 0$).
> - Przy dowodzeniu domkniętości z porównaniem dwóch zmiennych (np. $y_n \leqslant x_n$) przenieś zmienne na jedną stronę ($y_n - x_n \leqslant 0$), aby wprost zastosować własność granicy ciągu $a_n = y_n - x_n$.
> - Przy obalaniu otwartości zawsze sprawdź **oba** warunki dla punktu $\tilde{x}$: że leży w kuli ($\|\tilde{x} - x_0\| < r$, np. $\frac{r}{2} < r$) oraz że łamie konkretny warunek definicji $D$.
> - Przy obalaniu domkniętości upewnij się, że **wszystkie** wyrazy ciągu $(x_n)$ należą do $D$ (nie tylko od pewnego $n$, albo jawnie napisz dla $n \geqslant n_0$).

> [!tip]- Metoda alternatywna: przeciwobrazy funkcji ciągłych (szybki skrót)
> Jeśli prowadzący dopuszcza metody topologiczne zamiast definicji kuli/ciągowej:
> - Dla ciągłej funkcji $f: \mathbb{R}^N \to \mathbb{R}$ przeciwobraz zbioru otwartego $f^{-1}(U)$ jest **otwarty**, a domkniętego $f^{-1}(F)$ jest **domknięty**.
> - Skończony przekrój i iloczyn kartezjański zbiorów otwartych są otwarte; dowolny przekrój i iloczyn kartezjański zbiorów domkniętych są domknięte.

> [!example]- Przykład z ćwiczeń – Równoległobok otwarty i domknięty (wszystkie 4 dowody)
> **1. Zbiór otwarty (i niedomknięty):** $D = \{(x, y) \in \mathbb{R}^2 : 0 < y < 10, \; y < x, \; y > x - 10\}$
> - **Dowód otwartości:** Weźmy dowolny punkt $(x_0, y_0) \in D$. Wyznaczamy odległości od czterech prostych brzegowych:
>   $$d_1 = d\big((x_0, y_0), \, y = 0\big), \quad d_2 = d\big((x_0, y_0), \, y = 10\big),$$
>   $$d_3 = d\big((x_0, y_0), \, y = x\big), \quad d_4 = d\big((x_0, y_0), \, y = x - 10\big).$$
>   Ponieważ $(x_0, y_0)$ spełnia ostre nierówności, wszystkie odległości są dodatnie ($d_1, d_2, d_3, d_4 > 0$). Przyjmujemy:
>   $$r = \frac{1}{2}\min\{d_1, d_2, d_3, d_4\} > 0.$$
>   Dla każdego punktu $(\tilde{x}, \tilde{y}) \in B\big((x_0, y_0), r\big)$ zachodzi $\|(\tilde{x}, \tilde{y}) - (x_0, y_0)\| < r < d_i$ ($i = 1, 2, 3, 4$), więc punkt $(\tilde{x}, \tilde{y})$ nie może przekroczyć żadnej z prostych brzegowych — leży po tej samej stronie każdej z nich, zatem $(\tilde{x}, \tilde{y}) \in D$. Stąd $B\big((x_0, y_0), r\big) \subset D$, czyli $D$ jest **otwarty**.
> - **Dowód niedomkniętości:** Bierzemy ciąg $(x_n, y_n) = \left(5, \frac{1}{n}\right)$ dla $n \geqslant 1$.
>   - Sprawdzenie przynależności: $0 < \frac{1}{n} \leqslant 1 < 10$, $\frac{1}{n} < 5$ oraz $\frac{1}{n} > 5 - 10 = -5$, więc $\forall_n \; (x_n, y_n) \in D$.
>   - Granica: $\lim_{n \to \infty} (x_n, y_n) = (5, 0) \notin D$, bo nie spełnia warunku $0 < y$ ($\sim(0 < 0)$). Zatem $D$ jest **niedomknięty** (i **niezwarty**).
>
> **2. Zbiór domknięty (i nieotwarty):** $D = \{(x, y) \in \mathbb{R}^2 : 0 \leqslant y \leqslant 10, \; y \leqslant x, \; y \geqslant x - 10\}$
> - **Dowód domkniętości (ciągowy):** Weźmy dowolny **zbieżny** ciąg $(x_n, y_n) \subset D$ oraz niech $(x_0, y_0) = \lim_{n \to \infty} (x_n, y_n)$. Dla każdego $n \in \mathbb{N}$ zachodzą nierówności:
>   $$0 \leqslant y_n \leqslant 10 \quad \land \quad y_n - x_n \leqslant 0 \quad \land \quad y_n - x_n \geqslant -10.$$
>   Ponieważ przejście graniczne zachowuje nieostre nierówności ($\forall_n \; a_n \geqslant a \implies \lim_{n \to \infty} a_n \geqslant a$), otrzymujemy:
>   $$0 \leqslant y_0 \leqslant 10 \quad \land \quad y_0 - x_0 \leqslant 0 \; (y_0 \leqslant x_0) \quad \land \quad y_0 - x_0 \geqslant -10 \; (y_0 \geqslant x_0 - 10).$$
>   Stąd $(x_0, y_0) \in D$, więc $D$ jest **domknięty** (ponadto ograniczony: $x \in [0, 20], \, y \in [0, 10]$, więc **zwarty**).
> - **Dowód nieotwartości:** Wybieramy punkt $(0, 0) \in D$. Dla dowolnego $r > 0$ wskazujemy punkt $(\tilde{x}, \tilde{y}) = \left(-\frac{r}{2}, 0\right)$:
>   - Należy do kuli: $\left\|\left(-\frac{r}{2}, 0\right) - (0, 0)\right\| = \frac{r}{2} < r \implies (\tilde{x}, \tilde{y}) \in B\big((0, 0), r\big)$.
>   - Nie należy do $D$: nie spełnia warunku $y \leqslant x$ (bo $0 \leqslant -\frac{r}{2}$ jest fałszem dla $r > 0$).
>   Stąd $\forall r > 0 : B\big((0, 0), r\big) \not\subset D$, czyli $D$ jest **nieotwarty**.

> [!example]- Lista 1, zad. 8 – Zastosowanie metod z ćwiczeń do zadań z listy
> - **8b) Pierścień $D = \{(x, y) \in \mathbb{R}^2 : 1 \leqslant x^2 + y^2 \leqslant 4\}$:**
>   - *Domknięty:* dla dowolnego zbieżnego ciągu $(x_n, y_n) \subset D$ mamy $1 \leqslant x_n^2 + y_n^2 \leqslant 4$; przechodząc do granicy: $1 \leqslant x_0^2 + y_0^2 \leqslant 4 \implies (x_0, y_0) \in D$.
>   - *Ograniczony:* $\|(x, y)\| \leqslant 2 \implies$ **zwarty**. *Nieotwarty:* dla $(2, 0) \in D$ i dowolnego $r > 0$ punkt $\left(2 + \frac{r}{2}, 0\right) \in B((2, 0), r)$, ale nie należy do $D$.
> - **8g) Ośmiościan $D = \{(x, y, z) \in \mathbb{R}^3 : |x| + |y| + |z| = 2\}$:**
>   - *Domknięty:* dla zbieżnego $(x_n, y_n, z_n) \subset D$ z ciągłości modułu $\lim(|x_n| + |y_n| + |z_n|) = |x_0| + |y_0| + |z_0| = 2 \implies (x_0, y_0, z_0) \in D$.
>   - *Ograniczony:* $|x|, |y|, |z| \leqslant 2 \implies \|(x, y, z)\| \leqslant 2 \implies$ **zwarty**.
> - **8h) Walec odcięty $D = \{(x, y, z) \in \mathbb{R}^3 : x^2 + y^2 < 4, \; z \geqslant -3\}$:**
>   - *Nieotwarty:* $P_0 = (0, 0, -3) \in D$; dla każdego $r > 0$ punkt $Q = \left(0, 0, -3 - \frac{r}{2}\right)$ spełnia $\|Q - P_0\| = \frac{r}{2} < r$, ale $Q \notin D$.
>   - *Niedomknięty:* ciąg $P_n = \left(2 - \frac{1}{n}, 0, 0\right) \subset D$ zbiega do $(2, 0, 0) \notin D$.
>   - *Nieograniczony:* ciąg $P_n = (0, 0, n) \subset D$ ma $\|P_n\| = n \to +\infty \implies$ **niezwarty**.

---

← [[Schemat - Badanie zbieżności ciągów w przestrzeni euklidesowej|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Określanie czy zbiór jest otwarty, domknięty czy zwarty|Następna]] →
