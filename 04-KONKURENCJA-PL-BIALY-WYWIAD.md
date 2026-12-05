# Biały wywiad konkurencji PL — systemy dla zarządców (Weles3 deep-dive + eMieszkaniec, iMieszkaniec, MMSoft, DomConsult/GRANOS)

Data badania: 2026-12-05 · Status: [dostarczone] · Źródła: wszystkie publiczne, linki w sekcji Źródła.

## 1. Weles3 — Weles sp. z o.o. sp. k. (Józefosław k. Warszawy)
**Skala:** 27 lat na rynku, 17 lat online, ~600 000 obsługiwanych lokali, ~15 000 nieruchomości.
**Ekosystem:** program główny Weles3 (naliczenia + księgowość + KSeF), Weles3.pro (zadania/przeglądy/awarie), portal mieszkańca ToMojDom.pl (saldа, płatności Dotpay, głosowania uchwał i ankiet, forum), dedykowana usługa księgowa, windykacja i wsparcie prawne, usługa wyszukiwania zarządcy, portal edukacyjny (wspolnota.edu.pl).

### Cennik (publikowany, netto)
- Licencja dla zarządcy wspólnot: **1,60 zł netto/lokal/miesiąc** (min. billing od 200 lokali; przy większej liczbie niższa stawka)
- Licencja dla wspólnoty: **2,10 zł netto/lokal/miesiąc** (min. od 20 lokali; płatnikiem i właścicielem danych jest wspólnota)
- Opłata instalacyjna: **250–500 zł netto/nieruchomość** jednorazowo
- Weles3.pro (zadania): **4,99 zł netto/nieruchomość/miesiąc**, pierwsze 3 miesiące bezpłatne, wypowiedzenie w każdej chwili
- SMS: 0,15 zł netto/szt.; usługa księgowa: 199 / 399 / 999 zł netto/m-c wg zakresu (podstawowy/rozszerzony/pełny)
- W cenie: bez limitu stanowisk, dostęp online dla mieszkańców, wsparcie mailowe, aktualizacje, szkolenie wdrożeniowe
- Waloryzacja: zmiana opłat wg skumulowanego wskaźnika inflacji GUS, maks. raz na 12 miesięcy

### Dokumenty publiczne
- Regulamin korzystania z Systemu Weles3 (wersja 2020-12-16, Google Docs, link z ToMojDom.pl)
- Polityka ochrony danych osobowych i prywatności (weles3.pl/polityka.html)
- Dedykowany serwis RODO: rodo.e-adm.pl (umowa Weles–zarządca, umowa zarządca–nieruchomość, retencja, ewidencja, ulotki RODO dla właścicieli)
- **Szablon umowy Weles3 dla zarządcy (PDF)** i **Szablon umowy powierzenia danych RODO (PDF, art. 28 RODO)** — publikowane wprost na stronie cennika
- Dokumentacja użytkownika: doc.weles3.pl oraz doc.tomojdom.pl

### Klauzule kluczowe (regulamin + umowa)
- **Brak jawnej klauzuli zakazu skanowania/scrapingu/automatycznego pobierania danych.** Najbliższe ograniczenie: umowa §3.1 — „korzystać z programu jedynie poprzez stronę internetową programu wskazaną przez usługodawcę, oraz inne narzędzia, które zostały dostarczone lub zaakceptowane przez usługodawcę" (de facto wyklucza nieautoryzowane automatyzacje)
- Zakaz umieszczania treści naruszających prawo; Klient ma dostęp tylko do „własnego Zasobu Klienta"
- WELES deklaruje: brak profilowania Klientów; prawo zmiany funkcjonalności bez informowania (zakres nie mniejszy niż w umowie); reklamacje 14 dni; prawo polskie
- Umowa główna: backup co najmniej raz dziennie, **backupy przechowywane max 3 miesiące**; blokada dostępu zarządcy przy zaległościach > 2× miesięczny abonament (bez powiadomienia); osobna umowa powierzenia RODO — jej brak zwalnia usługodawcę ze zobowiązań
- Powierzenie RODO: art. 28 (dawniej 31) — powierzającym może być zarządca LUB wspólnota (wariant licencji dla wspólnoty)

