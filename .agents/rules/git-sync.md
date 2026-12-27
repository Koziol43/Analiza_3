---
trigger: always_on
description: Automatyczne commitowanie i wypychanie zmian w skarbcu Obsidian do GitHub (Koziol43/Analiza_3)
---

# Automatyczna synchronizacja Git

Po każdej większej serii poprawek lub po dodaniu nowych notatek w skarbcu `d:\Obsidian\Analiza`:

1. Sprawdź `git status` i dodaj zmodyfikowane lub nowe pliki (`git add`).
2. Utwórz commit z krótkim, rzeczowym opisem zmian po polsku.
3. Wypchnij zmiany na gałąź `main` repozytorium `https://github.com/Koziol43/Analiza_3` (`git push origin main`).
4. Nie dodawaj plików wykluczonych w `.gitignore` (stan lokalny interfejsu Obsidiana, pliki tymczasowe itp.).
