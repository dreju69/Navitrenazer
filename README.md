# Trenażer nawigacyjny

Trenażer to aplikacja w przeglądarce do ćwiczenia rachunkowych podstaw nawigacji morskiej. Zadania mają losowe dane, każdy krok rozwiązania jest sprawdzany osobno, a przy błędzie program podaje, na czym on polega.

**Uruchom trenażer: [dreju69.github.io/Navitrenazer](https://dreju69.github.io/Navitrenazer/)**

Nie trzeba niczego instalować ani zakładać konta. Trenażer działa na komputerze, tablecie i telefonie.

Autor: dr hab. inż. kpt.ż.w. Andrzej Bąk, prof. PM, Politechnika Morska w Szczecinie.

---

## Dla kogo i do czego

Trenażer jest przeznaczony dla studentów nawigacji pierwszych lat. Służy do samodzielnego ćwiczenia przeliczeń, które na egzaminie i na mostku trzeba umieć wykonać bez pomyłki: od kursu kompasowego, przez pozycję obserwowaną i pływy, po planowanie podróży.

Trenażer nie zastępuje symulatora mostka ani zajęć z mapą. Przygotowuje do nich: ćwiczy rachunek i rozumienie zależności, a mapa przy zadaniu pokazuje, co z tego rachunku wynika.

Każde zadanie przechodzi ten sam schemat:

1. **Zasada.** Krótka teoria modułu: wzory, konwencje znaków, typowe błędy.
2. **Zastosowanie.** Zadanie z losowymi danymi, rozwiązywane krok po kroku.
3. **Ograniczenia.** Symulacja pokazująca, jak niepewność danych (błąd dewiacji, prądu, namiaru, wysokości wody) przenosi się na wynik.
4. **Weryfikacja.** Kroki kontrolne, np. poprawka kompasu albo odległość mijania niebezpieczeństwa.
5. **Decyzja.** Pytanie, na które odpowiada nawigator: czy wystarczy zapas wody, po ilu milach sprawdzić pozycję, czy pława zostanie minięta bezpiecznie.

## Moduły

| Nr | Moduł | Zadania |
| --- | --- | --- |
| 0 | Podstawy | różnica szerokości i długości, współrzędne z Δφ i Δλ, jednostki drogi, prędkości i głębokości, jednostki kąta i czasu, żegluga po równoleżniku (zboczenie nawigacyjne), żegluga po południku i równoleżniku, kurs, namiar i kąt kursowy, systemy podziału widnokręgu |
| 1 | Kompas | KR → KK, KK → KR, namiar kompasowy → rzeczywisty, poprawka kompasu z nabieżnika, deklinacja na rok bieżący, kurs i namiar żyrokompasowy, poprawka żyrokompasu |
| 2 | Zliczenie i prąd | zliczenie rachunkowe, dryf i prąd (droga nad dnem), kurs do sterowania na prądzie, prąd z dwóch pozycji |
| 3 | Pozycja obserwowana | dwa namiary, namiar i odległość, dwie odległości, namiar podwójny |
| 4 | Pływy | wysokość pływu o godzinie, godzina dla wysokości, port wtórny, okno pływowe |
| 5 | Loksodroma i ortodroma | loksodroma, ortodroma, wierzchołek ortodromy, punkty pośrednie |
| 6 | Planowanie podróży | odcinki trasy i punkt rozpoczęcia zwrotu, UKC z osiadaniem, korytarz XTD, monitorowanie odcinka |
| 7 | Dewiacja i kompensacja | dewiacja z porównania z żyrokompasem, dewiacja z namiarów na odległy obiekt, współczynniki A–E, krzywa i tabela dewiacji, kompensacja, zmiana szerokości magnetycznej |
| 8 | Oznakowanie IALA | znaki boczne w regionach A i B, znaki kardynalne, rozpoznanie znaku w nocy i w dzień, dobór znaku do niebezpieczeństwa |
| 9 | Światła i zasięgi | charakterystyka światła, pozycja w spisie świateł, sygnał mgłowy, widnokrąg i zasięg widoczności obiektu, zasięg geograficzny, nominalny i świetlny, godzina pojawienia się światła |
| 10 | Światła na mapie i sektory | opis światła na mapie, znak na mapie a znak na wodzie, odczyt i nanoszenie sektorów, światło kierunkowe, nabieżnik |

Moduły są na dwóch stronach wyboru: 0–5 i 6–10. Są ułożone w kolejności nauki. Moduł 7 rozwija moduł 1 i można go przerobić zaraz po nim, a moduły 8–10 najlepiej robić razem. Każdy ma własny kolor i własną stronę teorii oraz ograniczeń.

## Jak rozwiązywać zadania

1. Wybierz moduł na stronie głównej. Jeśli zaczynasz, przeczytaj najpierw jego **Zasadę**.
2. Wybierz typ zadania. Program wylosuje dane; nowe dane dostaniesz przyciskiem **Nowe zadanie tego typu**.
3. Uzupełnij kroki po kolei. Pod nazwą każdego kroku jest podana tolerancja.
4. Kliknij **Sprawdź**. Każdy krok dostaje ocenę:
   - **✓ poprawny** – wynik mieści się w tolerancji;
   - **✗ błędny** – program podaje rozpoznany błąd, np. „Dewiacja wzięta dla namiaru” albo „Prąd odłożony z kierunku”;
   - **↳ błąd przeniesiony** – ten krok jest policzony dobrze, ale z błędnego wyniku wcześniejszego kroku.
5. Popraw błędy i sprawdź ponownie. **Pokaż rozwiązanie** pokazuje wartości wzorcowe i wzory; ten fakt jest odnotowywany w raporcie.

### Jak wpisywać wartości

| Wartość | Przykłady zapisu |
| --- | --- |
| Kurs, namiar | `047,5` lub `47.5` |
| Poprawka ze znakiem (E +, W −) | `-2,5`, `2,5 W`, `6°30'E` |
| Szerokość, długość | `54°12,3'N`, `54 12,3 N`, `014°20,5'E` |
| Godzina | `14:35` lub `1435` |
| Rozpoznanie znaku, światła, sektora | lista odpowiedzi |
| Decyzja | lista: tak / nie |

Przecinek i kropka dziesiętna są traktowane tak samo.

### Mapa przy zadaniu

W większości zadań modułów 0, 2–7, 9 i 10 obok danych jest mapa albo wykres. Przed sprawdzeniem pokazuje dane, po sprawdzeniu Twój wynik (pomarańczowy), a po kliknięciu **Pokaż rozwiązanie** także wynik wzorcowy (zielony, przerywany). W modułach 8–10 widać też znak w dzień, symbol z mapy albo migające światło z wykresem w czasie. W module Pływy jest to krzywa pływu, w module Loksodroma i ortodroma szkic na siatce Merkatora.

## Dla prowadzącego

**Kod zadania.** Każde zadanie ma kod, np. `M4-T2-2026-48213` (moduł, typ, rok, numer losowania). Ten sam kod daje zawsze to samo zadanie. Wpisz go na stronie modułu w polu **Otwórz zadanie z kodu**, żeby zobaczyć zadanie studenta. Kod jest też w adresie strony, więc link do zadania można wysłać.

**Raport.** Na stronie **Raport** student wpisuje imię, nazwisko i numer albumu, a potem pobiera plik CSV, który otwiera się w Excelu. Plik ma dwie części:

- podsumowanie zadań: kod, liczba prób, liczba poprawnych i błędnych kroków, czy decyzja była poprawna, czy rozwiązanie było oglądane, czas pracy nad zadaniem;
- szczegóły kroków: dla każdej próby i każdego kroku wpis studenta, ocena, rozpoznany błąd i wartość wzorcowa.

Raport obejmuje zadania sprawdzone od otwarcia trenażera w danej karcie przeglądarki. Po zamknięciu karty znika, dlatego trzeba go pobrać przed zamknięciem.

## Jak działa sprawdzanie

Każdy krok jest porównywany z wartością wzorcową z jawną tolerancją. Gdy wynik się nie zgadza, program:

1. liczy ten krok z wcześniejszych wyników studenta; jeśli się zgadza, oznacza **błąd przeniesiony**;
2. sprawdza listę typowych błędów dla tego kroku (zły znak, zły kierunek przeliczenia, minuty jako ułamek dziesiętny, brak interpolacji itd.);
3. jeśli żaden nie pasuje, zgłasza **błąd rachunkowy** i podaje wzór kroku.

Krok policzony poprawnie z wcześniejszych wyników, które same mieściły się w tolerancji, jest uznawany za poprawny: różnica pochodzi wtedy tylko z zaokrągleń. Typowy błąd, który daje wynik w tolerancji, nie jest zgłaszany.

Wzory zostały sprawdzone niezależnymi metodami: ortodroma wzorem haversine, loksodroma całkowaniem numerycznym, a namiar podwójny i kurs na prądzie geometrycznie. Symulacje na stronach ograniczeń mają obok siebie kontrolę analityczną.

## Przyjęte umowy i uproszczenia

- Poprawki wschodnie (E) są dodatnie, zachodnie (W) ujemne. Tablica dewiacji jest według kursu kompasowego KK, co 15°.
- **Żyrokompas:** dewiację szybkościową liczy się ze wzoru przybliżonego, δV = −57,3° · V · cos KR / (902,5 · cos φ).
- **Dewiacja:** δ = A + B sin KK + C cos KK + D sin 2KK + E cos 2KK. Progi w pytaniach decyzyjnych są przyjęte na potrzeby zadań.
- Prąd podaje się w kierunku, w którym płynie, wiatr – z kierunku, z którego wieje. Wiatr z lewej burty znosi statek w prawo.
- **Pływy:** porty i przewidywania są fikcyjne. Krzywa pływu między wodami jest cosinusowa, tablice podają czas UTC, a różnice portu wtórnego są stałe (bez interpolacji między syzygium a kwadraturą).
- **Loksodroma i ortodroma:** Ziemia jest traktowana jako kula, 1′ łuku koła wielkiego = 1 Mm.
- **Oznakowanie:** znaki i rytmy świateł według IALA R1001. Czasy pojedynczych błysków są uproszczone, a okresy i liczby błysków zgodne z zaleceniem.
- **Zasięgi:** d = 2,08 · √h. Zasięg świetlny liczy się z prawa Allarda według IALA E200-2. Wysokości świateł są podane nad MHWS.
- **Spis świateł:** nazwy, numery i dane świateł są fikcyjne i nie służą do nawigacji. Granice sektorów są podane od morza.
- **Osiadanie:** wzór Barrassa, Cb · V² / 100 na wodach otwartych, dwa razy więcej na torze ograniczonym.
- **Monitorowanie** w module 6 korzysta z prostego modelu kinematycznego.

## Prywatność

Cały trenażer działa w przeglądarce. Wpisane odpowiedzi, wyniki i dane w raporcie nie są nigdzie wysyłane ani zapisywane na serwerze; trafiają tylko do pliku CSV, który student pobiera sam. Strona nie używa plików cookie, analityki ani zewnętrznych czcionek.

## Wymagania

- Aktualna przeglądarka: Chrome, Edge, Firefox albo Safari, także na telefonie i tablecie.
- Przy pierwszym otwarciu przeglądarka pobiera około 4 MB (aplikacja .NET WebAssembly). Kolejne otwarcia korzystają z pamięci podręcznej.
- Po wczytaniu trenażer nie potrzebuje połączenia z siecią aż do zamknięcia karty.

## Zawartość repozytorium

To repozytorium zawiera skompilowaną wersję aplikacji, publikowaną przez GitHub Pages:

| Plik lub folder | Rola |
| --- | --- |
| `index.html` | strona startowa aplikacji |
| `404.html` | kopia `index.html`; dzięki niej działa odświeżanie podstron i linki do zadań |
| `.nojekyll` | wyłącza przetwarzanie Jekyll, które pominęłoby foldery z podkreśleniem |
| `_framework/` | skompilowana aplikacja i środowisko .NET WebAssembly |
| `_content/` | arkusz stylów i czcionki |
| `favicon.svg` | ikona strony |

Kod źródłowy (C#, Blazor WebAssembly, .NET 10) nie jest częścią tego repozytorium.

### Uruchomienie lokalne

Plików nie da się otworzyć bezpośrednio z dysku (adres `file://`). Potrzebny jest lokalny serwer, a aplikacja oczekuje adresu `/Navitrenazer/`. Na Macu albo w Linuksie:

```bash
mkdir -p ~/trenazer-test
git clone https://github.com/dreju69/Navitrenazer.git ~/trenazer-test/Navitrenazer
cd ~/trenazer-test
python3 -m http.server 8000
```

Potem otwórz w przeglądarce `http://localhost:8000/Navitrenazer/`.

## Zgłaszanie uwag

Błędy w zadaniach, w ocenie kroku albo w teorii zgłaszaj przez zakładkę **Issues** tego repozytorium. Podaj kod zadania i numer kroku oraz wpisaną wartość. Kod pozwala odtworzyć dokładnie to samo zadanie.

## Licencje

© 2026 dr hab. inż. kpt.ż.w. Andrzej Bąk, Politechnika Morska w Szczecinie.

Czcionki Fira Sans i Fira Sans Condensed są udostępnione na licencji SIL Open Font License 1.1; jej tekst jest w `_content/Trenazer.Interfejs/fonty/OFL-FiraSans.txt`.
