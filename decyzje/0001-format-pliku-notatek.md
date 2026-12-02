# 0001 — Format pliku z notatkami

## Kontekst
Zgodnie z konstytucją projektu (pkt 3) notatki muszą być przechowywane w zwykłym pliku tekstowym czytelnym w dowolnym edytorze tekstu. W poprzednim podejściu z Budowy 2 (`notatnik`) przetestowano pięć wariantów generowania kodu zapisu z różnymi promptami i przykładami — od osobnych plików tekstowych dla każdej notatki (runda 1) oraz formatu JSON w jednym pliku (powtórka rundy 1) aż po ustrukturyzowany plik Markdown. Najbardziej czytelny okazał się pojedynczy plik Markdown z wyraźnymi nagłówkami wpisów.

## Decyzja
Wszystkie notatki zapisywane są w jednym pliku `notatki.md` w katalogu roboczym projektu, z użyciem kodowania `UTF-8` dla pełnej obsługi polskich znaków. Każdy wpis zaczyna się od nagłówka drugiego poziomu w formacie `## RRRR-MM-DD HH:mm — Tytuł` (z pauzą `—`), pod którym znajduje się jedno- lub wieloliniowa treść, a poszczególne notatki rozdziela jedna pusta linia; najnowsza notatka trafia zawsze na samą górę pliku (a lista w programie rozpoznaje wpisy po liniach zaczynających się od `## `).

## Odrzucone
- **Pojedynczy plik `notes.json` (tablica obiektów z polami `id`, `title`, `body`, `createdAt`)** — taki zapis pojawił się w powtórzonej rundzie 1; jest wygodny dla kodu, ale trudny do swobodnego czytania i ręcznej poprawy przez człowieka w zwykłym edytorze tekstu.
- **Osobny plik `.txt` na każdą notatkę (np. `notatka_RRRRMMDD_GGMMSS.txt`)** — wariant z pierwszej rundy; przy częstym notowaniu szybko zaśmieca katalog dziesiątkami plików i uniemożliwia przejrzenie historii notatek w jednym miejscu.
- **Zwykły plik tekstowy bez nagłówków i dat** — miesza tytuły z treścią i nie pozwala jednoznacznie oddzielić kolejnych wpisów przy ponownym wczytywaniu.

## Skutki
- Zapisane dane można otworzyć, przeczytać i ręcznie zmodyfikować w każdym edytorze tekstu, a obecność polskich znaków w `UTF-8` da się zweryfikować jednym rzutem oka.
- **Co ta decyzja utrudnia:** umieszczenie najnowszej notatki na początku pliku wyklucza zwykłe dopisywanie na końcu — każdy zapis wymaga wczytania całej dotychczasowej zawartości `notatki.md` i nadpisania pliku od nowa, przez co przerwanie zapisu, brak uprawnień (np. plik tylko do odczytu) lub błąd przy obcinaniu pustych linii grozi utratą starszych notatek.
- **Dodatkowe ograniczenia:** rozpoznawanie wpisów wyłącznie po prefiksie `## ` sprawia, że użycie nagłówka `## ` wewnątrz treści notatki rozbija wczytywanie listy, a brak osobnych pól czy identyfikatorów utrudnia w przyszłości dodanie edycji lub usuwania pojedynczych notatek bez budowy dokładniejszego parsera.
