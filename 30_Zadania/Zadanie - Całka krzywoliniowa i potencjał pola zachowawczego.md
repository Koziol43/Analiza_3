---
typ: zadanie
tags:
  - analiza3
  - zadanie
  - pole_zachowawcze
  - potencjal
  - calka_krzywoliniowa
  - analiza_wektorowa
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pole wektorowe zachowawcze i potencjał]]"
  - "[[Definicja - Całka krzywoliniowa drugiego rodzaju]]"
  - "[[Schemat - Badanie zachowawczości pola i wyznaczanie potencjału]]"
  - "[[Zadania - Analiza wektorowa (całki krzywoliniowe i powierzchniowe)]]"
---
# Zadanie - Całka krzywoliniowa i potencjał pola zachowawczego

> [!abstract] Treść zadania (egzaminacyjne — zagadnienia 24 i 25)
> Dane jest pole wektorowe w $\mathbb{R}^3$:
> $$F(x, y, z) = \big(2xy + z^2\cos x, \;\; x^2 + 3y^2 z, \;\; 2z\sin x + y^3\big)$$
> 1. Wykazać, że pole $F$ jest zachowawcze na $\mathbb{R}^3$ i wyznaczyć jego potencjał $\varphi(x, y, z)$.
> 2. Obliczyć całkę krzywoliniową $\displaystyle\int_L \langle F, d\gamma \rangle$ wzdłuż dowolnej krzywej gładkiej $L$ o początku $A(0, 1, 2)$ i końcu $B\left(\frac{\pi}{2}, -1, 3\right)$.

> [!info] Strategia i wymagane założenia
> Aby skorzystać z niezależności od drogi ($\int_L \langle F, d\gamma \rangle = \varphi(B) - \varphi(A)$), należy wykazać dwa fakty:
> 1. $F \in C^1(\mathbb{R}^3)$ i dziedzina $U = \mathbb{R}^3$ jest **obszarem jednospójnym**,
> 2. $\operatorname{rot} F \equiv \vec{0}$ na całym $\mathbb{R}^3$.

> [!warning] Pułapki w wyznaczaniu potencjału 3D
> - Po scałkowaniu $\varphi_x = P$ po $x$ dopisz funkcję **dwóch zmiennych** $C_1(y, z)$, a dopiero po kroku z $y$ funkcję jednej zmiennej $C_2(z)$ — nigdy nie traktuj ich od razu jak stałej liczbowej!
> - Zawsze na końcu zróżniczkuj wyznaczone $\varphi$ po $x, y, z$ i sprawdź, czy $\nabla \varphi = F$.

> [!tip]- Wskazówka
> Zwróć uwagę na symetrię par wyrazów: $2xy$ z $x^2$ pochodzi z $x^2 y$; $z^2\cos x$ z $2z\sin x$ pochodzi z $z^2\sin x$; $3y^2 z$ z $y^3$ pochodzi z $y^3 z$.

> [!example]- Pełne rozwiązanie krok po kroku
> **1. Sprawdzenie zachowawczości pola $F = (P, Q, R)$:**
> Dziedzina $U = \mathbb{R}^3$ jest obszarem jednospójnym, a składowe $P, Q, R$ są klasy $C^\infty(\mathbb{R}^3)$. Liczymy $\operatorname{rot} F$:
> - $R_y - Q_z = 3y^2 - 3y^2 = 0$,
> - $P_z - R_x = 2z\cos x - 2z\cos x = 0$,
> - $Q_x - P_y = 2x - 2x = 0$.
> Ponieważ $\operatorname{rot} F = (0, 0, 0)$ na jednospójnym obszarze $\mathbb{R}^3$, pole $F$ **jest zachowawcze**.
>
> **2. Wyznaczenie potencjału $\varphi$ ($\nabla \varphi = F$):**
> - **Krok 1 (całkowanie po $x$):**
>   $$\varphi(x, y, z) = \int (2xy + z^2\cos x)\,dx = x^2 y + z^2\sin x + C_1(y, z)$$
> - **Krok 2 (różniczkowanie po $y$ i porównanie z $Q$):**
>   $$\frac{\partial \varphi}{\partial y} = x^2 + \frac{\partial C_1}{\partial y}(y, z) = x^2 + 3y^2 z \implies \frac{\partial C_1}{\partial y} = 3y^2 z \implies C_1(y, z) = y^3 z + C_2(z)$$
>   Stąd $\varphi(x, y, z) = x^2 y + z^2\sin x + y^3 z + C_2(z)$.
> - **Krok 3 (różniczkowanie po $z$ i porównanie z $R$):**
>   $$\frac{\partial \varphi}{\partial z} = 2z\sin x + y^3 + C_2'(z) = 2z\sin x + y^3 \implies C_2'(z) = 0 \implies C_2(z) = C \in \mathbb{R}$$
> - **Kontrola:** $\nabla(x^2 y + z^2\sin x + y^3 z + C) = (2xy + z^2\cos x, \; x^2 + 3y^2 z, \; 2z\sin x + y^3) = F$.
>
> **3. Obliczenie całki z punktu $A(0, 1, 2)$ do $B\left(\frac{\pi}{2}, -1, 3\right)$** (przyjmujemy $C = 0$):
> - $\varphi(A) = 0^2\cdot 1 + 2^2\sin 0 + 1^3\cdot 2 = 2$,
> - $\varphi(B) = \left(\dfrac{\pi}{2}\right)^2(-1) + 3^2\sin\dfrac{\pi}{2} + (-1)^3\cdot 3 = -\dfrac{\pi^2}{4} + 9 - 3 = 6 - \dfrac{\pi^2}{4}$.
> $$\int_L \langle F, d\gamma \rangle = \varphi(B) - \varphi(A) = \left(6 - \frac{\pi^2}{4}\right) - 2 = \mathbf{4 - \frac{\pi^2}{4}}$$

> [!success]- Odpowiedź końcowa
> Potencjał: $\varphi(x, y, z) = x^2 y + z^2\sin x + y^3 z + C$ ($C \in \mathbb{R}$). Wartość całki: $4 - \dfrac{\pi^2}{4}$.

---

← [[Schemat - Wybór twierdzenia w analizie wektorowej (Green, Stokes, Gauss-Ostrogradski)|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Zadanie - Twierdzenie Greena z osobliwością (obszar z dziurą)|Następna]] →
