# PROTOKÓŁ: weryfikacja założeń migracji danych z Weles3 (masz dostęp produkcyjny jako użytkownik) — dla Perplexity

Data: 2026-12-05 · Do wklejenia w Perplexity (Deep Research) · Kontekst: badanie białe z 05.12 (`BIALY-WYWIAD-PL-2026-12-05.md`) — Weles3 publikuje cennik, szablony umów (główną i powierzenia art. 28), dokumentację online (doc.weles3.pl), portal ToMojDom.pl; regulamin z 2020-12-16; **brak wprost zakazu scrapingu**, ale umowa §3.1: „korzystać z programu jedynie poprzez stronę internetową programu wskazaną przez usługodawcę, oraz inne narzędzia, które zostały dostarczone lub zaakceptowane przez usługodawcę".

## 0. Twoja rola

Jesteś niezależnym doradcą prawniczo-technicznym. Oceniasz PROTOKÓŁ ODPOWIEDZIALNEJ WERYFIKACJI poniżej: czy każdy krok jest zgodny z umową Weles3, RODO i dobrą praktyką — i jak go poprawić. Nie oceniasz „czy da się oskryptować"; oceniasz legalność, minimalizację i dowody.

## 1. Nasze założenia (do zweryfikowania przez ciebie, punkt po punkcie)

