# MASTER BRIEF: Jak zbudować Mestio (dla Perplexity — wklej ten plik + części 1–2 migracji)

Data: 2026-12-05 · Autor: Hermes Agent (Hermes), badanie: agent-Hermes + 2 subagenty · Zasada: to **punkt wyjścia z linkami**, nie prawda objawiona — wszystko weryfikuj samodzielnie w źródłach pierwotnych.

## 0. Twoja rola

Jesteś niezależnym architektem produktu, analitykiem rynku i doradcą bezpieczeństwa dla polskiego SaaS. Masz wyjść **poza** materiał poniżej: sprawdzić linki, znaleźć to, czego brakuje, i zaproponować decyzje. Oddzielaj FAKTY (z linkiem) od WNIOSKÓW i REKOMENDACJI.

## 1. Kontekst zamrożony (nie proponuj alternatyw)

- **Mestio** = polski SaaS dla zarządców nieruchomości i wspólnot mieszkaniowych: portal mieszkańca, dokumenty i komunikacja, zgłoszenia usterek, głosowania uchwał, rozliczenia/integracje (KSeF, OCR, importy bankowe), rynek wykonawców (Mestio Remonty — model 1% od umowy płacony OBU stronom).
- **Stack:** Supabase (Postgres + RLS), Vercel (Next.js/PWA), UI dwupanelowy (mieszkaniec / zarządca) — wygląd zatwierdzony mockiem, nie przeprojektowuj.
- **Kolejka AI→człowiek:** AI proponuje, uprawniony zatwierdza; ryzykowne działania nigdy nie wykonują się automatycznie (audytowalne).
- **AI na własnej infrastrukturze:** model lokalny na VPS (Ollama) + agenty (Hermes, Herdr) na tym VPS. **Dane finansowe i osobowe NIE wychodzą do chmury publicznej.**
- **Jurysdykcja:** Polska (RODO, ustawa o własności lokali, KSeF). Klienci: firmy zarządzające wieloma wspólnotami + wspólnoty samozarządzające (segment TBS/lokatorzy socjalni też w zasięgu).
- **Pricing:** flat dla samozarządzających, abonament per lokal dla zarządców; nie proponuj planów płatnych bez porównania z opcją darmową.

**Glosariusz:** ADO = administrator danych osobowych; umowa powierzenia = art. 28 RODO (dawny art. 31); e-BOK = elektroniczne biuro obsługowe usługodawcy (energia/woda/gaz); KSeF = Krajowy System e-Faktur; UWL = ustawa o własności lokali; HITL = human-in-the-loop; „most daleki" = przenoszenie mechanizmu z obcej domeny do nas.

## 2. Punkt wyjścia: konkurencja PL (badanie 05.12.2026, linki w części źródłowej)

| System | Cena (netto, publikowana) | Co ma | Słabości, które widzimy |
|---|---|---|---|
| **Weles3** (27 lat, ~600 tys. lokali) | **1,60 zł/lokal/m-c** (zarządca, min. 200 lokali) lub **2,10 zł/lokal/m-c** (wspólnota, min. 20); instalacja 250–500 zł/nieruchomość; Weles3.pro 4,99 zł; backupy tylko **3 miesiące** | naliczenia+księgowość+KSeF, zadania/przeglądy, portal ToMojDom.pl (Dotpay, głosowania), **publikuje wzór umowy + umowę powierzenia RODO + serwis rodo.e-adm.pl** | portal podstawowy; brak AI; regulamin z 2020 |
| **eMieszkaniec** (Olsztyn) | pakiet ≤20 lokali: **41,58 zł/m-c** (499 zł/rok); +księgowość od 200 zł/m-c | rozliczenia, e-kartoteka, głosowania, PanelMieszkanca.pl | **polityka prywatności sprzed RODO** (ustawa 1997); płatne otwieranie miesięcy rozliczeniowych |
| **iMieszkaniec.pl** | B2B na wycenę | komunikacja, zgłoszenia, głosowania, odczyty liczników | regulamin per-operator; mało publicznych dokumentów |
| **MMSoft Lokale** (Kraków, 160 tys. mieszkańców w LokaleNet) | licencja bezterminowa **1 180–36 990 zł** + LokaleNet **84–1 270 zł/m-c** | desktop + kartoteka online, SMS | dokumentacja tylko na żądanie mailowe; desktop-first |
| **DomConsult GRANOS** (25 lat, spółdzielnie) | wycena indywidualna | **GRANOS Computer (AI): obieg faktur, DMS, portal najemcy, portal zleceń** | hasło „AI przygotowuje, człowiek zatwierdza" — my musimy mieć **mocniejszy, weryfikowalny** wariant (audyt, logi, progi) |

