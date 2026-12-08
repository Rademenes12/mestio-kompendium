# Jak konkurencja PL zrobiła KSeF — raport 1:1 (stan 08.12.2026, powierzchnia publiczna)

Cel: odpowiedzi dla listy kontrolnej „KSeF: czego brakuje do budowy modułu" (Perplexity, 08.12) — sekcje A–F. Metoda: tylko bezpośrednie pobrania stron (bez snippetów), cytaty 1:1.

## 1. Weles3 + ToMojDom (Weles sp. z o.o. sp. k., NIP 1231399770)

**(1) Podłączenie wspólnoty** — model certyfikatu firmowego Welesa; klient nie generuje własnego certyfikatu/tokena:
- „System Weles3 posiada swój własny certyfikat firmowy do obsługi `KSeF 2.0`. Aby móc wysyłać i odbierać faktury przez KSeF w Weles3, osoba uprawniona musi nadać uprawnienia systemowi Weles3 do dostępu do KSeF danej wspólnoty." (doc.weles3.pl/ksiegowe/ksef/uprawnienia-ksef.html)
- „Autoryzacja jest bardzo prosta, wystarczy przekazać plik `xml` osobie wymienionej w `ZAW-FA`, w sekcji `C`, do podpisu cyfrowego. Osoba ta podpisuje plik i odsyła do użytkownika Weles3, który następnie importuje plik do systemu." (tamże)
- Kto podpisuje: osoba z ZAW-FA sekcja C / Administrator KSeF / podmiot z „prawem do dalszego przekazywania uprawnienia"; metody: profil zaufany, certyfikat kwalifikowany, pieczęć firmowa lub certyfikat KSeF, „XAdES otoczony"; możliwe przez podpis.gov.pl (autoryzacja-ksef.html).
- ZAW-FA: „Składamy dla każdej wspólnoty mieszkaniowej oddzielnie… Składamy tylko raz, tylko na jedną osobę uprawnioną"; sekcja E — podpisy członkowie zarządu (druk-zaw-fa.html).

**(2) Sekrety/stany** — klient bez sekretów: „Nie muszą mieć Państwo certyfikatów lub tokenów - przesyłanie i odbieranie faktur będzie się odbywało na certyfikacie firmy Weles." Pliki autoryzacyjne jednorazowe: „podpisane i wgrać w ciągu 10 minut." Stany per zasób (zmiany-pod-ksef.html): `Wyłączenie wysyłki do KSeF`, `Wyłączenie odbioru KSeF`, `Miesiąc rozpoczęcia wysyłek` (domyślnie 2026-04, max do 2027-01).

**(3) Odbiór/harmonogram** — przełącznik per zasób: „Wyłączenie obostrzeń… Nadal będzie można odbierać faktury kosztowe z KSeF." Limity/paczek nie opisano (luka). Uwaga wysyłki: „Jeśli w KSeF znajdują się faktury elektroniczne sprzedażowe, system będzie wymuszał wysyłkę… niezależnie od miesiąca."

**(4) Skrzynka** — obieg dokumentów łączy KSeF i Google Drive w jednym oknie; „Pole Konto > domyślnie podpowiadany system KSeF"; filtrowanie po zasobie/statusie/przypisaniu, OCR, autouzupełnianie kontrahenta: „System automatycznie rozpoznawał i podpowiadał nieruchomość i kontrahenta… jeżeli podobne koszty były już księgowane." Duplikaty/wyjątki nieopisane.

**(5) Rozliczenia roczne/czynsz** — tak, pełne naliczenia+księgowość w cenie; ToMojDom = portal właściciela.
**(6) Ceny KSeF** — w cenie (1,60 zł netto/lokal/mies., min. 200 lokali; wspólnotowa 2,10 zł; instalacja 250–500 zł).

## 2. myWspolnota