- **A1.** Brak zakazu scrapingu w regulaminie ≠ pozwolenie; ale §3.1 otwiera legalną ścieżkę: narzędzia „dostarczone lub zaakceptowane przez usługodawcę" → **prośba do Weles o akceptację naszego narzędzia eksportowego** zamienia szarą strefę w zgodę.
- **A2.** Dane wspólnoty w Weles3 należą do wspólnoty (wariant licencji „dla wspólnoty": płatnikiem i właścicielem danych jest wspólnota) → **upoważnienie od wspólnoty/zarządcy** (właściciela ADO) + umowa powierzenia art. 28 (Weles publikuje swój szablon — można go użyć jako wzorca dla nas) daje podstawę do przeniesienia zbioru.
- **A3.** Z konta użytkownika (nie administratora) dostępne są funkcje eksportu (CSV/XLSX/PDF) i widać w DevTools realne żądania API → migracja może iść **funkcjami systemu**, bez automatyzacji omijającej interfejs.
- **A4.** Weryfikacja zakresu robiona **ręcznie i małym wolumenem** (opis funkcji, formatów, listy dokumentów dostępnych w UI), nie masowym pobieraniem — do czasu akceptacji narzędzia (A1).
- **A5.** Po weryfikacji: formalna ścieżka migracji = umowa powierzenia między wspólnotą a Mestio + (opcjonalnie) akceptacja narzędzia przez Weles; hasła nie przenosimy, zgody marketingowe nie przenoszą się, sald nie przetwarzamy „na zapas".

## 2. Protokół weryfikacji na koncie produkcyjnym (co konkretnie sprawdzić)

Tylko **read-only, tylko własny Zasob Klienta** (regulamin: „Klient ma dostęp tylko do własnego Zasobu Klienta"), tylko funkcje dostępne w UI:

1. **Inwentaryzacja eksportu:** spisz w UI każde menu „eksport/wydruk/kopia" (zlecenia, rozrachunki, dokumenty, zestawienia) — nazwa, format, zakres dat, czy eksport zawiera dane osobowe czy zanonimizowane.
2. **Format i kompletność:** pobierz 1 przykładowy eksport per typ (najmniejszy możliwy zakres); zanotuj: kolumny, kodowanie, separatory, czy są idyentyfikatory (lokal, kontrahent, KSeF), czy dokumenty/scany są w eksportach czy tylko w UI.
3. **Mapowanie:** które pozycje pokrywają nasze wymagania migracji (rozrachunki, faktury, dokumenty, e-kartoteka mieszkańców) i czego **brakuje** — lista luk.
4. **Ślady techniczne (biernie):** w DevTools zanotuj kształt żądań, które robi system przy eksporcie (endpointy, format odpowiedzi) — TYLKO to, co system robi sam; nie wywołuj ręcznie endpointów spoza UI i nie automatyzuj.
5. **Dowody:** każdy krok zanotuj (data, ekran, plik, rozmiar); żadnych sekretów w notatkach; pliki z danymi osobowymi nie wychodzą z naszej infrastruktury.
6. **Czego NIE robić:** nie pobierać danych innych wspólnot/operatorów, nie skryptować logowania, nie omijać limitów/ról, nie robić kopii „na zapas" poza minimalnym zakresem potrzebnym do decyzji, nie używać danych testowo w innych systemach przed umową powierzenia.

## 3. Pytania do Perplexity (rozstrzygalne)

1. Czy A1–A5 poprawnie oddzielają legalne od ryzykownego? Wskaż błędy w rozumowaniu (cytuj § umowy/regulaminu z linku źródłowego, który podamy w części źródłowej).
2. Czy upoważnienie od wspólnoty (ADO) wystarcza do przeniesienia dokumentacji księgowej i rozrachunków, czy potrzebna jest też zgoda/akceptacja Weles (procesora poprzedniego)? RODO art. 28 + wytyczne WP242/EDPB — cytuj.
3. Czy „zaakceptowanie narzędzia" przez usługodawcę (A1) jest standardem rynkowym? Jak sformułować prośbę do Weles (szkic pisma 5 zdań), żeby nie wywołać blokady konta?
4. Jak formalnie udokumentować „weryfikację zakresu" (protokół krok po kroku), żeby była dowodem staranności, a nie naruszenia — wzór protokołu?
5. Czego per RODO NIE wolno migrować bez odrębnych podstaw (hasła, zgody marketingowe, dane wrażliwe) i jak to wyciąć już na etapie eksportu?
6. Ryzyka restrykcji Weles (blokada konta przy zaległościach >2× abonamentu — z szablonu umowy) na czas migracji: jak zaplanować przejście, żeby nie stracić dostępu w połowie migracji?
7. Zaproponuj kolejność migracji (rozrachunki → dokumenty → mieszkańcy → archiwa) z punktami kontrolnymi i Definition of Done.

## 4. Wymagany format odpowiedzi

1. Werdykt: protokół OK / do poprawy (co dokładnie).
2. Tabela: krok protokołu → legalny? → podstawa (cytat + link) → ryzyko → mitygacja.
3. Szkic pisma do Weles (5 zdań, po polsku).
4. Szkic protokołu weryfikacji jako dokument do podpisu przez wspólnotę.
5. Lista tego, czego nie potwierdziłeś — wprost.

## 5. Czego NIE zakładać

- Nie zakładaj, że „brak zakazu = wolno wszystko"; oceniaj per klauzula umowy.
- Nie zakładaj, że wspólnota może kazać Weles wydawać dane bez podstawy z umowy powierzenia — sprawdź role (ADO vs procesor).
- Nie proponuj masowej automatyzacji przed akceptacją narzędzia przez Weles; minimalizacja i dowody przed skalą.
- Nie cytuj naszych wcześniejszych streszczeń jako źródła — otwórz regulamin/szablony Weles pod linkami poniżej.

## 6. Źródła (badanie 05.12.2026)

- Cennik + szablony umów: https://weles3.pl/cennik/ · https://weles3.pl/doc/Weles3UmowaSzablon.pdf · https://weles3.pl/doc/Weles3UmowaRODOSzablon.pdf
- Regulamin (2020-12-16, Google Docs — link z https://tomojdom.pl/), polityka: https://weles3.pl/polityka.html
- Serwis RODO: https://rodo.e-adm.pl/ · Dokumentacja: https://doc.weles3.pl/ · https://doc.tomojdom.pl/

## 7. Czego w pliku nie ma

Poświadczeń, danych konta, nazw wspólnot, ekranów z danymi osobowymi. Wyniki weryfikacji trafiają do naszego vaulta jako surowe dane (link + liczba + data), wnioski dopiero potem.
