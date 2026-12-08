# KaraokeNext — pobieranie programu

Instalatory i aktualizacje programu do prowadzenia karaoke. Konto GitHub nie jest potrzebne do pobrania ani do sprawdzania aktualizacji w aplikacji.

## Dostępne wydania

Stan na 8 grudnia 2026:

| System | Publiczny instalator |
| --- | --- |
| Windows 10/11, 64-bit (x64) | [KaraokeNext 0.7.6 — pobierz wydanie](https://github.com/komar106/KaraokeNext-Releases/releases/tag/windows-v0.7.6) |
| macOS Intel / Apple Silicon | W tym repozytorium jeszcze nie opublikowano instalatora |
| Windows 7 SP1, 32/64-bit | Wersja eksperymentalna; w tym repozytorium jeszcze nie opublikowano instalatora |

Wszystkie późniejsze opublikowane wersje znajdziesz na stronie [Releases](https://github.com/komar106/KaraokeNext-Releases/releases).

## Instalacja na Windows 10/11

1. Otwórz wybrane wydanie i sekcję **Assets**.
2. Pobierz `KaraokeNext-Setup-X.Y.Z-x64.exe`. Dla obecnego wydania jest to `KaraokeNext-Setup-0.7.6-x64.exe`.
3. Uruchom instalator po zakończeniu występu i zamknięciu programu.

Pliki **Source code (zip/tar.gz)** nie są instalatorem — zawierają tylko opis tego repozytorium. Plik `.exe.sha256` służy do sprawdzenia integralności pobranego EXE. Nie zastępuje podpisu wydawcy; instalator 0.7.6 nie ma podpisu Authenticode.

## Aktualizacja w programie

Od wersji 0.7.6: **Ustawienia → Aktualizacje programu → Sprawdź aktualizacje**. Po pobraniu wybierz **Zamknij i uruchom instalator** po zakończeniu występu. Aktualizacja z instalatora zachowuje kolejkę, bazę, filmy i ustawienia.

Dla wersji starszych niż 0.7.6 pierwszą aktualizację wykonaj przez pobranie instalatora. Wersję przenośną instaluj w osobnym folderze; jej danych nie przenosi się automatycznie.

## Wersje testowe i źródła

Wydania oznaczone **Pre-release** są testowe. Eksperymentalna wersja Windows 7 ma osobne oznaczenia i nie zastępuje zwykłego instalatora Windows 10/11.

To repozytorium zawiera wyłącznie dystrybucję programu. Kod źródłowy jest prywatny. Szczegóły zmian, ograniczenia i informacje o dołączonych narzędziach są w opisie każdego wydania oraz w paczce programu.
