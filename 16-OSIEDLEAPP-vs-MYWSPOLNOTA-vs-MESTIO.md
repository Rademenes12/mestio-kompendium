# OsiedleApp vs myWspolnota vs Mestio — co dokładnie mają, czego NIE mają i jak ich przegonić

Data: 2026-12-06 · Metoda: biały wywiad (tylko publiczne strony, API cennika, payloady JS, RDAP; zero nieautoryzowanych prób) · Głębia: deep-dive obu platform + nasz plan.

## Werdykt główny (TL;DR)

1. **Żadna z nich nie ma „AI analizy faktur" dla wspólnot.** OsiedleApp ma AI wyłącznie w module ODPN (dotacje przedszkolne, art. 35 UoFZO — z klauzulą „podpowiedzi mogą zawierać błędy", dostawca modelu ukryty). myWspolnota ma tylko moduł KSeF + algorytmiczne parowanie MT940 — zero AI w publicznej ofercie (prześwietlone: 15 podstron + payloady JS = 0 trafień). **Pole „prawdziwa analiza faktur AI z kolejką AI→człowiek" jest WOLNE.**
2. **Obie firmy są prawnie anonimowe** — brak NIP/REGON/imprintu w stopce i regulaminach (OsiedleApp: sami nginx bez nagłówków HSTS/CSP; myWspolnota: domena zarejestrowana 11.09.2026, rejestrant schowany). **Mestio może wygrać na transparentności za darmo.**
3. **E-doręczenia art. 32 UWL: tylko jedno hasło marketingowe** (OsiedleApp, bez mechaniki art. 32a–32c); myWspolnota wcale. Mechaniczna, zgodna z prawem implementacja = rzadka przewaga.
4. Tak — **można ich przegonić na kliencie**: ich mocne strony (głosowania z wagami KW, MT940, QR, eksporty FK) to standard, który Mestio i tak buduje; ich słabe strony (AI, transparentność, dokumenty, model biznesowy Remonty 1%) to wprost nasz plan.

## 1. Co dokładnie MAJĄ

### OsiedleApp (osiedleapp.pl)