**(1) Podłączenie** — mechanizmu NIE opisano publicznie; tylko deklaracje:
- FAQ: „Tak. myWspolnota posiada dedykowany moduł obsługi KSeF, umożliwiający pobieranie faktur kosztowych wspólnoty, nadawanie numerów KSeF oraz archiwizację dokumentów zgodnie z wymogami Ministerstwa Finansów."
- Dla zarządców: „KSeF 2026 i pełna zgodność z przepisami… Automatyczne archiwizowanie dokumentów kosztowych, pobieranie faktur i rejestr zgodny z przepisami skarbowymi."
- Regulamin: „Masowe wprowadzanie wymiaru opłat, wyciągów MT940 i faktur KSeF" (sugeruje import ręczny).
**(2)–(4) Sekrety/stany/harmonogram/skrzynka** — brak publicznego opisu. **(5)** rozliczenia liczników tak. **(6)** KSeF w cenie (125/299/749 zł netto/mies.).

## 3. OsiedleApp

**Brak publicznego opisu KSeF** (słowo KSeF nie występuje na / ani /pricing). Finanse: „Automatyczny import i parowanie MT940/CSV", bramki BLIK, eksport do programów księgowych. Publikowana integracja faktur = **inFakt** w module ODPN (Tarcza Audytowa AI). **(5)** Finanse Pro tak. **(6)** cennik bez pozycji KSeF (99/249/449/699 zł/mies. 1–10 lokali).

## 4. Mieszczanin / e-kartoteka (Mieszczanin Informatyka, Mysłowice)

**(1) Podłączenie** — model certyfikatowy, wspólnota nadaje uprawnienia zarządcy:
- „Przekaż informację zarządzanym wspólnotom, aby uzyskały dostęp do KSeF i nadały Ci uprawnienia do odbierania i wystawiania faktur w ich imieniu… Jeśli wspólnota nie wie, jak — przekaż jej nasz poradnik: pobierz poradnik dla WM." (PDF: mieszczanin.pl/app/uploads/2026/02/wm-ksef-logowanie-nadawanie-uprawnien-3.pdf — uprawnienie „Do wystawiania i przeglądania faktur jako przedstawiciel podatkowy")
- „Wygeneruj dla siebie certyfikat, który będziesz musiał wskazać w programie Mieszczanin. Certyfikaty można generować w Aplikacji Podatnika KSeF 2.0."

**(2) Sekrety/stany** — certyfikat wgrywany przez użytkownika: „Katalogi → Definicje → Księgowość (SŁONie) lub KSeF, dodaj nowy certyfikat." Stany per płatnik: kolumna „Integracja z KSeF" + „Ustawienie daty integracji płatnika z KSeF".
**(3) Odbiór/harmonogram** — moduł e-Mieszkaniec; automat bez szczegółów: „W samym październiku 2026 roku e-Mieszkanin pobrał z KSeF łącznie 378 989 faktur kosztowych" (blog 04.11.2026). Wysyłka: „W miesiącu uruchomienia nie może być jeszcze żadnych wystawionych dokumentów"; „Integracja rusza zawsze od pierwszego dnia miesiąca" (PDF start).
**(4) Skrzynka** — e-obieg: prezentacja w e-kartotece + „akceptacja przez zarząd wspólnoty", „automatyczne księgowanie w księdze głównej… (SŁONie)", „już wkrótce: automatyczne dodawanie numeru KSeF do tytułu przelewu". Akceptacje wielogłosowe: „ustalcie, ile głosów «za» będzie potrzebne do zaakceptowania każdej faktury" (info.e-kartoteka.pl).
**(5)** rozliczenia roczne tak (SŁONie). **(6)** KSeF w pakiecie I dla wspólnot od 500 lokali; **wycena indywidualna** (potwierdzona zewnętrznie pomyslnaaplikacje.pl).

## 5. eMieszkaniec (Olsztyn) — najkompletniejsza instrukcja branżowa (ksef.emieszkaniec.pl)

