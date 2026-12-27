---
typ: schemat
tags:
  - analiza3
  - schemat
  - poziomice
  - wykresy
  - funkcje_wielu_zmiennych
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Poziomica wykresu]]"
  - "[[Zestawienie - Popularne wykresy, powierzchnie i bryły]]"
---
# Algorytm: Szkicowanie wykresów na podstawie poziomic

```mermaid
flowchart TD
    A["Zapisz równanie poziomicy<br/>$$f(x, y) = c$$"] --> B["Wyznacz zbiór wartości $$Z_f$$<br/>(zakres $$c$$, dla którego krzywa istnieje)"]
    B --> C["Sprowadź $$f(x, y) = c$$ do postaci<br/>kanonicznej i wypisz przypadki<br/>brzegowe (punkt, $$\emptyset$$)"]
    C --> D["Naszkicuj 3–4 poziomice w 2D ($$OXY$$)<br/>LINIĄ CIĄGŁĄ i podpisz wartości $$c$$"]
    D --> E["Podnieś poziomice na wysokości<br/>$$z = c$$ i połącz przekrojami<br/>w wykres 3D ($$OXYZ$$)"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D,E start
    class B ok
```

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-pz" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="15" y1="88" x2="165" y2="88" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pz)"/>
  <line x1="90" y1="160" x2="90" y2="16" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pz)"/>
  <line x1="30" y1="148" x2="150" y2="28" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="30" y1="28" x2="150" y2="148" stroke="currentColor" stroke-width="1.2" stroke-dasharray="4,3"/>
  <path d="M 122 50 Q 104 88 122 126" fill="none" stroke="#4ea8de" stroke-width="2"/>
  <path d="M 58 50 Q 76 88 58 126" fill="none" stroke="#4ea8de" stroke-width="2"/>
  <path d="M 52 56 Q 90 74 128 56" fill="none" stroke="#f97316" stroke-width="2"/>
  <path d="M 52 120 Q 90 102 128 120" fill="none" stroke="#f97316" stroke-width="2"/>
  <text x="157" y="82" fill="currentColor" font-size="11">x</text>
  <text x="95" y="23" fill="currentColor" font-size="11">y</text>
  <text x="126" y="92" fill="#4ea8de" font-size="10">c&gt;0</text>
  <text x="94" y="54" fill="#f97316" font-size="10">c&lt;0</text>
  <text x="24" y="168" fill="currentColor" font-size="11">Poziomice x² − y² = c (2D)</text>

  <line x1="275" y1="155" x2="275" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pz)"/>
  <line x1="275" y1="95" x2="345" y2="95" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pz)"/>
  <line x1="275" y1="95" x2="215" y2="132" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-pz)"/>
  <path d="M 235 42 Q 275 148 315 42" fill="none" stroke="#4ea8de" stroke-width="2.2"/>
  <path d="M 225 135 Q 275 55 325 135" fill="none" stroke="#f97316" stroke-width="2.2"/>
  <circle cx="275" cy="95" r="3" fill="currentColor"/>
  <text x="281" y="24" fill="currentColor" font-size="11">z</text>
  <text x="338" y="89" fill="currentColor" font-size="11">y</text>
  <text x="206" y="130" fill="currentColor" font-size="11">x</text>
  <text x="316" y="46" fill="#4ea8de" font-size="10">z=x²</text>
  <text x="318" y="143" fill="#f97316" font-size="10">z=−y²</text>
  <text x="220" y="168" fill="currentColor" font-size="11">Główne parabole siodła (3D)</text>
</svg>

> [!abstract] Procedura 4 kroków
> 1. **Przyrównaj wzór do stałej $c$:** zapisz $f(x, y) = c$ i wyznacz przedział wartości $c$, dla których równanie nie jest sprzeczne.
> 2. **Sklasyfikuj krzywe:** sprowadź równanie do postaci kanonicznej (np. $x^2 + y^2 = R^2(c)$, $y = ax + b(c)$ lub $x^2 - y^2 = c$).
> 3. **Narysuj oba układy współrzędnych:** osobno płaszczyznę $OXY$ z rodzina poziomic (podpisując wartości $c$) oraz osobno układ przestrzenny $OXYZ$.
> 4. **Użyj przekrojów pionowych ($x = 0$ oraz $y = 0$):** pozwalają one od razu narysować profil powierzchni w 3D bez układania dziesiątek elips.

> [!info] Tabela przekładu z 2D na 3D

| Poziomice w 2D ($OXY$) | Zmiana ze wzrostem $c$ | Powierzchnia w 3D ($OXYZ$) |
| :--- | :--- | :--- |
| Współśrodkowe okręgi | Promień rośnie jak $\sqrt{c}$ | **Paraboloida eliptyczna** („miska”) |
| Współśrodkowe okręgi | Promień rośnie liniowo jak $\lvert c \rvert$ | **Stożek kołowy** (ostry wierzchołek) |
| Rodzina prostych równoległych | Stały przesuw dla stałego $\Delta c$ | **Płaszczyzna** lub **walec** |
| Dwie rodziny hiperbol + krzyż $y = \pm x$ | Odsuwają się od środka | **Paraboloida hiperboliczna** („siodło”) |

