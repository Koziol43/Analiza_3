---
typ: schemat
tags:
  - analiza3
  - szablon
  - schemat
powiązane:
  - "[[Analiza Matematyczna 3 - Baza Wiedzy (MOC)]]"
---
# Algorytm: Nazwa schematu rozwiązywania

```mermaid
flowchart TD
    A["Krok 1: $$f(x) = 0$$"] --> B{"Warunek $$x \gt 0$$?"}
    B -->|"Tak"| C["Gałąź A"]
    B -->|"Nie"| D["Gałąź B"]
    classDef start fill:#1e3a5f,stroke:#60a5fa,stroke-width:2px,color:#f8fafc
    classDef dec fill:#5c3d0e,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef ok fill:#14452f,stroke:#34d399,stroke-width:2px,color:#ecfdf5
    classDef warn fill:#5c1a22,stroke:#f87171,stroke-width:2px,color:#fef2f2
    class A,D start
    class B dec
    class C ok
```

> [!abstract] Krok po kroku
> 1. **Krok 1:** ...
> 2. **Krok 2:** ...

> [!info] Zestawienie przypadków

| Przypadek | Kryterium | Działanie |
| :--- | :--- | :--- |
| Przypadek 1 | ... | ... |
| Przypadek 2 | ... | ... |

> [!warning] Najczęstsze błędy
> - **Błąd 1:** ...

> [!tip]- Wskazówki skracające rachunki
> - ...

> [!example]- Wzorcowe rozwiązanie krok po kroku
> ...