| Obszar | Stan potwierdzony |
|---|---|
| Cennik | Per osiedle: Starter 99–1299 zł/mc netto, Wspólnota 249–1999, Finanse Pro 449–2999, Enterprise 699–4199 (progi 1–10 … 751–1000 lokali; 1000+ wycena; źródło: **publiczne API `/api/public/plans`**); rocznie −25% („3 mies. gratis"); brutto = ×1,23 (tylko netto na stronie) |
| Trial/demo | Trial 14 dni bez karty (każdy plan); **brak publicznego demo/sandboxa** |
| Głosowania | Wagi z KW automatycznie (regulamin §4: „Siła głosu… obliczana na podstawie udziału w nieruchomości wspólnej z KW"), timestamp+IP+ID, protokół PDF z sumą kontrolną, art. 77² KC (forma dokumentowa, bez kwalifikowanego), weryfikacja lokalu numerem KW, EKW import (Enterprise); metryka „48 h do kworum" |
| MT940/finanse | Import MT940 **i CAMT.053**, subkonta wirtualne IBAN, codzienne paczki, parowanie nawet bez numeru lokalu w tytule; liczniki/rozliczenia mediów; bramki PayU/Autopay/Tpay (BLIK), QR ZBP |
| E-doręczenia | **Tylko bullet** „Korespondencja formalna i e-doręczenia (art. 32 UWL – 14 dni)" — brak mechaniki art. 32a–32c, brak potwierdzeń odbioru per art. 32c |
| AI | **Tylko moduł ODPN** (rozliczenie dotacji oświatowych, art. 35 UoFZO): „AI analizuje skany PDF do 50 MB, dzieli koszty proporcją, wyodrębnia rozdziały 80149/85404, flaguje ryzyka RIO"; inFakt API read-only; wtyczka Chrome/Edge Autofill do `*.odpn.pl` w Dry-Run; **klauzula: „funkcje wspomaganej analizy AI mają charakter wyłącznie pomocniczy. Zautomatyzowane podpowiedzi mogą zawierać błędy"**; dostawca modelu AI niejawny |
| Deweloperzy | Odbiory & Rękojmia 990 zł/lokal (art. 41 UD2021), Paszport Domu 1790 zł, Digital Twin 2990 zł (jednorazowo) |
| Integracje | EKW, TERYT/Geoportal, ANPR/szlabany (webhook, Dahua/Hikvision/Shelly), banki PKO/mBank/Santander/ING/Alior/Millennium/spółdzielcze |
| Dokumenty | DPA integralna w regulaminie (§13: TLS/AES-256, backupy, naruszenie ≤48 h, Hetzner/OVH); 8 marketingowych PDF-karuzeli do zebrania wspólnoty; blog z 8 artykułów prawniczych (art. 23 UWL + orzeczenia SN II CSK 600/09 i SA I ACa 1382/18); regulamin 2.2 (06.11.2026); status page; roadmapa |
| RODO | Trójpodmiotowy podział ADO (Operator/Wspólnota+Zarządca jako ADO z OsiedleApp procesorem art. 28/Urząd); retencja: finanse 5 lat, **protokoły głosowań „przez cały okres istnienia Wspólnoty"**, logi 12 mies.; eksport XML/JSON |
| Bezpieczeństwo | Deklaracje TLS 1.3/AES-256/backupy; mój probe: **brak HSTS, CSP, X-Frame-Options, nosniff na stronie**; brak imprintu (NIP/REGON); SLA bez liczb |
| Board Handover | Zmiana zarządcy do 3 dni roboczych bez zgody odwoływanego (§12) — mocny argument sprzedażowy, wart skopiowania |

### myWspolnota (mywspolnota.pl)

| Obszar | Stan potwierdzony |
|---|---|
| Cennik | Pakiet Pełny 125/299/749 zł netto (do 50/150/500 lokali), interpolacja liniowa, rocznie ×0,9, modułowo ×0,7 (np. 85 lokali → 168 zł/mc); dysk 0,15 zł/GB; 30 dni darmo, bez karty, bezpłatny import danych |
| Operator | **Anonim** — domena z 11.09.2026, rejestrant ukryty (OVH), brak NIP/REGON wszędzie |
| Demo | **Klikalny symulator bez logowania** (`/demo`, `?role=manager\|resident`) — mock data; realny KSeF/bank dopiero na koncie |
| Głosowania | Kworum na żywo udziałami, karty PDF dla „wykluczonych cyfrowo", protokoły DOCX/PDF, art. 23 UWL (tryb udziałowy i „1 właściciel = 1 głos") |
| Finanse | Saldo 24/7, zaliczki, liczniki; MT940 auto-parowanie po subkontach; **KSeF moduł** (pobieranie faktur kosztowych, numery KSeF, archiwizacja) |
| Eksporty FK | Comarch Optima (XML), Symfonia (TXT 3.0), InsERT Rewizor (EDI++), CSV |
| Płatności | QR ZBP, 0 zł prowizji |
| Migracja | Wprost: „importujemy lokale i mieszkańców z Weles, Mieszczanin, Lokale, Excel" |
| AI | **ZERO w publicznej ofercie** (skan 15 podstron + payloady RSC/JS = 0 trafień na AI/OCR/sztuczną inteligencję) |
| Regulamin/RODO | SLA 99,5%/mies.; DPA RODO; wypowiedzenie 1 mies.; 30 dni na eksport po końcu; tryb „Wspólnota Samorządna" po rezygnacji zarządcy; 2 ADO (Wspólnota=ADO dla mieszkańców, operator=procesor); IP+timestampy głosowań dla audytu; cookies „wyłącznie techniczne" (ale CSP zawiera GTM — rozbieżność) |
| Bezpieczeństwo | OVH Warszawa (ISO 27001), TLS 1.3/AES-256, 2FA, „end-to-end" (błędnie użyte); HSTS preload ✓, XFO ✓, nosniff ✓; **brak imprintu** |
| ⚠️ Incydent | Publiczny payload `/cennik` zawiera **11 realnych wspólnot z internal-ID** (adresy, imiona/nazwiska, `id` bazodane) — przeciek danych klientów do komponentu kalkulatora (RODO) |

## 2. Czego NIE mają (a Mestio ma albo ma mieć)

| # | Luka | Kto jej nie ma | Nasza odpowiedź |
|---|---|---|---|
| 1 | **Prawdziwa AI-analiza faktur** (KSeF + OCR + rozrachunki + triage) z audytowalną kolejką **AI→człowiek** | Obaj (OsiedleApp: tylko ODPN z disclaimem; myWspolnota: zero AI) | Mestio: analiza faktur + propozycje księgowania, CZŁOWIEK zatwierdza, pełny audyt who/when/what. Argument RODO: **AI lokalne na naszym VPS — dane finansowe nie opuszczają infrastruktury** (u nich dostawca AI ukryty / chmura) |
| 2 | **Mechanika e-doręczeń art. 32 UWL** (potwierdzenia odbioru art. 32c, statusy, rejestr doręczeń) | Obaj (hasło bez mechaniki / wcale) | Zbudować zgodnie z art. 32a–32c: to twarda przewaga prawna i jedyny argument dla zarządców bojących się uchwał podważonych |
| 3 | **Transparentność firmy** (NIP/REGON/imprint) | Obaj — obaj anonimowi | Mestio: imprint, numer NIP, siedziba w stopce i regulaminie → kontrast w rozmowie sprzedażowej jest natychmiastowy |
| 4 | **Publiczne wzory dokumentów** (klauzula 13, DPA, regulamin portalu jako pliki do podpisu) | OsiedleApp ma DPA tylko wplecioną w regulamin (i to dobrze — do skopiowania); myWspolnota DPA „w umowie indywidualnej" | Mestio: gotowe MD/PDF do pobrania (mamy szkice v0.1) + polityka „RODO w otwartej karcie" |
| 5 | **Model biznesowy Remonty 1% od umowy OBU stron** + rynek wykonawców z weryfikacją | Obaj (OsiedleApp ma tylko portal zleceń-passthrough; myWspolnota helpdesk) | Unikalna ekonomia: wspólnota i wykonawca płacą 1% — żaden SaaS w PL tego nie oferuje |
| 6 | **Dane AI/neural lokalne** (żadne API zewnętrzne do klasy A) | Obaj (OsiedleApp: subprocesor AI niejawny, DPF/SCC; myWspolnota: n/d) | Kompletna historia przetwarzania do pokazania w audycie |
| 7 | **Zgłoszenia ustawane wg geohash/mapa + autoblur twarzy/tablic + potwierdzenia „też widziałem"** | Obaj (standard: zdjęcie+status+chat) | Wzorce z pereł neighbourhood-watch/referral-hub — jakość zgłoszeń i RODO-through-design |
| 8 | **SLA z liczbami + status page** | OsiedleApp: brak liczb SLA (ma status page — przyznać); myWspolnota: 99,5% bez pomiaru publicznego | Mestio: publiczny status + SLA 99,5% z definicją pomiaru |

## 3. Co ONI mają, a my musimy dorównać (adoptować, nie ignorować)

1. **Głosowania z wagami KW + protokół z sumą kontrolną + timestamp/IP** — OsiedleApp opisał to wprost w regulaminie; my to budujemy (wagi z KW) — dokończyć i opisać TAK SAMO konkretnie.
2. **DPA integralna w regulaminie** (OsiedleApp §13) — najlepszy wzorzec dla nas (mamy szkice; wpisz DPA do regulaminu portalu).
3. **Board Handover Protocol (3 dni, bez zgody odwoływanego)** — szeroko kopiwane z的市场u; dla zarządców to feature „bezdeszczowej" zmiany dostawcy.
4. **Bezpłatna migracja z Weles/Mieszczanin/Lokale/Excel** (myWspolnota) — standard oczekiwań; nasza metoda migracji przez agenta z loginem klienta + eksporty to nadspodziewanie.
5. **Trial 14 dni bez karty + tryb read-only po trialu** (OsiedleApp) — do skopiowania w pricing Mestio.
6. **Marketing PDF do zebrania wspólnoty** (8 karuzel OsiedleApp) + **blog prawniczy z orzeczeniami** — cheap, high-trust; robimy 3 PDF + 5 artykułów (art. 23, art. 32 UWL, KSeF, RODO, e-doręczenia).
7. **Sandbox/symulator bez logowania** (myWspolnota) — skuteczne w przekonaniu wspólnoty; nasz PWA może mieć tryb demo z fikcyjną wspólnotą.
8. **Eksporty FK nazwane wprost** (Optima XML / Symfonia TXT / Rewizor EDI++) — księgowy musi widzieć swoje narzędzie na lądingu.

## 4. Jak ich przegonić — plan 90 dni (kolejność wg wpływu/kosztu/ryzyka)

1. **AI-Faktury MVP (nasz sertifikat przewagi):** KSeF pobieranie + OCR + analiza rozrachunków + propozycje księgowań w kolejce AI→człowiek z audytem. Publikacja strony „Analiza faktur AI" z jasnym wyjaśnieniem HITL i lokalności AI (kontra „zawiera błędy" OsiedleApp i ciszy myWspolnoty). Prog pomiaru: 10 wspólnot pilot, 80% propozycji AI zatwierdzanych bez zmian.
2. **e-doręczenia art. 32 UWL z mechaniką:** rejestr doręczeń, potwierdzenia odbioru, statusy, dokumentacja prawnicza (art. 32a–32c + orzeczenia jak u OsiedleApp). To jedyny moduł, który blokuje realną zgodność — zrobimy go porządnie i opiszemy.
3. **Transparentność dzień 1:** imprint (NIP/REGON), DPA jako plik, SLA z liczbami, status page — kontrast z anonimami gotowy do rozmowy.
4. **Import/migracja:** eksporty FK nazwane + migracja Weles/Mieszczanin/Lokale/Excel przez eksporty i agenta z loginem klienta (protokół weryfikacji już gotowy).
5. **Demo symulator bez logowania** + 3 PDF marketingowe + 5 artykułów prawniczych (kopiujemy sprawdzony wzorzec zaufania).
6. **Pricing:** flat dla wspólnot samozarządzających (poniżej 125 zł myWspolnoty przy ≤50 lokalach) + per-lokal dla zarządców; trial 14 dni bez karty, read-only po trialu.

