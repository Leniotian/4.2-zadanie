# Notatnik v2 — Zadanie 4.2 (Konstytucja projektu i pierwsza decyzja)

Repozytorium zawiera fundament projektu `notatnik-v2` przed napisaniem pierwszej linijki kodu:
- [`konstytucja.md`](konstytucja.md) — siedem niezmiennych zasad projektu, których żadna przyszła specyfikacja nie może złamać.
- [`decyzje/0001-format-pliku-notatek.md`](decyzje/0001-format-pliku-notatek.md) — zapis pierwszej decyzji architektonicznej o formacie pliku `notatki.md` na podstawie realizacji z Budowy 2, wraz z odrzuconymi wariantami i tym, co decyzja utrudnia.

---

## 1. Rozsortowanie dwunastu zdań

Poniżej znajduje się wszystkie dwanaście zdań z listy ćwiczenia przypisanych do czterech miejsc: **plik reguł**, **specyfikacja**, **konstytucja** oraz **zapis decyzji**. Dwa celowo dwuznaczne zdania zostały wyróżnione wraz z wyjaśnieniem, od czego zależy ich przypisanie.

### Plik reguł (`AGENTS.md` — jak pisać kod i jak ma pracować agent)
1. **Metoda nie może być dłuższa niż dwadzieścia linii.** — reguła stylu i struktury kodu; nie mówi ani czym program jest, ani co robi funkcja.
2. **Nie zmieniaj plików, o które nie było prośby.** — zasada dyscypliny pracy agenta kodującego, dołączana do każdego zapytania.
3. **[Dwuznaczne #1] Wszystkie pliki w UTF-8.** *(wariant podstawowy: plik reguł)*
   - **Od czego zależy odpowiedź:** Jeśli „wszystkie pliki” odnosi się do plików tworzonych w repozytorium przez agenta (kod `.cs`, widoki `.axaml`, dokumenty `.md`), jest to wytyczna kodowania w **pliku reguł**. Jeśli jednak zdanie dotyczy plików danych generowanych przez samą aplikację dla użytkownika (np. `notatki.md`, by polskie znaki otwierały się poprawnie w każdym edytorze), należy je umieścić w **konstytucji** (stała prawda niezależna od funkcji) albo w **specyfikacji** (wymaganie konkretnej funkcji zapisu).

### Specyfikacja (co robi funkcja i po czym poznać, że działa)
4. **Kiedy tytuł notatki jest pusty, przycisk zapisu jest nieaktywny.** — konkretne, testowalne zachowanie pojedynczego ekranu / formularza.
5. **Notatki sortujemy od najnowszej.** — opis działania funkcji listy i zapisu; w kolejnej wersji specyfikacji kolejność może ulec zmianie.
6. **[Dwuznaczne #2] Program uruchamia się w mniej niż dwie sekundy.** *(wariant podstawowy: specyfikacja)*
   - **Od czego zależy odpowiedź:** Jeśli traktujemy czas startu jako mierzalne wymaganie niefunkcjonalne i kryterium odbioru sprawdzane przy uruchomieniu danej wersji programu, trafia ono do **specyfikacji**. Jeśli natomiast zespół uzna ten limit za bezwzględne założenie tożsamościowe programu, którego żadna przyszła funkcja nie ma prawa spowolnić (nawet za cenę rezygnacji z funkcji), zdanie przechodzi do **konstytucji**.

### Konstytucja (to, co zostaje prawdą niezależnie od dopisywanych funkcji)
7. **Program nie wymaga połączenia z internetem.** — stała cecha działania lokalnego (offline-first), obowiązująca przez cały cykl życia aplikacji.
8. **Program jest dla jednej osoby na jednym komputerze.** — podstawowe określenie tego, czym ten program jest (bez wielodostępu i kont).
9. **Komunikaty o błędach są po polsku.** — stałe wymaganie językowe obejmujące każdy komunikat niezależnie od funkcji (spójne z zasadą polskiego interfejsu w `konstytucja.md`).
10. **Dane nigdy nie opuszczają komputera użytkownika.** — niezmienna granica prywatności, której nie może złamać żadna przyszła funkcja (np. synchronizacja).

### Zapis decyzji (`decyzje/*.md` — wybór spośród alternatyw i jego powód)
11. **Wybraliśmy Markdown zamiast JSON, bo plik ma być czytelny w edytorze.** — zawiera zarówno wybrany wariant, odrzuconą alternatywę, jak i uzasadnienie „dlaczego”.
12. **Zrezygnowaliśmy z wyszukiwania w tej wersji, bo wydłużyłoby tydzień o drugi.** — zapis podjętej decyzji o ograniczeniu zakresu wraz z jej powodem.

---

## 2. Zasada z szablonu konstytucji Spec Kit

- **Źródło:** [Szablon konstytucji Spec Kit (`constitution-template.md`)](https://raw.githubusercontent.com/github/spec-kit/main/templates/constitution-template.md)
- **Data odczytania:** `2026-12-02`
- **Wybrana zasada:** **`I. Library-First`** — *„Every feature starts as a standalone library; Libraries must be self-contained, independently testable, documented; Clear purpose required - no organizational-only libraries”* (każda funkcja zaczyna się jako osobna, samodzielna biblioteka z własnymi testami i dokumentacją).
- **Dlaczego dla notatnika byłaby bez sensu:** Dla małego, jednoosobowego notatnika desktopowego wydzielanie każdej drobnej funkcji (takiej jak zapis czy wyświetlenie listy wpisów) do osobnej, niezależnej biblioteki z własnym API i dokumentacją wprowadziłoby sztuczną złożoność oraz zbędny narzut organizacyjny tam, gdzie wystarczy prosty kod w jednym projekcie aplikacji.
