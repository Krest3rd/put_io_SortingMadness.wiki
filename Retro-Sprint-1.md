# Retrospektywa sprintu — SortingMadness

## Podsumowanie sprintu
W tym sprincie skupiliśmy się na stworzeniu wymaganej funkcjonalności i udało nam się spełnić wszystkie wymagania posiadające Buissness value. Dodatkowo stworzono dokumentację i skonfigurowano środowisko zarzącania projektem i wersjonowania kodu

---

## Co poszło dobrze
* Domknięcie kluczowych funkcjonalności i obsługi wielu algorytmów.
* Tworzenie czytelnej dokumentacji.
* Sprawdzenie ścieżki wydaniowej i konfiguracji CI/CD na gałęzi `master`.

---

## Co poszło źle / Wyzwania
* **Zbyt późny start z częścią zadań:** praca nawarstwiała się w końcówce sprintu, co zwiększało ryzyko pośpiechu przy testach i integracji.
* **Rozjazd priorytetów w backlogu:** część zadań pobocznych konkurowała z krytycznymi elementami.
* **Komunikacja w zespole:** zbyt późne informowanie o zmianach w kontraktach i strukturach klas.
* **„Zielony PR, czerwony `develop`” (problem przy merge):** zmergowano gałąź, która w momencie akceptacji przechodziła testy, ale po połączeniu psuła budowanie. Konkretnie dotyczyło to `SortServiceTest` tworzącego mocka — w międzyczasie na `develop` weszła zmiana dodająca argument do konstruktora, co unieważniło założenia testów.
* **Brak jasnego oznaczenia niestabilnych elementów:** nie wszystkie funkcjonalności/API, które mogły jeszcze ulec zmianie, były wyraźnie oznaczone dla reszty zespołu i testów.

---

## Akcje na kolejny sprint (Action Items)
* **Rozpoczęcie pracy wcześniej przed deadline:** rozbicie zadań na mniejsze kroki na początku sprintu i ustalenie wewnętrznego „code freeze” na testy/integrację przed końcem iteracji.
* **Trzymanie się priorytetów zadań w backlogu:** najpierw zadania blokujące (kontrakty, walidacja, CI), dopiero potem usprawnienia kosmetyczne i dodatki.
* **Poprawa komunikacji:** krótkie aktualizacje przy każdej zmianie sygnatur (konstruktory, DTO, endpointy) oraz oznaczanie zmian breaking/API w PR.
* **Zmiana procedury merge'owania:**
  * Wymóg aktualizacji gałęzi względem `develop` (rebase/merge) tuż przed finalnym merge'em.
  * Obowiązkowe ponowne uruchomienie testów po aktualizacji (nie opieramy się wyłącznie na wyniku sprzed zmian na `develop`).
  * Preferowanie konstruktorów/builderów lub przeglądanie zmian w testach mockujących przy modyfikacji zależności.
* **Oznaczenie funkcjonalności, która może jeszcze ulec zmianie:** wprowadzenie czytelnego oznaczenia (np. etykieta w issue/PR, sekcja w README/wiki lub adnotacja w dokumentacji), aby uniknąć pisania sztywnych integracji/testów wokół elementów w trakcie docierania.