Argument wprost na zebraniu wspólnoty: *„Oni: AI z hasłem „może zawierać błędy" albo żaden AI. My: AI które proponuje, człowiek zatwierdza, audyt widzi pan. Oni: firma anonimowa. My: NIP w stopce, umowa i RODO do pobrania. Oni: e-doręczenia jako hasło. My: pełna mechanika art. 32."*

## 5. Dokumenty i linki (wszystko wyciągnięte)

**OsiedleApp:** https://osiedleapp.pl/pricing · /terms (regulamin 2.2, 06.11.2026, DPA §13) · /privacy (RODO, retencje) · /cookies (2.1) · /materialy (8 PDF: voting/finances/tickets/announcements/waste/kw_onboarding/parking_anpr/resource_bookings) · /help · /blog (8 artykułów) · /kierunek-rozwoju · /status · /rozliczenie-dotacji-odpn (Tarcza Audytowa AI) · /odpn/pomoc (za loginem) · **API cennika: https://osiedleapp.pl/api/public/plans** · marketing: https://osiedleapp.pl/marketing/carousels/

**myWspolnota:** https://mywspolnota.pl · /cennik · /funkcje · /faq · /regulamin (20.10.2026) · /polityka-prywatnosci · /demo + /demo?role=manager · /dla-zarzadcow · /login · /register · RDAP: rdap.dns.pl

**Kontekst szerszy (nasze wcześniejsze badania):** BIAŁY-WYWIAD-PL-2026-12-05.md (Weles3 1,60–2,10 zł/lokal/m-c, eMieszkaniec, MMSoft, GRANOS) · MASTER-BRIEF-PERPLEXITY-BUDOWA-MESTIO-2026-12-05.md · PROTOKOL-WELES3-WERYFIKACJA-2026-12-06.md

## 6. Czego NIE zakładać

- Nie cytować „AI analiza faktur" myWspolnoty jako faktu — w ofercie publicznej NIE istnieje (prześwietlone).
- Nie publikować incydentu przecieku myWspolnoty wprost w marketingu — to argument wewnętrzny; publiczne używanie słabości konkurencji naraża nas na zarzut fair-play.
- Nie kopiować treści regulaminów konkurencji 1:1 — inspirować się strukturą, pisać własne (prawo autorskie + ryzyko podobieństwa).
- Ceny/strony mogą się zmienić — przed każdą rozmową sprzedażową otworzyć cenniki ponownie.
- Nie zakładać, że ich braki będą trwałe — obie platformy młode i szybko się rozwijają (OsiedleApp ma roadmapę).