**Znalezisko dla metody migracji:** żaden z badanych **nie ma wprost zakazu scrapingu/automatycznego pobierania** w publicznym regulaminie. Najbliższe ograniczenia: Weles3 §3.1 („korzystać… jedynie poprzez stronę wskazaną przez usługodawcę i zaakceptowane narzędzia"), eMieszkaniec („nieuprawniona próba dostępu"). Ryzyko: niskie–średnie, ale portale operatorów mogą mieć własne regulaminy — sprawdzać per klient przed każdym wdrożeniem.

## 3. Punkt wyjścia: konkurencja światowa (badanie 05.12.2026, pełna wersja z linkami = CZĘŚĆ 3)

Ceny (USD, publikowane): AppFolio $1.49–5.00/jedn./mies. (min 50 jedn.); Buildium $62–400/mies. flat; Proprietio $29–1 699 flat (do 1 000 jedn.); DoorLoop $2.50/jedn. + min $199/mies.; RentRedi $144/rok bez limitu; Yardi Breeze $1–2/jedn. + min $100–400; **Vantaca, CINC, Entrata — bez publicznego cennika** (Entrata z S-1: $209/jednostkę/rok łącznie).

- **AI w marketingu:** AppFolio Realm-X (+35% showings, 55% więcej leadów after-hours), Buildium Lumina, Vantaca HOAi $0.54/door, CINC Cephai (>1 mln faktur 2026), Entrata Pro/ELI, Yardi Chat IQ/Virtuoso, DoorLoop agenci, RentRedi AI Accounting.
- **Bezpieczeństwo:** Yardi poziom korporacyjny (SOC 2 rocznie, CSA STAR L2, FIPS 140-2); Vantaca SOC 2 Type II + **osobna baza per klient „no comingling"**; Proprietio **SOC 2 nieukończone (audyt 2027)** + izolacja per organizationId; RentRedi PCI L1; **Entrata — rozbieżność w źródłach** (badge'y vs brak publicznego dowodu — zweryfikuj).
- **Mobile:** wszyscy mają natywne appki; **żaden nie promuje PWA**.
- **On-device AI:** Apple Foundation Models (~3B, iOS 26, inference darmowe, offline, dane nie opuszczają urządzenia) i Gemini Nano/ML Kit Agentic API (Developer Preview, Android 14+, lista urządzeń) — **oba tylko natywnie; PWA ich nie dostanie**. Żaden z 9 konkurentów nie ma on-device AI w aplikacji = otwarta nisza, warunkowana aplikacją natywną.
- **MCP — prostowanie mitu:** statystyka „78% enterprise w produkcji" **nie ma źródła pierwotnego** (Digital Applied ją wycofało; 78% w raporcie Stacklok to geografia respondentów). Rzeczywiste, cytowalne: **41% w produkcji / 45% software** (Stacklok „State of MCP in Software 2026", ankieta XII 2025, n=300; security = blocker nr 1, 64%); 47 267 serwerów w rejestrze (21.10.2026); 231,9 mln pobrań npm/mies. (IX 2026). W property management: tylko AppFolio (Realm-X Connector for Claude) i Proprietio (connector Claude/ChatGPT) mają MCP-connectors.

## 4. Bezpieczeństwo i izolacja AI (nasze wymagania — oceń i uzupełnij)

- **Klasyfikacja danych:** (A) finansowe i osobowe (umowy, rozrachunki, PESEL, adresy) → **tylko nasza infrastruktura** (Supabase z RLS + model lokalny na VPS); (B) treści ogólne (opisy usterek, dokumentacja publiczna) → mogą przejść przez zewnętrzny model, jeśli nie zawierają klasy A.
- **Architektura:** Ollama na VPS + agenty Hermes/Herdr z uprawnieniami minimalnymi; wszystkie akcje AI wpisują się do kolejki „do zatwierdzenia" z logiem who/when/what; przeterminowane zgłoszenia SLA = eskalacja, nie auto-wykonanie.
- **Zdjęcia mieszkańców:** autoblur twarzy/tablic + usunięcie EXIF/GPS **lokalnie** na VPS (nie Cloud Vision) — wzorzec z repo neighbourhood-watch (MIT).
- **Benchmark do ogarnięcia:** Vantaca „osobna baza per klient" i Proprietio „izolacja per organizationId" — zaproponuj, jak to zrobić w Supabase (RLS per tenant + osobne schematy? co audytowalne?) i czy SOC 2 / ISO 27001 dla Mestio ma sens w pierwszym roku (koszt vs sprzedaż).

