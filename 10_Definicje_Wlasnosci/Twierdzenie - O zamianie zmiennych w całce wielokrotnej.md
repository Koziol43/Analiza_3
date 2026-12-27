---
typ: twierdzenie
tags:
  - analiza3
  - twierdzenie
  - zamiana_zmiennych
  - jakobian
  - wspolrzedne_biegunowe
  - wspolrzedne_walcowe
  - wspolrzedne_sferyczne
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Twierdzenie - O lokalnym odwracaniu odwzorowań]]"
  - "[[Schemat - Zamiana zmiennych na współrzędne biegunowe, walcowe i sferyczne]]"
---
# Twierdzenie - O zamianie zmiennych w całce wielokrotnej

> [!abstract] Twierdzenie o zamianie zmiennych w całce Jordana
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym, a $g: U \to \mathbb{R}^N$ odwzorowaniem:
> 1. **różnowartościowym** na $U$,
> 2. **klasy $C^1(U)$**,
> 3. o niezerującym się jakobianie: **$\det J_g(x) \neq 0$** dla każdego $x \in U$.
>
> Wówczas:
> - Dla każdego zbioru mierzalnego $A \subset U$ (o domknięciu $\overline{A} \subset U$) obraz $g(A)$ jest mierzalny oraz dla każdej funkcji całkowalnej $f: g(A) \to \mathbb{R}$ zachodzi:
>   $$\int_{g(A)} f(y)\,dy = \int_A (f \circ g)(x) \cdot \lvert \det J_g(x) \rvert \, dx$$
> - **Wersja odwrotna (praktyczna w zadaniach):** dla każdego zbioru mierzalnego $B \subset g(U)$ (o domknięciu $\overline{B} \subset g(U)$) przeciwobraz $g^{-1}(B)$ jest mierzalny oraz:
>   $$\int_B f(y)\,dy = \int_{g^{-1}(B)} (f \circ g)(x) \cdot \lvert \det J_g(x) \rvert \, dx$$

<svg viewBox="0 0 360 175" style="max-width: 100%; height: auto; display: block; margin: 0.5rem auto;">
  <defs>
    <marker id="arr-crd" markerWidth="6" markerHeight="6" refX="5" refY="3" orient="auto">
      <path d="M0,0 L0,6 L6,3 z" fill="currentColor"/>
    </marker>
  </defs>
  <line x1="78" y1="125" x2="78" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="78" y1="125" x2="160" y2="125" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="78" y1="125" x2="32" y2="156" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="78" y1="125" x2="124" y2="146" stroke="#4ea8de" stroke-width="2"/>
  <line x1="124" y1="146" x2="124" y2="54" stroke="#22c55e" stroke-width="2" stroke-dasharray="4,2"/>
  <circle cx="124" cy="54" r="4" fill="#ef4444"/>
  <path d="M 65 134 A 22 14 0 0 0 98 134" fill="none" stroke="#f97316" stroke-width="1.6"/>
  <text x="83" y="23" fill="currentColor" font-size="11">z</text>
  <text x="155" y="119" fill="currentColor" font-size="11">y</text>
  <text x="22" y="158" fill="currentColor" font-size="11">x</text>
  <text x="95" y="148" fill="#4ea8de" font-size="11" font-weight="bold">r</text>
  <text x="129" y="102" fill="#22c55e" font-size="11" font-weight="bold">z</text>
  <text x="74" y="148" fill="#f97316" font-size="11">α</text>
  <text x="130" y="54" fill="#ef4444" font-size="11" font-weight="bold">P</text>
  <text x="36" y="172" fill="currentColor" font-size="10" font-weight="bold">Walcowe (r, α, z)</text>
  <line x1="252" y1="125" x2="252" y2="18" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="252" y1="125" x2="338" y2="125" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="252" y1="125" x2="206" y2="156" stroke="currentColor" stroke-width="1.3" marker-end="url(#arr-crd)"/>
  <line x1="252" y1="125" x2="306" y2="48" stroke="#ef4444" stroke-width="2.2"/>
  <line x1="252" y1="125" x2="306" y2="144" stroke="#4ea8de" stroke-width="1.5" stroke-dasharray="3,2"/>
  <line x1="306" y1="144" x2="306" y2="48" stroke="currentColor" stroke-width="1.1" stroke-dasharray="3,3"/>
  <circle cx="306" cy="48" r="4" fill="#ef4444"/>
  <path d="M 278 134 A 34 34 0 0 0 274 94" fill="none" stroke="#22c55e" stroke-width="1.8"/>
  <path d="M 239 134 A 22 14 0 0 0 272 134" fill="none" stroke="#f97316" stroke-width="1.6"/>
  <text x="257" y="23" fill="currentColor" font-size="11">z</text>
  <text x="333" y="119" fill="currentColor" font-size="11">y</text>
  <text x="196" y="158" fill="currentColor" font-size="11">x</text>
  <text x="271" y="80" fill="#ef4444" font-size="11" font-weight="bold">r</text>
  <text x="284" y="116" fill="#22c55e" font-size="11" font-weight="bold">θ</text>
  <text x="249" y="148" fill="#f97316" font-size="11">α</text>
  <text x="312" y="48" fill="#ef4444" font-size="11" font-weight="bold">P</text>
  <text x="210" y="172" fill="currentColor" font-size="10" font-weight="bold">Sferyczne (r, α, θ)</text>
</svg>

