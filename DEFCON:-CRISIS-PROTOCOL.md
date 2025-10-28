============================================================
1. Uruchomienie i wymagania
============================================================

Projekt jest aplikacją typu "single page" (SPA) i nie wymaga serwera.

1.  Pobierz kod: Sklonuj repozytorium lub pobierz plik index.html.
2.  Uruchom: Otwórz plik index.html w dowolnej nowoczesnej przeglądarce internetowej (Chrome, Firefox, Edge).

Gra automatycznie skaluje się do rozmiaru Twojego okna przeglądarki.

============================================================
2. Cel Gry i Warunki Zwycięstwa
============================================================

Celem gracza jest przetrwanie 8 Tur (Modułów) i osiągnięcie pełnej stabilizacji regionu, zarządzając globalnymi zasobami oraz kontrolując lokalne wskaźniki w trzech strefach (A, B, C).

***WARUNKI ZWYCIĘSTWA (Po Turze 8)***
Misja jest sukcesem, jeśli spełnione są wszystkie poniższe kryteria:
* Srednie Poparcie (Trust) we wszystkich strefach jest >= 50.
* Maksymalne Ryzyko (Risk) w dowolnej strefie jest <= 70.
* Wskaźnik Infrastruktury Krytycznej (BCI) jest >= 60.

***WARUNKI PORAŻKI (Natychmiastowa Eskalacja)***
Gra kończy się natychmiastową porażką, jeśli:
* Wskaźnik Infrastruktury Krytycznej (BCI) spadnie poniżej 40.
* Maksymalne Ryzyko (Risk) w dowolnej strefie przekroczy 90.

============================================================
3. Wskaźniki i Zasoby Globalne
============================================================

Wskaźniki (od 0 do 100%) reprezentują stan zasobów i systemów w globalnym dowództwie.

| Ikona | Wskaźnik | Opis |
| :---: | :--- | :--- |
| 💠 | Zasoby strategiczne (BUDGET) | Finanse na operacje. |
| 🧭 | Dowództwo operacyjne (STAFF) | Dostępny personel i koordynacja. |
| 🛠️ | Logistyka / sprzęt (GEAR) | Zapasy i środki techniczne. |
| 🏛️ | Infrastruktura krytyczna (BCI) | Odporność kluczowej infrastruktury. Wskaźnik porażki. |

============================================================
4. Wskaźniki Lokalne (Strefy A, B, C)
============================================================

Wskaźniki modyfikowane bezpośrednio przez efekty strefowe kart.

| Ikona | Wskaźnik | Opis |
| :---: | :--- | :--- |
| 👥 | Poparcie (TRUST) | Zaufanie ludności i stabilność społeczna. |
| ⚠️ | Ryzyko (RISK) | Poziom zagrożenia operacyjnego i eskalacji kryzysu. Wskaźnik porażki. |

***KLUCZOWA MECHANIKA: PROPAGACJA RYZYKA***
Jeśli Ryzyko w którejkolwiek strefie przekracza 60, jest ono automatycznie propagowane (rozprzestrzeniane) na sąsiednie strefy (A <-> B <-> C), zwiększając ich bazowe Ryzyko w kolejnej turze.

============================================================
5. Fazy Tury i Aktywacja Kart
============================================================

***5.1. FAZA POCZĄTKOWA (Dociąganie)***
* Otrzymujesz 3 jednostki Energii (⚡).
* Dociągasz 3 Karty Decyzji na rękę.

***5.2. FAZA DECYZJI (Akcje)***
* Zużywaj Energię (Koszt: 1 lub 2 ⚡), aktywując karty z ręki.
* AKTYWACJA Z WYBOREM STREFY:
    1.  Kliknij kartę.
    2.  Wybierz opcję AKTYWUJ.
    3.  Jeśli karta ma efekt lokalny, MUSISZ wybrać Strefę (A, B lub C) w panelu modalu.
    4.  Kliknij WYKONAJ AKCJĘ.

***5.3. QUIZ / TESTY MODUŁOWE***
Na początku każdej z pierwszych 8 tur pojawia się Quiz/Test związany z aktualnym modułem. Poprawna odpowiedź daje bonusy, błędna - kary.

***5.4. ZAKOŃCZENIE TURY***
* Kliknij PRZEJDŹ DO NASTĘPNEJ TURY.
* Obliczane są efekty Propagacji Ryzyka oraz może wystąpić Losowy Twist Globalny.
* Rozpoczyna się kolejna tura.