## 2. eMieszkaniec — Centrum Usług Rynku Nieruchomości sp. z o.o. (Olsztyn)
**Funkcje:** ewidencja zasobów, księgowość wspólnot, rozliczanie mediów, zebrania i uchwały, sprawozdawczość, archiwum dokumentów, e-kartoteka mieszkańca, komunikacja; osobny PanelMieszkanca.pl.

### Cennik (netto + VAT 23%)
- Pakiety Wspólnota S/M/L/XL: do 20 lokali — **41,58 zł/m-c przy płatności 499 zł/rok**; indywidualna baza, 10 GB dokumentów, 5 kont
- Program + obsługa księgowa (Komfort/Plus): **od 200 zł/m-c**, bez limitu dokumentów i kont
- „Od 155 zł netto/m-c" za bazę; **ciekawy model: płatne otwieranie kolejnych miesięcy rozliczeniowych**

### Dokumenty
- Regulamin serwisu, polityka prywatności, pliki do pobrania (instrukcje PDF 04.2024)
- **Uwaga: polityka prywatności przestarzała** — powołuje ustawę z 1997 r. (sprzed RODO); brak publicznej umowy powierzenia

### Klauzule
- **Brak zakazu scrapingu wprost.** Zawieszenie/rozwiązanie umowy przy: „działaniach zmierzających do naruszenia bezpieczeństwa danych" lub „nieuprawnionej próbie dostępu"; działaniu na szkodę Operatora; nieprawdziwych danych
- Nieopłacenie → zawieszenie do 3 mies. → rozwiązanie; wypowiedzenie 1 miesiąc; prawa autorskie do Serwisu po stronie Operatora; max 200 subkont

## 3. iMieszkaniec.pl — iMieszkaniec.pl sp. z o.o.
- Model instancjowy: regulamin+RODO w jednym PDF (8 str.), **wariant „per Operator"** — Administrator danych to spółdzielnia/wspólnota/zarządca; iMieszkaniec.pl = **podmiot przetwarzający**, osobno Hostingodawca
- Zakres: komunikacja, zgłoszenia/awarie, głosowania, odczyty liczników
- **Brak zakazu skanowania wprost**; cennik B2B na wycenę; regulamin serwowany per subdomena operatora (np. rsmbawelna.imieszkaniec.pl/assets/documents/regulamin.pdf)

## 4. MMSoft — Program Lokale + LokaleNet (Kraków)
- ~1000 firm, LokaleNet: 160 000 mieszkańców; desktop (Lokale 3.0, MS SQL) + usługi online
### Cennik 2026 (netto; obowiązuje 01.01–31.12.2026)
- **Licencja bezterminowa jednorazowa** wg liczby obiektów rozliczeniowych i stanowisk: 1 180 zł (≤25 obiektów, 1 st.) → 36 990 zł (2001–5000, 5 st.); >5000 wycena
- Wdrożenie/szkolenie: 180 zł/roboczogodzina; konsultacje zdalne 180 zł/r-g (min. 45 zł = 15 min); potem abonament serwisowy
- **LokaleNet: 84 zł netto/m-c (1–100 punktów) → 1 270 zł/m-c (4001–5000)**; LokaleSMS i hosting osobno
- Dokumentacja użytkownika **tylko na żądanie mailowe**