> [!info]- Układy współrzędnych z wykładu i jakobiany (biegunowe, walcowe, sferyczne)
>
> | Układ współrzędnych | Wzory zamiany na $U$ | Jakobian $\lvert \det J_g \rvert$ |
> | :--- | :--- | :--- |
> | **Biegunowe (2D)**<br/>$r > 0, \; \alpha \in (0, 2\pi)$<br/>*(lub $\alpha \in (-\pi, \pi)$)* | $x = r\cos\alpha$<br/>$y = r\sin\alpha$ | $\lvert \det J_g(r, \alpha) \rvert = \mathbf{r}$<br/>($dx\,dy = r\,dr\,d\alpha$) |
> | **Walcowe (3D)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; z \in \mathbb{R}$ | $x = r\cos\alpha, \;\; y = r\sin\alpha$<br/>$z = z$ | $\lvert \det J_g(r, \alpha, z) \rvert = \mathbf{r}$<br/>($dx\,dy\,dz = r\,dr\,d\alpha\,dz$) |
> | **Sferyczne (3D – wykład 3)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; \theta \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ | $x = r\cos\alpha\cos\theta$<br/>$y = r\sin\alpha\cos\theta, \;\; z = r\sin\theta$ | $\lvert \det J_g(r, \alpha, \theta) \rvert = \mathbf{r^2\cos\theta}$<br/>*(dla $\theta \in (-\frac{\pi}{2}, \frac{\pi}{2})$ jest $> 0$)* |
> | **Sferyczne (uwaga z wykładu)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; \theta \in (0, \pi)$ | $x = r\sin\theta\cos\alpha, \;\; y = r\sin\theta\sin\alpha$<br/>$z = r\cos\theta$ | $\lvert \det J_g(r, \alpha, \theta) \rvert = \mathbf{r^2\sin\theta}$<br/>*(dla $\theta \in (0, \pi)$ jest $> 0$)* |

> [!warning]- Pułapki kolokwialne
> - **Spójność z wybraną konwencją sferyczną:** nie mieszaj wzorów z obu wariantów współrzędnych sferycznych (w wariancie z $\theta \in (-\frac{\pi}{2}, \frac{\pi}{2})$ mamy $z = r\sin\theta$ i jakobian $r^2\cos\theta$; w wariancie z $\theta \in (0, \pi)$ mamy $z = r\cos\theta$ i jakobian $r^2\sin\theta$).
> - **Brzegi zbioru $U$:** na brzegach prostokąta/prostopadłościanu parametryzacji (np. $r = 0$, $\alpha = 0$ lub $\theta = \pm\frac{\pi}{2}$) odwzorowanie nie jest różnowartościowe lub jakobian się zeruje — dlatego twierdzenie stosujemy na **otwartym** zbiorze $U$, a zbiory brzegowe miary zero pomijamy w całce.

> [!tip]- Po ludzku (intuicja)
> Gdy przechodzisz z prostokątnej siatki $(x, y)$ na krzywoliniową (np. biegunową $(r, \alpha)$ albo sferyczną), małe kwadraciki siatki rozciągają się lub kurczą w zależności od miejsca (np. na biegunowych im dalej od środka, tym szerszy łuk $r\,d\alpha$). Czynnik $\lvert \det J_g \rvert$ (jakobian: $r$, $r^2\cos\theta$) dokładnie koryguje tę zmianę skali pola lub objętości, żeby wartość całki się nie zmieniła.

> [!tip]- Wyznacznik dla podstawowej konwencji sferycznej (Wykład 3)
> Dla $G(r, \alpha, \theta) = (r\cos\alpha\cos\theta, \; r\sin\alpha\cos\theta, \; r\sin\theta)$ rozwinięcie względem trzeciego wiersza daje:
> $$\det J_G(r, \alpha, \theta) = \sin\theta\big(r^2\sin^2\alpha\cos\theta\sin\theta + r^2\cos^2\alpha\cos\theta\sin\theta\big) + r\cos\theta\big(r\cos^2\alpha\cos^2\theta + r\sin^2\alpha\cos^2\theta\big) = r^2\cos\theta$$

> [!example]- Lista 3, zad. 5.1 – Zamiana na współrzędne sferyczne w kuli $x^2 + y^2 + z^2 \leqslant 1$
> Obliczyć $\iiint_V \dfrac{1}{x^2 + y^2 + z^2 + 1}\,dx\,dy\,dz$ po kuli jednostkowej $V$:
> - W konwencji wykładowej: $r \in [0, 1]$, $\alpha \in [0, 2\pi]$, $\theta \in \left[-\frac{\pi}{2}, \frac{\pi}{2}\right]$, jakobian $r^2\cos\theta$, oraz $x^2 + y^2 + z^2 = r^2$.
> - Całka iterowana:
>   $$\iiint_V \frac{1}{r^2 + 1}\cdot r^2\cos\theta\,dr\,d\theta\,d\alpha = \left(\int_0^{2\pi} d\alpha\right)\left(\int_{-\pi/2}^{\pi/2} \cos\theta\,d\theta\right)\left(\int_0^1 \frac{r^2}{r^2 + 1}\,dr\right) = 2\pi \cdot 2 \cdot \left[r - \operatorname{arctg} r\right]_0^1 = \mathbf{4\pi - \pi^2}$$

---

← [[Twierdzenie - Fubiniego i Lebesgue'a o całkowalności|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Schemat - Obliczanie całek podwójnych po obszarach normalnych|Następna]] →
