---
typ: definicja
tags:
  - analiza3
  - definicja
  - przestrzen_Rn
  - norma
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Iloczyn skalarny]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
---
# Definicja - Norma wektora i jej własności

> [!abstract] Norma euklidesowa w $\mathbb{R}^N$ i jej aksjomaty
> Dla wektora $x = (x_1, x_2, \dots, x_N) \in \mathbb{R}^N$ **normą euklidesową** nazywamy liczbę:
> $$\Vert{}x\Vert{} = \sqrt{x_1^2 + x_2^2 + \dots + x_N^2} = \sqrt{\sum_{i=1}^{N} x_i^2}$$
>
> **Podstawowe własności (dla każdych $x, y \in \mathbb{R}^N$ oraz $a \in \mathbb{R}$):**
> 1. **Nieujemność:** $\Vert{}x\Vert{} \geqslant 0$.
> 2. **Warunek tożsamości:** $\Vert{}x\Vert{} = 0 \iff x = (0, \dots, 0)$.
> 3. **Jednorodność:** $\Vert{}ax\Vert{} = \vert{}a\vert{} \cdot \Vert{}x\Vert{}$.
> 4. **Nierówność trójkąta:** $\Vert{}x + y\Vert{} \leqslant \Vert{}x\Vert{} + \Vert{}y\Vert{}$.

> [!info] Własności użytkowe
> - **Związek z iloczynem skalarnym:** $\Vert{}x\Vert{} = \sqrt{\langle x, x \rangle}$, czyli $\Vert{}x\Vert{}^2 = \langle x, x \rangle$.
> - **Odległość euklidesowa (metryka):** $d(x, y) = \Vert{}x - y\Vert{} = \sqrt{\sum_{i=1}^N (x_i - y_i)^2}$.
> - **Unormowanie wektora ($x \neq 0$):** wektor jednostkowy (wersor) o tym samym zwrocie to $\hat{x} = \dfrac{x}{\Vert{}x\Vert{}}$ (wówczas $\Vert{}\hat{x}\Vert{} = 1$).

> [!warning] Pułapki kolokwialne
> - Przy wyciąganiu skalara $a$ sprzed normy zawsze zostawiaj **wartość bezwzględną**: $\sqrt{a^2} = \vert{}a\vert{}$, a nie $a$. Zapis $\Vert{}ax\Vert{} = a\Vert{}x\Vert{}$ jest błędny dla $a < 0$.

> [!tip]- Po ludzku (intuicja)
> Norma $\|x\|$ to nic innego jak zwykła geometryczna długość strzałki (wektora) z twierdzenia Pitagorasa. Trzy aksjomaty normy mówią zdroworozsądkowo: długość jest zawsze nieujemna i zeruje się tylko dla punktu, rozciągnięcie wektora $a$ razy wydłuża go $|a|$ razy, a droga na wprost jest zawsze nie dłuższa niż z przesiadką (nierówność trójkąta).

> [!tip]- Idea dowodu własności z Listy 1
> - W podpunkcie **a)** wykorzystaj fakt, że suma kwadratów liczb rzeczywistych jest równa $0$ wyłącznie wtedy, gdy każda współrzędna osobno wynosi $0$.
> - W podpunkcie **b)** wyłącz $a^2$ przed sumę pod pierwiastkiem i rozbij pierwiastek iloczynu dwóch liczb nieujemnych.

> [!example]- Lista 1, zad. 1 – Uzasadnienie własności normy (gotowe na kolokwium)
> Niech $x = (x_1, \dots, x_N) \in \mathbb{R}^N$ oraz $a \in \mathbb{R}$.
>
> **a) Nieujemność i warunek tożsamości:**
> - Ponieważ $x_i^2 \geqslant 0$ dla każdego $i = 1, \dots, N$, to $\sum_{i=1}^N x_i^2 \geqslant 0$, a pierwiastek arytmetyczny z liczby nieujemnej jest nieujemny: $\Vert{}x\Vert{} = \sqrt{\sum_{i=1}^N x_i^2} \geqslant 0$.
> - Równoważność:
>   $$\Vert{}x\Vert{} = 0 \iff \sum_{i=1}^N x_i^2 = 0 \iff \forall_{i \in \{1,\dots,N\}}\; x_i^2 = 0 \iff \forall_i\; x_i = 0 \iff x = (0, \dots, 0)$$
>
> **b) Jednorodność $\Vert{}ax\Vert{} = \vert{}a\vert{}\cdot\Vert{}x\Vert{}$:**
> Ponieważ $ax = (ax_1, \dots, ax_N)$ oraz $a^2 \geqslant 0$:
> $$\Vert{}ax\Vert{} = \sqrt{\sum_{i=1}^N (ax_i)^2} = \sqrt{a^2 \sum_{i=1}^N x_i^2} = \sqrt{a^2}\cdot\sqrt{\sum_{i=1}^N x_i^2} = \vert{}a\vert{}\cdot\Vert{}x\Vert{}$$

---

← [[Definicja - Przestrzeń euklidesowa RN|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Iloczyn skalarny|Następna]] →