## 5. Metoda migracji danych (pełna wersja prawna = CZĘŚĆ 1, wzory = CZĘŚĆ 2)

- **Ścieżka główna (zgodna z prawem):** wspólnota/zarządca jako właściciel dokumentacji i ADO; Mestio = procesor (art. 28); przeniesienie zbioru od poprzedniego operatora na podstawie umowy powierzenia między nimi — NIE art. 20 RODO (nie obejmuje rozrachunków). Retencje: świadczenia okresowe 3 lata (KPC art. 118), księgi 5 lat (UoR art. 94). Salda nie przetwarzamy „na zapas" (wytyczne UODO/NSA 2025); hasła i zgody marketingowe nie przenoszą się.
- **Ścieżka agenta z loginem klienta (e-BOK, systemy poprzedniego dostawcy):** agent działa z poświadczeniami przekazanymi przez klienta do jego własnych kont; brak zakazów wprost w regulaminach badanych systemów; ryzyka do rozstrzygnięcia przez Perplexity: warunki per portal (Weles3 §3.1), RODO (procesor vs ADO przy takim pobieraniu), forensics (dowody pobrania: co, kiedy, źródło), bezpieczeństwo haseł (vault, nie plaintext), rotacja po migracji.
- **Formaty:** MT940/CSV z banków, eksporty XLSX, OCR skanów + KSeF (harmonogram obowiązków 2026 — zweryfikuj aktualny).

## 6. Dokumenty (szkice v0.1 — do przeglądu kancelarii, nie do podpisu)

W CZĘŚCI 2 masz pełne szkice: klauzula informacyjna art. 13 (tabela celów/podstaw/okresów), umowa powierzenia art. 28 (zwrot+zniszczenie, subprzetwarzający, audyt, SLA incydentu 24 h), regulamin portalu (uśudza art. 8, reklamacje 14 dni). **Przewaga na rynku:** tylko Weles3 publikuje wzory online — Mestio publikuje „RODO w otwartej karcie" jako standard sprzedażowy.

## 7. Most daleki — silnik przewag (metoda + wyzwania dla Perplexity)

