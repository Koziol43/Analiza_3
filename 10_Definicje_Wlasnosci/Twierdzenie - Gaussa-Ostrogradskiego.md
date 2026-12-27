---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - gaussa_ostrogradskiego
  - dywergencja
  - strumien_pola
  - analiza_wektorowa
aliases:
  - "Twierdzenie o dywergencji"
  - "Gauss-Ostrogradski"
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pole wektorowe, dywergencja, rotacja i strumień]]"
  - "[[Definicja - Całka powierzchniowa zorientowana]]"
  - "[[Twierdzenie - Stokesa]]"
  - "[[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)]]"
---
# Twierdzenie - Gaussa-Ostrogradskiego

> [!abstract] Twierdzenie Gaussa-Ostrogradskiego (twierdzenie o dywergencji)
> Niech $V \subseteq \mathbb{R}^3$ będzie domkniętym, ograniczonym obszarem regularnym (bryłą), którego brzeg $\partial V$ jest powierzchnią zamkniętą kawałkami gładką, **zorientowaną na zewnątrz** (jednostkowy wektor normalny $\vec{n}$ skierowany na zewnątrz bryły $V$).
>
> Jeżeli pole wektorowe $F = (P, Q, R): U \to \mathbb{R}^3$ jest klasy $C^1(U)$ na pewnym otwartym otoczeniu $U \supseteq V$, to strumień pola $F$ przez brzeg $\partial V$ równa się całce potrójnej z dywergencji pola $F$ po bryle $V$:
> $$\iint_{\partial V} \langle F, \vec{n} \rangle \, dS = \iiint_{V} \operatorname{div} F \, dx \, dy \, dz$$
> W zapisie współrzędnym:
> $$\iint_{\partial V} P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy = \iiint_{V} \left( \frac{\partial P}{\partial x} + \frac{\partial Q}{\partial y} + \frac{\partial R}{\partial z} \right) dx \, dy \, dz$$

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-go-r" markerWidth="7" markerHeight="7" refX="6" refY="3.5" orient="auto">
      <path d="M0,0 L0,7 L7,3.5 z" fill="#ef4444"/>
    </marker>
    <marker id="arr-go-b" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="#4ea8de"/>
    </marker>
  </defs>
  <ellipse cx="180" cy="88" rx="82" ry="54" fill="#4ea8de" fill-opacity="0.18" stroke="#4ea8de" stroke-width="2.4"/>
  <ellipse cx="180" cy="88" rx="82" ry="18" fill="none" stroke="#4ea8de" stroke-width="1.2" stroke-dasharray="4,3"/>
  <line x1="180" y1="34" x2="180" y2="10" stroke="#ef4444" stroke-width="2.4" marker-end="url(#arr-go-r)"/>
  <line x1="262" y1="88" x2="296" y2="88" stroke="#ef4444" stroke-width="2.4" marker-end="url(#arr-go-r)"/>
  <line x1="98" y1="88" x2="64" y2="88" stroke="#ef4444" stroke-width="2.4" marker-end="url(#arr-go-r)"/>
  <line x1="180" y1="142" x2="180" y2="165" stroke="#ef4444" stroke-width="2.4" marker-end="url(#arr-go-r)"/>
  <line x1="180" y1="88" x2="210" y2="68" stroke="#4ea8de" stroke-width="1.8" marker-end="url(#arr-go-b)"/>
  <line x1="180" y1="88" x2="152" y2="68" stroke="#4ea8de" stroke-width="1.8" marker-end="url(#arr-go-b)"/>
  <line x1="180" y1="88" x2="210" y2="108" stroke="#4ea8de" stroke-width="1.8" marker-end="url(#arr-go-b)"/>
  <line x1="180" y1="88" x2="152" y2="108" stroke="#4ea8de" stroke-width="1.8" marker-end="url(#arr-go-b)"/>
  <circle cx="180" cy="88" r="3.5" fill="#4ea8de"/>
  <text x="190" y="24" fill="#ef4444" font-size="11" font-weight="bold">n (zewn.)</text>
  <text x="301" y="92" fill="#ef4444" font-size="11" font-weight="bold">n</text>
  <text x="122" y="54" fill="#4ea8de" font-size="13" font-weight="bold">V (div F)</text>
  <text x="234" y="45" fill="#4ea8de" font-size="12" font-weight="bold">∂V</text>
</svg>