## 5. DomConsult (Poznań) — Granit / Granos / e-granit → GRANOS
- 25 lat; klienci głównie spółdzielnie i komunalne PKM/TBS (silna pozycja przetargowa)
- **GRANOS (2025/26): ERP + GRANOS Computer (warstwa AI) + obieg faktur przychodzących + DMS + portal najemcy + portal zleceń dla wykonawców**; centra danych UE; hasło: **„AI przygotowuje, człowiek zatwierdza — nic nie dzieje się bez pytania"**
- Cennik: brak publicznego; brak publicznych regulaminów/wzorów umów; polityka prywatności na granos-software.pl
- e-granit hostuje portale operatorów komunalnych — polityki prywatności z podziałem ról (operator = administrator, DomConsult = hostingodawca)

## Synteza — wnioski dla Mestio
1. **Cennik:** punkt odniesienia rynkowy **1,60–2,10 zł netto/lokal/m-c** (Weles3); pakiety wspólnot od ~42 zł/m-c (≤20 lokali); MMSoft = jednorazowa licencja + serwis; DomConsult = wycena indywidualna.
2. **Anti-scraping:** **żaden z badanych nie ma wprost zakazu skanowania/scrapowania** w publicznym regulaminie. Najbliższe odpowiedniki: Weles3 §3.1 (użytek wyłącznie przez wskazaną stronę/zaakceptowane narzędzia), eMieszkaniec („nieuprawniona próba dostępu"). Ryzyko regulaminowe automatyzacji: niskie–średnie; portale operatorów mogą mieć własne regulaminy — sprawdzać per klient.
3. **Benchmark zaufania B2B (do przejęcia):** Weles3 publikuje wzór umowy głównej, wzór umowy powierzenia RODO, serwis edukacyjny RODO z ulotkami, dokumentację online — konkurencja tego zwykle nie pokazuje.
4. **Luki do wyróżnienia:** przestarzałe polityki prywatności (eMieszkaniec — sprzed RODO), brak umów powierzenia online (poza Weles3), ukryta dokumentacja (MMSoft), retencja backupów tylko 3 mies. (Weles3) → Mestio: akt RODO, umowa powierzenia art. 31 online, dłuższa retencja, publiczna dokumentacja, AI „człowiek zatwierdza" z weryfikowalnym audytem (GRANOS już gra tym hasłem — potrzebny mocniejszy wariant).
5. **Wzorce funkcjonalne do sparring:** naliczenia+księgowość+KSeF (Weles3); rozliczanie mediów+e-kartoteka+głosowania (eMieszkaniec); odczyty liczników w aplikacji (iMieszkaniec); ewidencja uchwał/korespondencji (MMSoft); AI przy fakturach i pytaniach o dane (GRANOS).

## Źródła (data dostępu 2026-12-05)

1. https://weles3.pl/ · https://weles3.pl/cennik/ · https://weles3.pl/polityka.html
2. https://rodo.e-adm.pl/ · https://doc.weles3.pl/ · https://tomojdom.pl/
3. https://weles3.pl/doc/Weles3UmowaSzablon.pdf · https://weles3.pl/doc/Weles3UmowaRODOSzablon.pdf
4. https://emieszkaniec.pl/cennik/ · https://emieszkaniec.pl/regulamin-serwisu/ · https://emieszkaniec.pl/polityka-prywatnosci-2/ · https://emieszkaniec.pl/pliki-do-pobrania/
5. https://rsmbawelna.imieszkaniec.pl/assets/documents/regulamin.pdf
6. https://mmsoft.com.pl/cennik/program-lokale/ · https://mmsoft.com.pl/cennik/usluga-lokalenet/ · https://mmsoft.com.pl/do-pobrania/
7. https://granos.ai/pl/ · https://granit-software.pl/

## Metoda aktualizacji bazy

- Ten plik = migawka 2026-12-05; kolejne badania dopisuj jako nowe pliki `BIALY-WYWIAD-PL-<data>.md`, nie nadpisuj.
- Przy każdej zmianie cennika/regulaminu konkurencji: zapisz surowo (link + liczba + data), potem wniosek — wg zasady „dane surowe → wnioski".
