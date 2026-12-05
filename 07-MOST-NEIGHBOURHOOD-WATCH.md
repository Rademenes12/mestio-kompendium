# BRIEF: Yassinelaadraoui/neighbourhood-watch → implementacja wzorców w Mestio (dla Perplexity)

Data: 2026-12-05 · Cel: Perplexity (Deep Research, wklej plik do czatu) · Język odpowiedzi: polski

## 0. Twoja rola

Jesteś niezależnym architektem produktu + inżynierem implementacji. Masz rozbić obce repo (MVP aplikacji osiedlowej) na **dane do implementacji w Mestio**: model danych, reguły bezpieczeństwa, przepływy, i przygotować plan adaptacji pod NASZ stack. Nie oceniasz „czy repo jest ładne" — wyciągasz mechanizmy i liczby, mapujesz na nasze tabele/procesy, wskazujesz ryzyka prawne (RODO) i techniczne.

## 1. Kontekst Mestio (zamrożone decyzje — NIE proponuj alternatyw)

- **Produkt:** polski SaaS dla zarządców nieruchomości i wspólnot mieszkaniowych. Portal mieszkańca (ogłoszenia, dokumenty, komunikacja), zgłoszenia usterek, głosowania uchwał, rozliczenia/integracje księgowe, rynek wykonawców (Mestio Remonty, model 1% od umowy OBU stron).
- **Stack:** Supabase (Postgres + RLS) · Vercel (Next.js/PWA) · kolejka **AI→człowiek** (AI proponuje, uprawniony zatwierdza — ryzykowne działania nigdy nie idą automatycznie).
- **UI:** dwupanelowy (mieszkaniec / zarządca), jasny, premium — zatwierdzony wyglądem mockiem, nie przeprojektowuj.
- **Jurysdykcja:** Polska (RODO, UWL, KSeF). Klienci: firmy zarządzające wieloma wspólnotami + samozarządzające wspólnoty.
- **PWA first**, aplikacja mobilna docelowo (Expo rozważane osobno).
- **AI:** model lokalny na własnym VPS (Ollama/agenci Hermes/Herdr), dane finansowe i osobowe NIE idą do chmury publicznej.
- **Ceny/modele biznesowe:** flat pricing dla samozarządzających, abonament dla zarządców — ale nie proponuj planów płatnych bez uzasadnienia kosztu.

## 2. Repo: fakty zmierzone (z naszej kopii 1:1, nie z karty GitHub)