> [!info] Najważniejsze wnioski i zastosowania
> - **Interpretacja fizyczna:** całkowity strumień płynu wypływający na zewnątrz przez zamkniętą powierzchnię $\partial V$ równa się sumie (całce) wydajności wszystkich źródeł i upustów ($\operatorname{div} F$) wewnątrz objętości $V$.
> - **Obliczanie objętości bryły $V$ za pomocą całki powierzchniowej:** dla pola promieniowego $F(x, y, z) = (x, y, z)$ mamy $\operatorname{div} F = 3$, stąd:
>   $$|V| = \frac{1}{3} \iint_{\partial V} x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$$
> - **Pole bezźródłowe ($\operatorname{div} F \equiv 0$ w $V$):** strumień takiego pola przez każdą zamkniętą powierzchnię $\partial V$ (w całości otaczającą punkty regularne) jest równy **$0$**.
> - **Technika „domykania wieczkiem”:** gdy w zadaniu dana jest **otwarta** powierzchnia $\Sigma$ (np. sama górna półsfera lub paraboloida bez dna), a pole $F$ ma bardzo prostą dywergencję, domknij $\Sigma$ płaskim dyskiem $\Sigma_0$ (zorientowanym na zewnątrz powstałej bryły $V$):
>   $$\iint_{\Sigma} \langle F, \vec{n} \rangle \, dS = \iiint_{V} \operatorname{div} F \, dx \, dy \, dz - \iint_{\Sigma_0} \langle F, \vec{n}_0 \rangle \, dS$$

> [!warning] Pułapki egzaminacyjne
> - **Orientacja do wnętrza bryły:** jeżeli treść zadania mówi o orientacji **do wnętrza** (wewnętrznej stronie powierzchni zamkniętej), przed całką potrójną MUSISZ postawić znak **minus**!
> - **Powierzchnia musi być ZAMKNIĘTA:** nie wolno stosować twierdzenia Gaussa-Ostrogradskiego bezpośrednio do otwartej czaszy bez odjęcia strumienia przez „wieczko” domykające.
> - **Osobliwości pola wewnątrz bryły $V$:** jeśli $F$ nie jest klasy $C^1$ w pewnym punkcie $p_0 \in \operatorname{int} V$ (np. pole Coulomba $F(x) = \frac{x}{\|x\|^3}$ w $(0, 0, 0)$), nie wolno stosować twierdzenia do całej bryły $V$ — trzeba wyciąć z $V$ małą kulę $B(p_0, \varepsilon)$ i zastosować twierdzenie do obszaru $V \setminus B(p_0, \varepsilon)$ (jego brzeg to $\partial V$ na zewnątrz i $\partial B(p_0, \varepsilon)$ do wnętrza kuli!).

> [!tip]- Po ludzku (intuicja)
> To matematyczne prawo zachowania przepływu w 3D: łączna ilość płynu wypływająca na zewnątrz przez szczelne ściany zbiornika $\partial V$ (strumień przez brzeg) musi być dokładnie równa sumie wydajności wszystkich kranów i odpływów ($\operatorname{div} F$) schowanych w jego wnętrzu $V$. Dzięki temu trudną całkę po zakrzywionych ścianach zamieniamy na zwykłą całkę potrójną po bryle.

> [!tip]- Szkic dowodu (dla bryły normalnej względem wszystkich trzech osi)
> Rozbijamy tezę na trzy niezależne składowe; dla trzeciej składowej $R$ i bryły normalnej względem $OXY$:
> $V = \{(x, y, z) : (x, y) \in D, \; g_1(x, y) \leqslant z \leqslant g_2(x, y)\}$:
> $$\iiint_V \frac{\partial R}{\partial z} \, dx \, dy \, dz = \iint_D \left( \int_{g_1(x, y)}^{g_2(x, y)} \frac{\partial R}{\partial z} \, dz \right) dx \, dy = \iint_D R(x, y, g_2(x, y)) \, dx \, dy - \iint_D R(x, y, g_1(x, y)) \, dx \, dy$$
> Górny płat $z = g_2$ ma zewnętrzną normalną skierowaną w górę ($+$), dolny płat $z = g_1$ w dół ($-$), a na ścianie bocznej (pionowej) $n_z = 0$ (więc $R \, dx \wedge dy = 0$). Suma daje dokładnie $\iint_{\partial V} R \, dx \wedge dy$. Analogicznie dla składowych $P$ i $Q$.

> [!example]- Strumień pola $F(x, y, z) = (x^3 + yz, \; y^3 - xz, \; z^3 + xy)$ przez zewnętrzną stronę sfery $x^2 + y^2 + z^2 = R^2$
> 1. Sfera jest powierzchnią zamkniętą, zorientowaną na zewnątrz, a $F \in C^\infty(\mathbb{R}^3)$ — spełnia założenia tw. Gaussa-Ostrogradskiego.
> 2. Dywergencja: $\operatorname{div} F = 3x^2 + 3y^2 + 3z^2 = 3(x^2 + y^2 + z^2)$.
> 3. Całka potrójna po kuli $V = \{x^2 + y^2 + z^2 \leqslant R^2\}$ we współrzędnych sferycznych (jakobian $r^2\sin\theta$):
>    $$\iiint_V 3(x^2 + y^2 + z^2) \, dV = \int_0^{2\pi} d\varphi \int_0^\pi \sin\theta \, d\theta \int_0^R 3r^2 \cdot r^2 \, dr = 2\pi \cdot 2 \cdot \frac{3}{5} R^5 = \mathbf{\frac{12\pi}{5} R^5}$$

---

← [[Definicja - Całka powierzchniowa zorientowana|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Twierdzenie - Stokesa|Następna]] →
