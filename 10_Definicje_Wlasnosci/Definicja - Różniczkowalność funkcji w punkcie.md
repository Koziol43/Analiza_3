---
typ: definicja
tags:
  - analiza3
  - definicja
  - rozniczkowalnosc
  - rachunek_rozniczkowy
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
  - "[[Definicja - Pochodna cząstkowa]]"
  - "[[Definicja - Pochodna kierunkowa]]"
  - "[[Definicja - Gradient funkcji]]"
  - "[[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1]]"
  - "[[Schemat - Badanie różniczkowalności funkcji w punkcie]]"
---
# Definicja - Różniczkowalność funkcji w punkcie

> [!abstract] Różniczkowalność funkcji skalarnej $f: U \to \mathbb{R}$
> Niech $U \subseteq \mathbb{R}^N$ będzie zbiorem otwartym oraz $x_0 \in U$. Funkcja $f: U \to \mathbb{R}$ jest **różniczkowalna w punkcie $x_0$**, jeżeli istnieje przekształcenie liniowe $L \in (\mathbb{R}^N)^*$ takie, że:
> $$\lim_{h \to 0} \frac{f(x_0 + h) - f(x_0) - L(h)}{\|h\|} = 0$$
> *(Zapis równoważny: $f(x_0 + h) = f(x_0) + L(h) + r(h)$, gdzie $\lim_{h \to 0} \dfrac{r(h)}{\|h\|} = 0$).*
>
> Przekształcenie $L$ nazywamy **pochodną (różniczką)** funkcji $f$ w punkcie $x_0$ i oznaczamy $f'(x_0)$ lub $df(x_0)$.

```mermaid
flowchart TD
    A["Klasa $$C^1$$ w otoczeniu $$x_0$$<br/>(istnieją ciągłe pochodne cząstkowe)"] -->|"Warunek wystarczający"| B["Różniczkowalność w $$x_0$$<br/>(istnieje $$L(h) = \langle \nabla f(x_0), h \rangle$$)"]
    B --> C["Ciągłość funkcji w $$x_0$$"]
    B --> D["Istnieją wszystkie pochodne<br/>kierunkowe $$\frac{\partial f}{\partial h}(x_0)$$"]
    D --> E["Istnieją wszystkie pochodne<br/>cząstkowe $$\frac{\partial f}{\partial x_i}(x_0)$$"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,C,D,E start
    class B ok
```

> [!info] Warunki i zależności na egzamin

| Rodzaj warunku | Treść warunku | Zastosowanie w zadaniach |
| :--- | :--- | :--- |
| **Warunek wystarczający** | Wszystkie pochodne cząstkowe istnieją<br/>i są **ciągłe** w otoczeniu $x_0$ ($f \in C^1$) | Natychmiastowy dowód różniczkowalności<br/>poza punktami „podejrzanymi” |
| **Postać kandydata $L(h)$** | Jeśli $f$ jest różniczkowalna w $x_0$, to<br/>$L(h) = \sum_{i=1}^N \dfrac{\partial f}{\partial x_i}(x_0) h_i = \langle \nabla f(x_0), h \rangle$ | Jedyny możliwy wzór do wstawienia<br/>do granicy z definicji |
| **Warunek konieczny** | Różniczkowalność $\implies$ ciągłość<br/>oraz istnienie wszystkich pochodnych<br/>kierunkowych i cząstkowych | Szybkie obalenie różniczkowalności<br/>(wystarczy brak 1 pochodnej cząstkowej) |

> [!warning] Pułapki kolokwialne
> - **Żadna ze strzałek na diagramie powyżej nie odwraca się:** funkcja może być ciągła i mieć wszystkie pochodne kierunkowe w $(0, 0)$, a mimo to **nie być** różniczkowalna (klasyk: zad. 5d z Listy 2).
> - **Granica musi wynosić dokładnie $0$:** w odpowiedzi nie pisz *„granica istnieje, więc funkcja jest różniczkowalna”* — napisz wyraźnie *„granica jest równa **$0$**, więc funkcja jest różniczkowalna w punkcie $x_0$”*.
> - **Pisz o funkcjach, nie o ciągach:** przy uzasadnianiu granicy dla $h \to 0$ używaj sformułowania *„iloczyn funkcji dążącej do $0$ i funkcji ograniczonej”*.

> [!tip]- Intuicja geometryczna (płaszczyzna styczna)
> Dla $f: \mathbb{R}^2 \to \mathbb{R}$ różniczkowalność w $(x_0, y_0)$ oznacza, że wykres ma w tym punkcie dobrze określoną, „gładką” **płaszczyznę styczną**:
> $$z = f(x_0, y_0) + \frac{\partial f}{\partial x}(x_0, y_0)(x - x_0) + \frac{\partial f}{\partial y}(x_0, y_0)(y - y_0)$$
> która przybliża powierzchnię tak dokładnie, że błąd przybliżenia maleje szybciej niż odległość $\|h\|$ od punktu styczności.

> [!example]- Lista 2, zad. 5b i 5c – Badanie różniczkowalności w punkcie $(0, 0)$
> - **5b) $f(x, y) = \sqrt{x^2 + y^2}$ w punkcie $(0, 0)$:**
>   - Badamy pochodną cząstkową po $x$: $\dfrac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \dfrac{\lvert x \rvert}{x}$ nie istnieje ($1 \neq -1$).
>   - Z warunku koniecznego funkcja **nie jest różniczkowalna w punkcie $(0, 0)$** (nie trzeba już liczyć $\frac{\partial f}{\partial y}$).
> - **5c) $f(x, y) = \dfrac{x^4 + y^4}{x^2 + y^2}$ dla $(x, y) \neq (0, 0)$ oraz $f(0, 0) = 0$ w punkcie $(0, 0)$:**
>   1. Pochodne cząstkowe z definicji: $\dfrac{\partial f}{\partial x}(0, 0) = \lim_{x \to 0} \dfrac{x^4 / x^2}{x} = \lim_{x \to 0} x = 0$, analogicznie $\dfrac{\partial f}{\partial y}(0, 0) = 0$.
>   2. Jedyny kandydat na różniczkę: $L(h_1, h_2) = 0 \cdot h_1 + 0 \cdot h_2 = 0$.
>   3. Granica z definicji (korzystamy z $h_1^4 + h_2^4 \leqslant (h_1^2 + h_2^2)^2$):
>      $$0 \leqslant \frac{f(h_1, h_2) - 0 - 0}{\sqrt{h_1^2 + h_2^2}} = \frac{h_1^4 + h_2^4}{(h_1^2 + h_2^2)^{3/2}} \leqslant \frac{(h_1^2 + h_2^2)^2}{(h_1^2 + h_2^2)^{3/2}} = \sqrt{h_1^2 + h_2^2} \xrightarrow{h \to 0} 0$$
>   4. Granica z tw. o 3 funkcjach wynosi **$0$** $\implies$ funkcja **jest różniczkowalna w punkcie $(0, 0)$** oraz $f'(0, 0) \equiv 0$.

---

← [[Definicja - Gradient funkcji|Poprzednia]] · [[Analiza Matematyczna 3 - Baza Wiedzy (MOC)|Spis treści (MOC)]] · [[Definicja - Odwzorowanie wektorowe, macierz Jacobiego i klasa C1|Następna]] →