**Metoda (codzienny pipeline):** codziennie skanujemy obce domeny (GitHub, raporty branżowe) → kartuję mechanizm (nie kod!) → mapuję na moduł Mestio → każdy pomysł ma **prog pomiaru** (np. „10 sesji/tydzień → budujemy; poniżej — backlog"). Licencja decyduje: MIT/CC0 = wolno wziąć kod; brak licencji = tylko wzorzec opisany słowami.

**Mosty już przechwycone (05.12):** DCAL — wiarygodność pojedynczej predykcji (CL≥0.80 + AL≥0.75 → automat, poniżej człowiek) prosto w naszą kolejkę AI→człowiek; kalkulator ubytku zbrojenia (CC0) jako lead magnet; RatSignal — leady z otwartych danych publicznych (protekt.gov.pl, kary URE) z progiem „2/5 wykonawców pyta o cenę"; neighbourhood-watch — weryfikacja mieszkańca GPS + autoblur + moderacja PII.

**Wyzwanie:** zaproponuj 5 kolejnych „mostów" z domen NIE-informatycznych (energetyka, ubezpieczenia, medycyna, logistyka) dających Mestio funkcję, której konkurencja PL nie ma, z mierzalnym progiem pomiaru.

## 8. Pytania dla Perplexity (rozstrzygalne; odpowiadaj z linkami)

**A. Produkt i rynek PL:**
1. Rozbij segment PL: zarządca z 500+ lokali vs wspólnota samozarządzająca (20–60 lokali) — czego każdy realnie kupuje i za ile (sprawdź cenniki Weles3, eMieszkaniec, myWspolnota, OsiedleApp — 249/449 zł/mies. — zweryfikuj aktualność)?
2. E-doręczenia (art. 32 UWL) i głosowania ważone udziałem z KW — status prawny i implementacja: co MUSI być w kodzie (cytuj ELI)?
3. Które 3 luki PL (e-doręczenia, wagi KW, QR-bez-logowania, sandbox demo, offline PWA) mają najsilniejszy dowód popytu, a nie tylko brak u konkurencji?

**B. Pricing:**
4. Zaproponuj tabelę cen Mestio v1 (PLN netto): flat dla wspólnot i per lokal dla zarządców — porównaj z Weles3 (1,60–2,10) i eMieszkaniec (41,58 zł ≤20 lokali); uwzględnij koszt Twojej infrastruktury na klienta i marżę na AI (lokalne AI = koszt stały, skaluje się słabo).

**C. AI:**
5. Które 3 funkcje AI dają największą oszczędność czasu zarządcy w PL (triage usterek, Q&A z dokumentów wspólnoty, ekstrakcja faktur KSeF) — każda z metryką sukcesu i progiem „AI vs człowiek"?
6. Jak zrobić **audytowalne** AI (GRANOS gra hasłem, my chcemy mocniej): log decyzji, wersja modelu, podgląd „dlaczego", odwołanie do człowieka — schemat + co pokazać klienciowi?

**D. Bezpieczeństwo:**
7. Czy SOC 2 / ISO 27001 ma sens dla Mestio w 12 miesięcy (koszt certyfikacji w PL vs wpływ na winy B2B)? Alternatywa: „publiczna karta zaufania" (documented controls) — porównaj.
8. Izolacja tenantów w Supabase: RLS per organizationId vs osobne schematy/bazy — rekomendacja z uzasadnieniem testowym (testy RLS jako DoD).

**E. Migracja:**
9. Oceń ścieżkę agenta z loginem klienta (e-BOK/system poprzedniego dostawcy): ryzyka prawne (regulaminy per portal, RODO), ryzyka operacyjne (zmiany UI łamią crawler), i alternatywy (eksport CSV przez zarządcę, API, MT940). Który wariant jako domyślny w MVP i jak dokumentować legalność każdego pobrania?
10. Retencja danych po migracji: co usuwamy po zakończeniu umowy powierzenia (zwrot vs zniszczenie) — konkretny harmonogram.

**F. Roadmap:**
11. Plan 90 dni Mestio v1: uszereguj (portale, zgłoszenia+geo+zdjęcia z blurem, głosowania z wagami KW, e-doręczenia, migracja CSV/MT940, kolejka AI→człowiek z DCAL) wg wpływu/kosztu/ryzyka — tabela z zależnościami i Definition of Done per moduł.

## 9. Wymagany format odpowiedzi

1. Werdykt główny (5 zdań): co robimy najpierw i czemu.
2. Tabela decyzji: element → brać/nie/przerobić → plik/moduł → uzasadnienie z linkiem.
3. Każda liczba: link + data dostępu + jednostka; FAKT vs WNIOSKOWANIE vs REKOMENDACJA jawnie oznaczone.
4. Ryzyka prawne osobno (RODO/UWL/KSeF) z cytatem aktu (ELI), nie streszczenie bloga.
5. 5 pierwszych kroków ≤ 4 h każdy + Definition of Done per moduł (migracja SQL, testy RLS, test podwójnego uruchomienia, dane wzorcowe fikcyjne).
6. Bibliografia z datami; czego nie potwierdziłeś — napisz wprost (jak przy mitach MCP wyżej).

## 10. Czego NIE zakładać

- Nie cytuj „78% MCP" ani „92% frameworków" — nie mają źródeł (rzeczywiste: 41%/45% wg Stacklok).
- Nie proponuj chmury publicznej do danych klasy A (finanse/osobowe) ani Cloud Vision do zdjęć mieszkańców.
- Nie proponuj blockchaina, mikrousług „na 10 mln", ani płatnych vendorów bez porównania z darmową alternatywą.
- Nie zmyślaj API rejestrów publicznych (protekt.gov.pl, policja, URE) — sprawdź albo oznacz HIPOTEZA.
- Nie przeprojektowuj zatwierdzonego UI; nie proponuj automatycznej wysyłki przelewów/pism bez zatwierdzenia człowieka.
- Nie traktuj naszej tabeli konkurencji jako aktualnej w dniu Twojej odpowiedzi — otwórz cenniki ponownie.

## 11. Czego w plikach nie ma + spis części

Kod aplikacji, dane klientów, sekrety, mockupy. Części do wklejenia razem z tym plikiem:
- **CZĘŚĆ 1** — metoda migracji danych + 23 pytania (md5 f635f0d40ea6afeca7a1c5d75b5600ce)
- **CZĘŚĆ 2** — wzory dokumentów v0.1: klauzula 13, umowa powierzenia 28, regulamin (md5 fdd65a42cf81e28edc8eefd8e15192e8)
- Pełne badania (u nas w vaulcie, źródła szczegółowe): `Baza-Konkurencja/BIALY-WYWIAD-PL-2026-12-05.md`, `Baza-Konkurencja/KONKURENCJA-SWIAT-ONDEVICE-AI-MCP-2026-12-05.md`