**(1) Podłączenie** — łańcuch: ZAW-FA → KSeF-master → uprawnienia → certyfikat:
- „Nadanie uprawnień KSeF-masterowi odbywa się poprzez złożenie formularza ZAW-FA we właściwym urzędzie skarbowym."
- „ZAW-FA można wygenerować w systemie eMieszkaniec (Dokumenty → Dokumenty urzędowe → Administracja skarbowa → ZAW-FA)."
- Uprawnienie: podmiotowi („Do wystawiania i przeglądania faktur", z prawem dalszego przekazywania — podmiot musi mieć pieczęć elektroniczną) lub osobie fizycznej (PZ/PESEL).
- Kto autoryzuje: „Wczytanie wygenerowanego certyfikatu… spowoduje, że wszystkie zautomatyzowane działania będą autoryzowane przez tę osobę (podmiot)."

**(2) Sekrety/stany** — import certyfikatu PEM (Ustawienia → Certyfikaty KSeF): wklejenie `BEGIN CERTIFICATE` + `BEGIN ENCRYPTED PRIVATE KEY` + hasło; „Raz zaimportowany certyfikat będzie mógł służyć do uwierzytelnienia we wszystkich wspólnotach w bazie klienta…" — **jeden certyfikat na całą bazę klienta** (model wielowspólnotowy per podmiot).
**(3)** „Dokumenty elektroniczne pobierane automatycznie (np. z KSeF)"; limitów brak. **(4)** ostrzeżenie fraudowe: „Wspólnoty mieszkaniowe są doskonałym celem wyłudzeń… tak ważne jest kontrolować każdą fakturę" (sekcja 06). **(5)** rozliczenia roczne tak. **(6)** pakiety S/M/L/XL (≤20 lokali: 41,58 zł/mc przy 499 zł/rok; zarządcy od 155 zł netto/mc; zewn. źródło: pakiet M 699 zł/rok 21–60 lokali).

## 6. wOsiedle (wOsiedle Sp. z o.o., Pruszków)

**(1) Podłączenie** — certyfikat + klucz + NIP, krok po kroku (wosiedle.pl/instrukcja/ksef): generacja w Aplikacji Podatnika (nazwa, hasło, plik .key, wniosek „Uwierzytelnienie w KSeF", pobranie .crt); w programie: „Panel Administratora → Konfiguracja → Ksef": „NIP / certyfikat z dysku / klucz i hasło / weryfikujemy – sprawdzamy poprawność".
**(2) Sekrety/stany** — klucz+hasło w panelu, „Weryfikacja KSeF"; szerszych stanów brak.
**(3) Odbiór** — **ręczny, na żądanie, z zakresem dat** (instrukcja/finanse/faktury): „niebieski przycisk Import z KSeF (Certyfikat) → Od/Do → pomarańczowy Wczytaj z KSeF → lista faktur". Plus **import z pliku ZIP** („System samoczynnie rozpakuje archiwum").
**(4) Skrzynka + deduplikacja wprost:** „Dokumenty już wcześniej zaimportowane zostaną automatycznie odznaczone (checkbox) podczas kolejnego wczytania. Zapobiega to podwójnemu zaimportowaniu." Lista z ikonami (kosz, stare księgowanie, „Księgowanie na koszty", PDF, ołówek); **PDF z kodem QR do weryfikacji w KSeF**; podział kosztów drag&drop na kafle z procentami; akceptacja przełącznikiem „ZAAKCEPTOWANA", odwołalna; usuwanie z „Usuń również powiązane koszty".
**(5)** częściowo („proste rozliczenia i raporty", „wczytywanie wyciągów i automatyczne zaksięgowanie"). **(6)** w cenie pakietów 56,90/79,67/113,81 zł netto/30 dni (do 50/100/150 właścicieli).

## 7. Wspólnoty.app (OP-KOM Robert Poźniak, Kętrzyn)

**(1)** nieopisane publicznie. **(2)** brak. **(3) Odbiór — jedyny z jawnym harmonogramem:**
- „Faktury kosztowe program pobiera z KSeF codziennie sam. Rodzaj kosztu i konto podpowiada z wcześniejszych dekretów."
- „Faktury kosztowe wchodzą z KSeF same. Rodzaj kosztu i konto podpowiadają się z kontrahenta i wcześniejszych dekretów, więc drugą fakturę od tego samego dostawcy księgujesz jednym kliknięciem."
**(4)** ekran „Faktury z KSeF" (zrzut na landing) + pulpit „Wymaga uwagi" (zaległości, terminy, rok do zamknięcia). **(5)** tak — osobny moduł: „Rozliczenia roczne — Grupy rozliczeniowe spięte z kontami, dopłata jako korekta przypisu, wynik co do grosza." **(6)** abonament **1,00 zł/aktywny lokal/mies.** (min. 50 zł netto), progi do 0,50 zł/lokal; konto testowe gratis do 31.12.2026.

