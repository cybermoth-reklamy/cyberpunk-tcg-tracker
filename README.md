# cyberpunk-tcg-tracker

Prosta aplikacja mobilna (PWA) do ręcznego zapisywania wyników meczy Bo3 w Cyberpunk TCG.

- **Talie:** 3 Legendy i kolory. Kolory ustawiają się z Legend, można też je zaznaczyć ręcznie.
- **Import talii z oficjalnego deck buildera** (cyberpunktcg.com): w builderze Export deck → Format *Text List* albo *Melee* → Copy, a w aplikacji Talie → „Importuj z deck buildera” → wklej. Aplikacja rozpoznaje nazwę talii i 3 Legendy, a lista kart zapisuje się przy talii.
- **Wersje talii (v1, v2…):** przycisk „Zmień talię” zapisuje nową wersję z datą, opisem zmian i listą kart (zaczyna od listy poprzedniej wersji albo od listy wklejonej z buildera). Aplikacja wylicza różnice (+/− karty, zmiana Legend), pokazuje win% każdej wersji ze zmianą w pp i porównuje matchupy między wersjami. Mecze przypisują się do wersji automatycznie (według daty), z możliwością zmiany.
- **Edytor kart talii:** w „Zmień talię” (i przy nowej talii) każda karta z talii głównej i sideboardu ma przyciski − / +. Kartę dodasz po nazwie z podpowiedziami z oficjalnej bazy (131 kart poza Legendami), z liczbą kopii 1–3. Usunięte karty można przywrócić. Przy każdej karcie widać zmianę względem poprzedniej wersji, licznik kart talii (40–50) i ostrzeżenie przy ponad 3 kopiach. Całą listę można też edytować jako tekst albo wkleić z buildera. Zmiana Legend nie rusza reszty listy.
- **Mecze:** wynik (2-0, 2-1, 1-2, 0-2, 1-1, ID, BYE), kto zaczynał grę 1, archetyp przeciwnika (0–3 Legendy i kolory), data, notatka.
- **Turnieje:** opcjonalne. Mecz bez turnieju jest meczem towarzyskim.
- **Statystyki:** liczba meczy Bo3, win% = W/(W+L+D), rekord W-L-D, bilans gier, win% przy rozpoczynaniu i przy grze jako drugi, win% na archetypy przeciwników (po trójce Legend, po kolorach albo po pojedynczej Legendzie). Filtry: talia, turniej. BYE nie wlicza się do win%.
- **Dane:** zapisane tylko w urządzeniu (localStorage), aplikacja działa offline. Kopię JSON eksportujesz i importujesz w zakładce „Więcej”.

Lista 29 Legend i 131 pozostałych kart pochodzi z oficjalnej bazy kart cyberpunktcg.com (stan na 19.12.2026). Nowe Legendy można dopisać ręcznie w aplikacji.

## Instalacja na telefonie

1. Otwórz adres GitHub Pages tego repozytorium w Chrome (Android) albo Safari (iPhone).
2. Android: menu ⋮ → „Dodaj do ekranu głównego” / „Zainstaluj aplikację”. iPhone: Udostępnij → „Do ekranu początkowego”.

## Aktualizacja aplikacji (bez utraty danych)

Dane są w pamięci przeglądarki przypisanej do adresu strony. Aktualizacja podmienia tylko pliki aplikacji.
Nowa wersja pobiera się w tle przy uruchomieniu z internetem. Od wersji 1.2 aplikacja pokazuje wtedy baner „Dostępna nowa wersja” z przyciskiem „Odśwież”.
Ze starszej wersji: uruchom aplikację z internetem, zamknij ją całkowicie i uruchom ponownie. Numer wersji jest w zakładce „Więcej”.
Nie usuwaj aplikacji z ekranu głównego i nie czyść danych przeglądarki/strony, bo to kasuje dane. Przed większymi zmianami zrób kopię JSON.

## Pliki

- `index.html`: cała aplikacja (HTML, CSS, JS), bez zależności i bez kroku budowania.
- `sw.js`: service worker, który zapewnia działanie offline. Po zmianie plików podbij `CACHE` w `sw.js`.
- `manifest.webmanifest` i `icon*`: dane do instalacji jako aplikacja.

Narzędzie fanowskie, niezwiązane z WeirdCo ani CD PROJEKT RED.