| Pole | Wartość |
|---|---|
| Repo | Yassinelaadraoui/neighbourhood-watch (main, commit 4a8c41c) |
| Utworzone / push | 2026-12-05 04:55 / 05:01 UTC — **repo ma kilka godzin** |
| Licencja | **MIT** — zweryfikowana z treści pliku LICENSE (1 106 B; copyright „650 Industries, Inc. (aka Expo)" = szablon Expo, licencja nadal MIT) |
| Język / rozmiar | TypeScript · tar.gz 1 220 715 B (≈1,2 MB) |
| Stack repo | Expo SDK ~58 (React Native, Expo Router), Firebase: Auth + Firestore + Storage + Cloud Functions (v15 tools), Google Maps, Cloud Vision API, Vitest + firebase rules-unit-testing (testy reguł na emulatorze!) |
| Status | MVP kompletne w zakresie v1; **0★, brak użytkowników produkcyjnych — oceniamy WZORCE, nie gotowość produktu** |

Archiwum 1:1: `archiwum-1:1 (VPS) (VPS). Licencja MIT ⇒ wolno użyć kodu (zachować notice), ale poniżej świadomie bierzemy mechanizmy i adaptujemy pod Supabase.

## 3. Co repo robi (MVP 1:1 z README)

Aplikacja dla **zweryfikowanych mieszkańców**: heatmapa lokalnych problemów (przestępczość, antisocial behaviour, śmieci, dziury), zgłaszanie z mapą i zdjęciem, feed sąsiedzki, push-alerty w promieniu, cotygodniowy digest. Kluczowe mechanizmy:

1. **Weryfikacja mieszkańca:** jednorazowy check GPS „w domu" przy zapisie — odrzuca mockowane/nieprecyzyjne lokalizacje (`src/app/neighbourhood.tsx`).
2. **Heatmapa + filtry** (kategoria, czas), piny po przybliżeniu; zapytania mapowe po **geohash 10 znaków + obszar `area` 5 znaków (~5 km)** (`src/lib/geo.ts`).
3. **Zgłoszenie:** kategoria, pin na mapie, opis, zdjęcie (`src/app/report/new.tsx`).
4. **Potwierdzenia „też widziałem":** 1 na mieszkańca na zgłoszenie (`reports/{id}/confirmations/{uid}`), funkcja synchronizuje licznik.
5. **Statusy:** open / being fixed / resolved + flagowanie (`src/app/report/[id].tsx`).
6. **Moderacja automatyczna:** blokowanie imion, telefonów, e-maili, tablic rejestracyjnych, adresów w treści; **auto-hide po 3 flagach**; kolejka moderatora (`src/lib/moderation.ts`, `functions/src/content.ts`).
7. **Prywatność zdjęć:** **twarde i tablice rozmywane przed publikacją** (Cloud Vision + sharp), **EXIF/GPS wycinane**; upload do prywatnego `uploads/{uid}/`, publikacja do `public/{uid}/` (`functions/src/photos.ts`).
8. **Push-alerty** o nowych zgłoszeniach w promieniu każdego mieszkańca + **cotygodniowy digest w poniedziałek 08:00 lokalnego czasu** (`functions/src/alerts.ts`, `digest.ts`).
9. **Import danych publicznych:** police.uk (przestępczość/ASB) dla miasta startowego, sprawdzany co tydzień, import gdy pojawi się nowy miesiąc (`functions/src/police-uk.ts`) — wzorzec RatSignal.
10. **Reguły bezpieczeństwa:** pisać mogą tylko zweryfikowani członkowie; zakaz podszycia się pod autora/licznik/stan moderacji; posty tylko w swojej okolicy (`firestore.rules`, `storage.rules`) + testy reguł na emulatorze.

Model danych (Firestore): `users/{uid}` (profil prywatny; domowa lokalizacja czytelna tylko dla właściciela i funkcji), `reports/{id}` (mieszkańców i importu publicznego, pole `source`, geohash, area), `reports/{id}/confirmations/{uid}`, `posts/{id}` + `posts/{id}/comments/{id}` (feed = komórka area + 8 sąsiednich), `flags/{path_uid}` (1 flaga na mieszkańca na obiekt), zdjęcia prywatne→publikczne po blurze.

Poza zakresem v1 (świadomie): DM, marketplace, reklamy/premium, dashboard rady miejskiej, live-incident alerts, jeden „danger score", wersja web.

## 4. Tabela decyzji: co bierzemy do Mestio (uzupełnij/odrób w odpowiedzi)

| # | Element repo | Decyzja | Cel w Mestio | Uzasadnienie / adaptacja |
|---|---|---|---|---|
| 1 | Weryfikacja GPS „w domu" | BRAĆ (przerobić) | onboarding mieszkańca bez ręcznej pracy zarządcy | RODO: dokładność lokalizacji = dane wrażliwe → sprawdź legalną podstawę, minimalizację, retencję; alternatywa: weryfikacja przez zarządcę/ZAŁĄCZNIK do umowy; napisz, co rekomendujesz i czemu |
| 2 | Zgłoszenie usterek z mapą + zdjęciem | BRAĆ | `zgloszenia` (istnieje) — dołożyć geolokalizację i zdjęcie z prywatnością | nasze zgłoszenia nie mają mapy/geo; dodajemy bez zmiany zatwierdzonego UI |
| 3 | Potwierdzenia „też widziałem" | BRAĆ | walidacja społeczna zgłoszeń przed wysłaniem do wykonawcy | ogranicza fałszywe zgłoszenia; 1 potwierdzenie/rezydent = unique key |
| 4 | Statusy open/in-progress/resolved + flagi | BRAĆ (align) | nasz cykl życia zgłoszeń | mapowanie na nasze statusy + widoczność dla wykonawcy |
| 5 | Moderacja treści (PII-blokady, auto-hide 3 flag, kolejka) | BRAĆ | komentarze/ogłoszenia portalu — **RODO-through-design** | dopisać wzorce PL: PESEL, tablice PL (np. `WX 12345`), nazwiska; kolejka moderacji = nasza kolejka AI→człowiek (AI proponuje ukrycie, człowiek zatwierdza) |
| 6 | Autoblur twarzy/tablic + strip EXIF/GPS | BRAĆ (mechanizm) | pipeline zdjęć zgłoszeń | Cloud Vision to chmura z danymi osobowymi → zgodnie z naszą zasadą: lokalny model detekcji (np. YOLO-face) na naszym VPS albo blur ręczny; podaj opcje i koszt |
| 7 | Geohash + komórki area (feed 3×3) | BRAĆ | mapy/feed dzielnicowy w Supabase (PostGIS vs geohash — rozstrzygnij) | zapytania mapowe i feed bez skanowania całej tabeli |
| 8 | Push w promieniu + digest pon. 08:00 | BRAĆ | powiadomienia osiedlowe (PWA web-push) | iOS web-push od 16.4+; digest = cron na VPS (cisza 23–06 PL — digest rano OK) |
| 9 | Import danych publicznych (police.uk) | BRAĆ wzorzec | „otwarte dane w karcie osiedla" | PL odpowiedniki: protekt.gov.pl (zaległe przeglądy), statystyki policji PL, kary URE — sprawdź, co ma API/otwarte dane |
| 10 | Reguły Firestore (anti-spoofing, verified-write) | PRZEROBIĆ na RLS | polityki RLS Supabase | przepisz intencje reguł na SQL RLS + testy (pgTAP/emulator) — nie tłumacz 1:1 składni |
| 11 | Testy reguł na emulatorze | BRAĆ praktykę | testy RLS jako Definition of Done | każdy moduł z RLS ma test podwójnego uruchomienia + odmowy dla ról |
| 12 | Kod Firebase/Expo | NIE KOPIOWAĆ | — | inny stack; MIT pozwala, ale 0 wartości — mechanizmy piszemy w naszym kodzie |

## 5. Numery pytania do Perplexity (rozstrzygalne, po obszarach)

**A. Prawo/RODO (PL):**
1. Czy GPS-check „w domu" jako weryfikacja mieszkańca ma legalną podstawę (art. 6 ust. 1 lit. b/f RODO)? Co z dokładnością lokalizacji (dane wrażliwe?) i retencją punktu? Podaj konkretne brzmienia art. RODO + linki (ELI/eur-lex/uodo.gov.pl).
2. Autoblur twarzy przed publikacją zgłoszenia — czy wystarcza jako anonimizacja? Co z tablicami rejestracyjnymi w PL? Cytuj art. 4 pkt 1 i orzecznictwo/Cyfrowa agenda.
3. Moderacja automatyczna blokująca PII w treści — jakie minimalne wzorce regex dla PL (PESEL, telefon, tablice, adresy) i jakie ryzyko false-positive w polskich nazwach ulic?

**B. Architektura (Supabase/Postgres):**
4. Model tabel: `zgloszenia` (+geo), `potwierdzenia`, `flags`, `feed/posty` — szkic DDL z unique keys (idempotencja), indeksami geohash/postgis i RLS (verified-resident-write, anti-spoofing). PostGIS czy geohash-kolumna — co rekomendujesz i czemu przy skali wspólnot (tysiące, nie miliony)?
5. Feed 3×3 komórek area — jak to wydajnie w SQL (materialized view, partycjonowanie)?
6. Web-push w PWA na iOS — wymogi (manifest, A2HS, serwer push), fallback digest mail?

**C. Weryfikacja mieszkańca:**
7. Porównaj 3 ścieżki weryfikacji: (a) GPS-at-home, (b) kod od zarządcy (zaproszenie z panelu), (c) weryfikacja dokumentem/umową przez zarządcę. Który jako domyślny i jaki jako fallback? Koszt, UX, ryzyko prawne — tabela.
8. Jak wykryć mockowaną lokalizację w PWA (browser bez `mockLocation` API — co realnie da się sprawdzić) i jak to zmienia decyzję 7?

**D. Otwarte dane PL:**
9. protekt.gov.pl / policja PL / URE: które mają dane maszynowo-czytelne (API/CSV/XML) i jakie (link + format + częstotliwość)? Czego brakuje i da się zbudować crawler zgodny z regulaminem serwisu?

**E. Kolejność:**
10. Uszereguj elementy 1–12 wg wpływu/kosztu/ryzyka dla MVP Mestio w 90 dni — tabela z zależnościami.

## 6. Wymagany format odpowiedzi

1. Werdykt główny (3 zdania): co Mestio dostaje od tego repo w pierwszym miesięcy.
2. Tabela decyzji (jak §4, zweryfikowana/poprawiona) z linkami.
3. DDL + RLS szkic (SQL) dla zgłoszeń/potwierdzeń/flags/feed.
4. Osobno: **FAKTY** (z linkiem) vs **WNIOSKOWANIA** vs **REKOMENDACJE** — nie mieszaj.
5. Ryzyka: prawne (RODO, UWL — e-doręczenia), techniczne (PWA push, geo), UX (dwupanel — nie łam).
6. 5 pierwszych kroków ≤ 4 h każdy + Definition of Done na moduł (migracja SQL w repo, test RLS, test podwójnego uruchomienia, dane wzorcowe fikcyjne).
7. Bibliografia z datą dostępu; jeśli czegoś nie potwierdzisz — napisz to wprost.

## 7. Czego NIE zakładać

- Nie proponuj Firebase jako naszego backendu (mamy Supabase) ani przepisywania aplikacji na RN w pierwszym kroku (PWA first).
- Nie proponuj Cloud Vision/Gemini/AWS do przetwarzania zdjęć mieszkańców — dane osobowe zostają na naszej infrastrukturze (VPS); rozważ wyłącznie modele lokalne lub ręczny blur.
- Nie proponuj „jednego danger score" — repo świadomie go odrzuciło; jeśli uważasz inaczej, uzasadnij liczbami.
- Nie zmyślaj API rejestrów publicznych PL — jeśli nie potwierdzisz, oznacz HIPOTEZA.
- Nie proponuj automatycznej publikacji/wysyłki czegokolwiek bez zatwierdzenia (nasza kolejka AI→człowiek).
- Nie proponuj planów płatnych zewnętrznych bez porównania z opcją darmową/własną.

## 8. Status prawny: co wolno

Licencja **MIT** (z treści LICENSE) ⇒ kod repo wolno używać/kopiować (z zachowaniem notice). Nasza decyzja: bierzemy mechanizmy i dane wzorcowe jako opis, kod piszemy w naszym stacku. W skrypcie `functions/src/police-uk.ts` sprawdź warunki użycia danych police.uk (otwarte licencje data.gov.uk) — dla PL źródeł analogicznie weryfikuj warunki każdego rejestru.

## 9. Czego w tym briefie nie ma

Kod 1:1 plik po pliku (jest w archiwum 1:1 na VPS), danych klientów, sekretów, mockupów UI Mestio. Kopie źródeł: karta perły w vaulcie `Perly-Graf-Wiedzy/Yassinelaadraoui__neighbourhood-watch.md`, pełne README w archiwum.