## 8. iMieszkaniec.pl

Brak KSeF i modułu finansowego — tylko system zgłoszeń/usterek. NIP 6182145858 (Kalisz).

## Werdykt (tabela skrótowa)

| Platforma | Podłączenie | Sekrety | Odbiór | Skrzynka | Rozliczenia roczne | Cena KSeF |
|---|---|---|---|---|---|---|
| Weles3 | ZAW-FA + podpis XML (sekcja C), certyfikat Welesa | klient bez sekretów | per zasób + miesiąc startu; limitów brak | obieg KSeF/GDrive, autouzupełnianie | tak | w cenie |
| myWspolnota | tylko deklaracje | brak opisu | brak opisu | „rejestr" | tak | w cenie |
| OsiedleApp | **brak KSeF** | — | — | — | tak | n/d |
| Mieszczanin | certyfikat wgrywany + poradnik PDF dla WM; start od 1. dnia miesiąca | certyfikat w module | automat (378 989 faktur/paź) | e-obieg + akceptacja zarządu (liczba głosów „za") | tak | wycena indyw. |
| eMieszkaniec | ZAW-FA generowany w systemie → PEM w Ustawienia | 1 certyfikat na bazę klienta | „automatycznie" | kontrola fraudowa | tak | pakietowo |
| wOsiedle | certyfikat+NIP w panelu, weryfikacja | klucz+hasło w panelu | **ręczny** (zakres dat / ZIP) | dedup checkbox, PDF z QR, drag&drop kosztów | częściowo | w cenie (56,90–113,81 zł) |
| Wspólnoty.app | nieopisane | nieopisane | **„codziennie sam"** + podpowiadanie dekretów | ekran + pulpit „Wymaga uwagi" | tak (osobny moduł) | 1 zł/lokal/mies. |
| iMieszkaniec | brak (tylko zgłoszenia) | — | — | — | brak | brak |

## Wzorce do adaptacji (odpowiedzi dla sekcji C/F listy kontrolnej)

1. **Weles3 (F1):** podłączenie = podpisany XML autoryzacji przez osobę z ZAW-FA (sekcja C) — najmniejszy wysiłek klienta; klient nie trzyma sekretów (odpowiednik naszego C2 „sekret u Mestio" vs „uprawnienie nadane Mestio").
2. **eMieszkaniec (C11/D2):** generator ZAW-FA w systemie + jeden certyfikat na bazę zarządcy + instrukcja PDF dla wspólnoty krok po kroku (D2 wzorzec).
3. **wOsiedle (C12/duplikaty):** jawna deduplikacja checkboxem przy re-importcie + import ZIP + ręczny zakres dat jako fallback tryb offline (A15/pomocniczo).
4. **Wspólnoty.app (C7/F3):** codzienny automat + podpowiadanie kont z wcześniejszych dekretów (harmonogram „codziennie" — odpowiedź na F3: częściej niż co 4 h; Weles3/wOsiedle nie podają).
5. **Mieszczanin (C11):** akceptacja faktur przez zarząd z liczbą głosów „za" — wzorzec dla wspólnot z zarządem kolegialnym; auto numer KSeF w tytule przelewu (A10 praktyka).
6. **wOsiedle (A14):** PDF faktury z kodem QR do weryfikacji — odpowiedź „co pokazać w skrzynce".

## Luki i niepewności

- myWspolnota i Wspólnoty.app nie opisują publicznie mechanizmu uwierzytelnienia (certyfikat vs token) — do domknięcia w trialu.
- Żaden vendor poza Mieszczaninem (statystyka) i Wspólnoty.app („codziennie") nie podaje harmonogramu/limitów pobierania.
- Ceny młodych platform sprawdzić ponownie przed rozmową sprzedażową.
