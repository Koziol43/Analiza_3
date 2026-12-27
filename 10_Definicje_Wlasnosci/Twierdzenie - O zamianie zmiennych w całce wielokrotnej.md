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

> [!info] Układy współrzędnych z wykładu (jakobiany)

| Układ współrzędnych | Wzory zamiany na $U$ | Jakobian $\lvert \det J_g \rvert$ |
| :--- | :--- | :--- |
| **Biegunowe (2D)**<br/>$r > 0, \; \alpha \in (0, 2\pi)$<br/>*(lub $\alpha \in (-\pi, \pi)$)* | $x = r\cos\alpha$<br/>$y = r\sin\alpha$ | $\lvert \det J_g(r, \alpha) \rvert = \mathbf{r}$<br/>($dx\,dy = r\,dr\,d\alpha$) |
| **Walcowe (3D)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; z \in \mathbb{R}$ | $x = r\cos\alpha, \;\; y = r\sin\alpha$<br/>$z = z$ | $\lvert \det J_g(r, \alpha, z) \rvert = \mathbf{r}$<br/>($dx\,dy\,dz = r\,dr\,d\alpha\,dz$) |
| **Sferyczne (3D – wykład 3)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; \theta \in \left(-\frac{\pi}{2}, \frac{\pi}{2}\right)$ | $x = r\cos\alpha\cos\theta$<br/>$y = r\sin\alpha\cos\theta, \;\; z = r\sin\theta$ | $\lvert \det J_g(r, \alpha, \theta) \rvert = \mathbf{r^2\cos\theta}$<br/>*(dla $\theta \in (-\frac{\pi}{2}, \frac{\pi}{2})$ jest $> 0$)* |
| **Sferyczne (uwaga z wykładu)**<br/>$r > 0, \; \alpha \in (0, 2\pi), \; \theta \in (0, \pi)$ | $x = r\sin\theta\cos\alpha, \;\; y = r\sin\theta\sin\alpha$<br/>$z = r\cos\theta$ | $\lvert \det J_g(r, \alpha, \theta) \rvert = \mathbf{r^2\sin\theta}$<br/>*(dla $\theta \in (0, \pi)$ jest $> 0$)* |

> [!warning] Pułapki kolokwialne
> - **Spójność z wybraną konwencją sferyczną:** nie mieszaj wzorów z obu wariantów współrzędnych sferycznych (w wariancie z $\theta \in (-\frac{\pi}{2}, \frac{\pi}{2})$ mamy $z = r\sin\theta$ i jakobian $r^2\cos\theta$; w wariancie z $\theta \in (0, \pi)$ mamy $z = r\cos\theta$ i jakobian $r^2\sin\theta$).
> - **Brzegi zbioru $U$:** na brzegach prostokąta/prostopadłościanu parametryzacji (np. $r = 0$, $\alpha = 0$ lub $\theta = \pm\frac{\pi}{2}$) odwzorowanie nie jest różnowartościowe lub jakobian się zeruje — dlatego twierdzenie stosujemy na **otwartym** zbiorze $U$, a zbiory brzegowe miary zero pomijamy w całce.

> [!tip]- Wyznacznik dla podstawowej konwencji sferycznej (Wykład 3)
> Dla $G(r, \alpha, \theta) = (r\cos\alpha\cos\theta, \; r\sin\alpha\cos\theta, \; r\sin\theta)$ rozwinięcie względem trzeciego wiersza daje:
> $$\det J_G(r, \alpha, \theta) = \sin\theta\big(r^2\sin^2\alpha\cos\theta\sin\theta + r^2\cos^2\alpha\cos\theta\sin\theta\big) + r\cos\theta\big(r\cos^2\alpha\cos^2\theta + r\sin^2\alpha\cos^2\theta\big) = r^2\cos\theta$$
