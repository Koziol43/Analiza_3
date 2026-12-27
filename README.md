# Analiza Matematyczna 3 — Baza Wiedzy (Obsidian + PDF)

Kompletny skarbiec notatek do programu **Obsidian** (oraz gotowe wersje **PDF** do czytania i druku) dla przedmiotu **Analiza Matematyczna 3**, pokrywający wszystkie **30 zagadnień egzaminacyjnych (2027)**, algorytmy rozwiązywania zadań, przykłady krok po kroku oraz listy zadań z kluczem odpowiedzi.

---

## 0. Wersja PDF (bez instalowania Obsidiana)

Jeśli chcesz po prostu czytać notatki na komputerze, tablecie, telefonie albo je wydrukować — przygotowano dwa pliki PDF w **jasnym stylu podręcznikowym** (z klikalnym spisem treści, wyrenderowanymi wzorami LaTeX, ilustracjami i diagramami):

| Plik PDF | Zakres | Dla kogo |
| :--- | :--- | :--- |
| **[`Analiza_3.pdf`](https://github.com/Koziol43/Analiza_3/raw/main/Analiza_3.pdf)** *(144 strony)* | **Wszystko** — spis treści (1–77), checklista 30 zagadnień, cała teoria, 21 diagramów algorytmicznych, zadania wzorcowe, listy zadań z kluczem oraz ściągawka | Do pełnej nauki przez cały semestr i rozwiązywania zadań |
| **[`Analiza_3_Zagadnienia_Egzaminacyjne.pdf`](https://github.com/Koziol43/Analiza_3/raw/main/Analiza_3_Zagadnienia_Egzaminacyjne.pdf)** *(67 stron)* | **Tylko zagadnienia egzaminacyjne (2027)** — 1-stronicowa checklista do druku, wszystkie 30 oficjalnych zagadnień z pełną teorią (definicje, twierdzenia, intuicja, przykłady) oraz ściągawka i kontrprzykłady | Do szybkiej powtórki teorii bezpośrednio przed egzaminem |

---

## 1. Jak zainstalować Obsidiana

1. Wejdź na oficjalną stronę: https://obsidian.md/download
2. Pobierz darmowy instalator dla swojego systemu (**Windows**, **macOS** lub **Linux**) i uruchom go — instalacja jest w pełni automatyczna.
3. Na telefonie lub tablecie (**Android / iOS**) pobierz aplikację **Obsidian** ze sklepu Google Play lub App Store.
4. Obsidian działa lokalnie na zwykłych plikach Markdown (`.md`) i **nie wymaga zakładania konta** do korzystania z tej bazy.

---

## 2. Jak pobrać i otworzyć tę bazę wiedzy w Obsidianie

### Sposób A — cały gotowy skarbiec (najprostszy, zalecany)

1. Na stronie głównej repozytorium kliknij plik **`Analiza_3.zip`** i wybierz przycisk **Download raw file** (ikona strzałki w dół w prawym górnym rogu podglądu pliku).
2. Rozpakuj pobrane archiwum `Analiza_3.zip` w wybranym folderze na komputerze (np. `Dokumenty\Obsidian\Analiza_3`).
   - *Ważne:* rozpakuj cały folder `Analiza_3`, nie otwieraj plików bezpośrednio ze środka nieodpakowanego pliku `.zip`.
3. Uruchom **Obsidian**.
4. W oknie powitalnym kliknij **Otwórz folder jako skarbiec** (*Open folder as vault*) -> **Otwórz** (*Open*).
5. Wskaż rozpakowany folder główny **`Analiza_3`** (ten, w którym znajdują się podfoldery `00_MOC`, `10_Definicje_Wlasnosci`, `20_Schematy_Rozwiazywania`, `30_Zadania`, `99_Szablony`).

> **Uwaga:** Zawsze otwieraj jako skarbiec główny folder `Analiza_3`, a nie pojedynczy podfolder (np. `00_MOC`) — tylko wtedy wszystkie połączenia między notatkami działają poprawnie.

### Sposób B — jak wkleić notatki do już istniejącego skarbca Obsidiana

- **Wklejenie całej bazy do istniejącego skarbca:**
  1. Pobierz i rozpakuj `Analiza_3.zip`.
  2. Skopiuj cały rozpakowany folder `Analiza_3` (albo same podfoldery `00_MOC`, `10_Definicje_Wlasnosci`, `20_Schematy_Rozwiazywania`, `30_Zadania`, `99_Szablony`) do katalogu swojego obecnego skarbca Obsidiana.
  3. Obsidian automatycznie wykryje nowe pliki i odświeży linki.
- **Wklejenie pojedynczej notatki (bez pobierania ZIP-a):**
  1. Otwórz wybraną notatkę `.md` na GitHubie i kliknij przycisk **Copy raw file** (prawy górny róg pliku — ikona dwóch kartek).
  2. W Obsidianie utwórz nową notatkę (`Ctrl + N`) i nadaj jej **dokładnie taką samą nazwę** jak plik na GitHubie (bez rozszerzenia `.md`).
  3. Kliknij wewnątrz notatki i wklej skopiowaną treść (`Ctrl + V`).
  4. Jeśli na samej górze wklejonego tekstu pojawi się blok między liniami `--- ... ---`, to są to właściwości notatki (YAML frontmatter) — Obsidian automatycznie zamieni je na czytelny panel *Properties*.

### Sposób C — dla osób korzystających z Git (automatyczne aktualizacje)

```bash
git clone https://github.com/Koziol43/Analiza_3.git
```

Następnie otwórz sklonowany folder `Analiza_3` w Obsidianie. Aby pobrać nowsze poprawki w przyszłości, wpisz w folderze `git pull`.

---

## 3. Struktura bazy wiedzy

| Folder | Zawartość | Do czego służy |
| :--- | :--- | :--- |
| **`00_MOC`** | Dashboard MOC (1–77), checklista 30 zagadnień i mapa kursu `.canvas` | Punkt startowy nawigacji, wizualna mapa kursu i checklista nauki |
| **`10_Definicje_Wlasnosci`** | Definicje, twierdzenia i ściągawki (42 notatki) | Formalna teoria, własności, ilustracje SVG, kontrprzykłady i pułapki egzaminacyjne |
| **`20_Schematy_Rozwiazywania`** | Algorytmy i diagramy (21 notatek) | Krokowe instrukcje rozwiązywania zadań z diagramami Mermaid |
| **`30_Zadania`** | Wzorcowe zadania i listy 1–3 + analiza wektorowa (14 notatek) | Pełne rozwiązania krok po kroku oraz listy zadań ze zwijanym kluczem odpowiedzi |
| **`99_Szablony`** | 5 gotowych szablonów notatek | Wzory do dopisywania własnych definicji, twierdzeń i zadań |

---

## 4. Jak efektywnie korzystać ze skarbca

1. **Zacznij od spisu treści (`00_MOC`):**
   - Otwórz notatkę **`Analiza Matematyczna 3 - Baza Wiedzy (MOC)`** — 2-kolumnowy panel startowy z ponumerowanym spisem wszystkich 77 notatek.
   - Otwórz **`Mapa kursu - Analiza 3.canvas`** — interaktywna mapa wizualna 6 działów kursu ze strzałkami zależności (działa natywnie w Obsidianie bez wtyczek).
   - Do powtórek przed egzaminem otwórz **`Zagadnienia na egzamin - Analiza Matematyczna 3 (2027)`** (checklista 30 zagadnień z checkboxami) oraz **`Zestawienie - Kontrprzykłady i ściągawka egzaminacyjna`**.
   - Na dole każdej notatki masz pasek nawigacji **`← Poprzednia · Spis treści (MOC) · Następna →`** do czytania materiału po kolei.
   - Archiwum **`Analiza_3.zip`** zawiera już wbudowany, lekki snippet CSS (`analiza3.css`) oraz kolory Widoku Grafu — wszystko uruchamia się automatycznie bez żadnych wtyczek JS i bez komunikatów bezpieczeństwa.
2. **Korzystaj ze zwijanych bloków (calloutów):**
   - Sekcje **Wskazówki**, **Przykłady** oraz **Klucz odpowiedzi** są domyślnie zwinięte — najpierw spróbuj rozwiązać zadanie samodzielnie, a potem kliknij nagłówek bloku, aby odsłonić rozwiązanie.
3. **Przełączaj widok czytania i edycji (`Ctrl + E`):**
   - W trybie podglądu (*Reading View* / *Live Preview*) wszystkie wzory matematyczne LaTeX, rysunki SVG i diagramy Mermaid wyświetlają się czytelnie.
4. **Przydatne skróty klawiszowe w Obsidianie:**
   - **`Ctrl + O`** (*Quick Switcher*) — błyskawiczne wyszukiwanie dowolnego pojęcia po nazwie (np. wpisz `Green`, `Hessa`, `Taylor`).
   - **`Ctrl + Shift + F`** — pełnotekstowe wyszukiwanie we wszystkich notatkach (np. po numerze zadania z listy).
   - **`Ctrl + G`** (*Widok grafu*) — wizualna mapa powiązań między wszystkimi zagadnieniami.
   - **`Ctrl + kliknięcie`** na link `[[...]]` — otwiera powiązaną notatkę w nowej karcie.
5. **Dodawanie własnych notatek ze szablonów:**
   - Wejdź w **Ustawienia** (ikona koła zębatego) -> **Wtyczki główne** (*Core plugins*) -> włącz **Szablony** (*Templates*), a w ich opcjach wskaż folder **`99_Szablony`**.
   - Tworząc nową notatkę, użyj polecenia *Szablony: Wstaw szablon* (`Ctrl + P`), aby od razu wstawić gotowy szkielet.

---

## 5. Najczęstsze problemy

- **Zamiast wzorów widzę kod `$$...$$` lub surowy tekst `> [!abstract]`:** kliknij ikonę książki w prawym górnym rogu karty (lub naciśnij **`Ctrl + E`**), aby przełączyć tryb źródłowy na tryb podglądu.
- **Linki `[[...]]` tworzą puste notatki zamiast otwierać istniejące:** upewnij się, że otworzyłeś w Obsidianie główny folder `Analiza_3` (a nie sam podfolder `00_MOC`), oraz że rozpakowałeś archiwum `.zip` przed otwarciem.
- **Stary układ grafu po aktualizacji:** zamknij kartę Widoku grafu i otwórz ją ponownie (`Ctrl + G`).
