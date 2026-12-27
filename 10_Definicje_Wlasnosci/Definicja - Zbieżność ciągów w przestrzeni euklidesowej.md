---
typ: definicja
tags:
  - analiza3
  - definicja
  - ciagi
  - zbieznosc
  - przestrzen_Rn
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Przestrzeń euklidesowa RN]]"
  - "[[Definicja - Norma wektora i jej własności]]"
  - "[[Definicja - Zbiory otwarte, domknięte i zwarte]]"
  - "[[Schemat - Badanie zbieżności ciągów w przestrzeni euklidesowej]]"
---
# Definicja - Zbieżność ciągów w przestrzeni euklidesowej

> [!abstract] Zbieżność ciągu w $\mathbb{R}^N$ i charakteryzacja po współrzędnych
> Niech $(x^{(n)})_{n=1}^{\infty}$ będzie ciągiem punktów (wektorów) w $\mathbb{R}^N$, gdzie $x^{(n)} = (x_1^{(n)}, x_2^{(n)}, \dots, x_N^{(n)})$, oraz niech $g = (g_1, g_2, \dots, g_N) \in \mathbb{R}^N$.
>
> **Definicja zbieżności:** Ciąg $(x^{(n)})$ jest **zbieżny do granicy** $g \in \mathbb{R}^N$ (zapisujemy $\lim_{n \to \infty} x^{(n)} = g$ lub $x^{(n)} \to g$), jeżeli ciąg liczbowy odległości $\|x^{(n)} - g\|$ zbiega do zera:
> $$\lim_{n \to \infty} \|x^{(n)} - g\| = 0 \iff \forall \varepsilon > 0 \; \exists n_0 \in \mathbb{N} \; \forall n \geqslant n_0 : \|x^{(n)} - g\| < \varepsilon$$
> Równoważnie: w każdej kuli otwartej $B(g, \varepsilon)$ leżą niemal wszystkie wyrazy ciągu $(x^{(n)})$.
>
> **Twierdzenie (charakteryzacja przez zbieżność po współrzędnych):**
> Ciąg $x^{(n)} = (x_1^{(n)}, \dots, x_N^{(n)})$ w $\mathbb{R}^N$ jest zbieżny do $g = (g_1, \dots, g_N)$ **wtedy i tylko wtedy**, gdy każdy z $N$ ciągów liczbowych jego współrzędnych jest zbieżny do odpowiedniej współrzędnej granicy:
> $$\lim_{n \to \infty} x^{(n)} = g \iff \forall k \in \{1, \dots, N\} : \lim_{n \to \infty} x_k^{(n)} = g_k$$

> [!info] Podstawowe własności ciągów zbieżnych w $\mathbb{R}^N$
> - **Jednoznaczność granicy:** ciąg w $\mathbb{R}^N$ może mieć co najwyżej jedną granicę.
> - **Ograniczoność:** każdy ciąg zbieżny w $\mathbb{R}^N$ jest ograniczony ($\exists M > 0 \; \forall n : \|x^{(n)}\| \leqslant M$).
> - **Arytmetyka granic:** jeśli $x^{(n)} \to x$, $y^{(n)} \to y$ w $\mathbb{R}^N$ oraz $\alpha_n \to \alpha$ w $\mathbb{R}$, to:
>   - $x^{(n)} + y^{(n)} \to x + y$,
>   - $\alpha_n x^{(n)} \to \alpha x$,
>   - $\langle x^{(n)}, y^{(n)} \rangle \to \langle x, y \rangle$ oraz $\|x^{(n)}\| \to \|x\|$.
> - **Twierdzenie Bolzano-Weierstrassa w $\mathbb{R}^N$:** z każdego ciągu ograniczonego w $\mathbb{R}^N$ można wybrać podciąg zbieżny.
> - **Warunek Cauchy'ego:** ciąg w $\mathbb{R}^N$ jest zbieżny $\iff$ spełnia warunek Cauchy'ego ($\forall \varepsilon > 0 \; \exists n_0 \; \forall m, n \geqslant n_0 : \|x^{(n)} - x^{(m)}\| < \varepsilon$).