> [!warning] Pułapki kolokwialne
> - **Pełny zakres parametru $c$:** w zad. 3e ($f(x, y) = -\sqrt{9 - y^2}$) samo $c \leqslant 0$ nie wystarczy — z warunku $y^2 = 9 - c^2 \geqslant 0$ wynika $c \in [-3, 0]$.
> - **Powierzchnia dzwonowata ($z = \frac{1}{1 + x^2 + y^2}$, zad. 3d):** przyjmuje wyłącznie wartości z przedziału $(0, 1]$, więc wykres **nie dotyka** punktu $(0, 0, 0)$ i nie schodzi pod płaszczyznę $OXY$ — opada asymptotycznie do $z = 0$.
> - **Styl rysowania poziomic:** w 2D poziomice rysuj **linią ciągłą** (przerywaną zostaw na wykluczone brzegi w zadaniach o dziedzinie) i zawsze podpisuj osie $x, y, z$.

> [!tip]- Szybkie triki do szkicowania w 3D (płaszczyzna, dzwon, siodło)
> - **Płaszczyzna ($z = x + y - 1$):** zamiast układać równoległe proste w 3D, wyznacz 3 punkty przecięcia z osiami: $(1, 0, 0)$, $(0, 1, 0)$ i $(0, 0, -1)$, a następnie połącz je w trójkąt.
> - **Siodło ($z = x^2 - y^2$):** narysuj dwie główne parabole w $(0,0,0)$ — wzdłuż osi $x$ skierowaną w górę ($z = x^2$) oraz wzdłuż osi $y$ skierowaną w dół ($z = -y^2$) — a następnie połącz ich ramiona łukami równoległymi do drugiej paraboli.

> [!example]- Lista 1, zad. 3 – Kompletne zestawienie poziomic i wykresów (3a–3g)
> - **3a) $f(x, y) = x^2 + y^2$:**
>   - $x^2 + y^2 = c$: dla $c > 0$ okręgi o środku $(0,0)$ i promieniu $\sqrt{c}$; dla $c = 0$ punkt $(0,0)$; dla $c < 0$ zbiór $\emptyset$.
>   - *Wykres 3D:* paraboloida obrotowa skierowana w górę o wierzchołku $(0, 0, 0)$.
> - **3b) $f(x, y) = 2 - x^2 - y^2$:**
>   - $x^2 + y^2 = 2 - c$: dla $c < 2$ okręgi o promieniu $\sqrt{2 - c}$; dla $c = 2$ punkt $(0,0)$; dla $c > 2$ zbiór $\emptyset$.
>   - *Wykres 3D:* odwrócona paraboloida obrotowa skierowana w dół o wierzchołku $(0, 0, 2)$.
> - **3c) $f(x, y) = x + y - 1$:**
>   - $y = -x + c + 1$ dla każdego $c \in \mathbb{R}$: rodzina prostych równoległych o współczynniku kierunkowym $-1$.
>   - *Wykres 3D:* płaszczyzna ukośna przechodząca przez punkty $(1,0,0)$, $(0,1,0)$ i $(0,0,-1)$.
> - **3d) $f(x, y) = \dfrac{1}{1 + x^2 + y^2}$:**
>   - $x^2 + y^2 = \dfrac{1 - c}{c}$: dla $c \in (0, 1)$ okręgi o promieniu $\sqrt{\frac{1-c}{c}}$; dla $c = 1$ punkt $(0,0)$; dla $c \leqslant 0$ lub $c > 1$ zbiór $\emptyset$.
>   - *Wykres 3D:* obrotowa powierzchnia dzwonowata nad płaszczyzną $OXY$ z maksimum w $(0, 0, 1)$.
> - **3e) $f(x, y) = -\sqrt{9 - y^2}$:**
>   - $y^2 = 9 - c^2$: dla $c \in (-3, 0]$ pary prostych równoległych do $OX$ ($y = \pm\sqrt{9 - c^2}$); dla $c = -3$ prosta $y = 0$; poza $[-3, 0]$ zbiór $\emptyset$.
>   - *Wykres 3D:* dolna połowa walca kołowego o promieniu $R = 3$ i osi $OX$ („rynna” pod $OXY$).
> - **3f) $f(x, y) = x^2 - y^2$:**
>   - $x^2 - y^2 = c$: dla $c = 0$ dwie proste $y = \pm x$; dla $c > 0$ hiperbole przecinające oś $OX$ w $(\pm\sqrt{c}, 0)$; dla $c < 0$ hiperbole przecinające oś $OY$ w $(0, \pm\sqrt{\lvert c \rvert})$.
>   - *Wykres 3D:* paraboloida hiperboliczna (siodło) o punkcie siodłowym $(0, 0, 0)$.
> - **3g) $z = -\sqrt{x^2 + y^2}$:**
>   - $x^2 + y^2 = c^2$: dla $c < 0$ okręgi o promieniu $\lvert c \rvert$; dla $c = 0$ punkt $(0,0)$; dla $c > 0$ zbiór $\emptyset$.
>   - *Wykres 3D:* dolna powłoka stożka kołowego skierowana w dół z ostrzem w $(0, 0, 0)$.

---

← [[Schemat - Wyznaczanie i rysowanie dziedziny funkcji w układzie współrzędnych|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Badanie istnienia granicy funkcji wielu zmiennych|Następna]] →
