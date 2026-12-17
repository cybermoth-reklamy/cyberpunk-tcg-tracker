# cyberpunk-tcg-tracker

Prosta aplikacja mobilna (PWA) do ręcznego zapisywania wyników meczy Bo3 w Cyberpunk TCG.

- **Talie:** 3 Legendy i kolory. Kolory ustawiają się z Legend, można też je zaznaczyć ręcznie.
- **Import talii z oficjalnego deck buildera** (cyberpunktcg.com): w builderze Export deck → Format *Text List* albo *Melee* → Copy, a w aplikacji Talie → „Importuj z deck buildera” → wklej. Aplikacja rozpoznaje nazwę talii i 3 Legendy, a lista kart zapisuje się przy talii.
- **Mecze:** wynik (2-0, 2-1, 1-2, 0-2, 1-1, ID, BYE), kto zaczynał grę 1, archetyp przeciwnika (0–3 Legendy i kolory), data, notatka.
- **Turnieje:** opcjonalne. Mecz bez turnieju jest meczem towarzyskim.
- **Statystyki:** liczba meczy Bo3, win% = W/(W+L+D), rekord W-L-D, bilans gier, win% przy rozpoczynaniu i przy grze jako drugi, win% na archetypy przeciwników (po trójce Legend, po kolorach albo po pojedynczej Legendzie). Filtry: talia, turniej. BYE nie wlicza się do win%.
- **Dane:** zapisane tylko w urządzeniu (localStorage), aplikacja działa offline. Kopię JSON eksportujesz i importujesz w zakładce „Więcej”.

Lista 29 Legend pochodzi z oficjalnej bazy kart cyberpunktcg.com (stan na 17.12.2026). Nowe Legendy można dopisać ręcznie w aplikacji.

## Instalacja na telefonie

1. Otwórz adres GitHub Pages tego repozytorium w Chrome (Android) albo Safari (iPhone).
2. Android: menu ⋮ → „Dodaj do ekranu głównego” / „Zainstaluj aplikację”. iPhone: Udostępnij → „Do ekranu początkowego”.

## Pliki

- `index.html`: cała aplikacja (HTML, CSS, JS), bez zależności i bez kroku budowania.
- `sw.js`: service worker, który zapewnia działanie offline. Po zmianie plików podbij `CACHE` w `sw.js`.
- `manifest.webmanifest` i `icon*`: dane do instalacji jako aplikacja.

Narzędzie fanowskie, niezwiązane z WeirdCo ani CD PROJEKT RED.