> [!warning] Pułapki egzaminacyjne
> - **Brak pojęcia „granicy równej $+\infty$” w $\mathbb{R}^N$:** jeżeli chociaż jedna współrzędna dąży do $\pm\infty$ lub nie ma granicy, cały ciąg w $\mathbb{R}^N$ jest po prostu **rozbieżny**.
> - **Zbieżność normy nie wystarcza:** z faktu $\|x^{(n)}\| \to \|g\|$ nie wynika $x^{(n)} \to g$ (np. $x^{(n)} = ((-1)^n, 0)$ ma stałą normę $1$, lecz jest rozbieżny). Warunek zbieżności dotyczy normy **różnicy** $\|x^{(n)} - g\| \to 0$.

> [!tip]- Po ludzku (intuicja)
> Ciąg punktów $P_n$ w przestrzeni zbiega do celu $g$ wtedy, gdy jego odległość od $g$ maleje do zera — czyli w każdej, nawet mikroskopijnej kulce wokół $g$ lądują w końcu wszystkie kolejne wyrazy. Charakteryzacja po współrzędnych mówi, że trafisz w cel $g$ wtedy i tylko wtedy, gdy osobno trafisz w jego szerokość, wysokość i głębokość (wszystkie współrzędne naraz).

> [!tip]- Dowód charakteryzacji zbieżności po współrzędnych (klasyk egzaminacyjny)
> **($\implies$)** Załóżmy, że $\|x^{(n)} - g\| \to 0$. Dla każdego ustalonego $k \in \{1, \dots, N\}$ zachodzi oszacowanie:
> $$0 \leqslant \lvert x_k^{(n)} - g_k \rvert \leqslant \sqrt{\sum_{i=1}^{N} (x_i^{(n)} - g_i)^2} = \|x^{(n)} - g\| \xrightarrow{n \to \infty} 0$$
> Z twierdzenia o trzech ciągach $\lim_{n \to \infty} \lvert x_k^{(n)} - g_k \rvert = 0$, więc $\lim_{n \to \infty} x_k^{(n)} = g_k$.
>
> **($\Longleftarrow$)** Załóżmy, że $\lim_{n \to \infty} x_i^{(n)} = g_i$ dla każdego $i \in \{1, \dots, N\}$. Ustalmy dowolne $\varepsilon > 0$. Dla każdego $i$ istnieje $n_i \in \mathbb{N}$ takie, że dla wszystkich $n \geqslant n_i$ zachodzi $\lvert x_i^{(n)} - g_i \rvert < \dfrac{\varepsilon}{\sqrt{N}}$.
> Biorąc $n_0 = \max(n_1, n_2, \dots, n_N)$, dla każdego $n \geqslant n_0$ otrzymujemy:
> $$\|x^{(n)} - g\| = \sqrt{\sum_{i=1}^{N} (x_i^{(n)} - g_i)^2} < \sqrt{\sum_{i=1}^{N} \frac{\varepsilon^2}{N}} = \sqrt{N \cdot \frac{\varepsilon^2}{N}} = \varepsilon$$
> Zatem $\lim_{n \to \infty} x^{(n)} = g$.

> [!example]- Przykłady zbieżności i rozbieżności
> - **Zbieżny:** $x^{(n)} = \left(\dfrac{2n + 1}{n}, \; \dfrac{\sin n}{n}, \; e^{-n}\right) \xrightarrow{n \to \infty} (2, 0, 0)$, ponieważ granice po współrzędnych wynoszą kolejno $2$, $0$ i $0$.
> - **Rozbieżny:** $y^{(n)} = \left(\dfrac{1}{n}, \; (-1)^n\right)$ jest rozbieżny, ponieważ druga współrzędna nie ma granicy.

---

← [[Definicja - Iloczyn skalarny|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Zbiory otwarte, domknięte i zwarte|Następna]] →
