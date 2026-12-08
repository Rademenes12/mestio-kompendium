# KOMPILACJA: Konkurencja Mestio — wszystkie dane (KSeF, importy, zarządzanie, security, marketing, AI na Zachodzie)

Data kompilacji: 2026-12-08 · Źródła: 3 fale badań (biały wywiad, powierzchnia publiczna) · Pliki szczegółowe: `Baza-Konkurencja/` (wszystkie linki w każdej sekcji).

## CZĘŚĆ A — KSeF i importy (know-how 1:1)

### A1. KSeF 2.0 — oficjalne (MF, zresztowane 08.12)

- **Harmonogram:** 01.02.2026 podmioty >200 mln zł → 01.04.2026 pozostali → 31.12.2026 próg 10 tys. faktur → 01.01.2027 wszyscy; KSeF 1.0 wyłączony 01.02.2026.
- **Środowiska:** TEST/DEMO/PROD z adresami API/AP/QR (pełna tabela w pliku szczegółowym).
- **Uwierzytelnianie:** challenge → JWT accessToken + refreshToken; sesje **interaktywne vs wsadowe** (przesyłka częściami, UPO).
- **Certyfikaty:** `KsefTokenEncryption` vs `SymmetricKeyEncryption`.
- **Limity API per endpoint:** np. `invoiceDownload` tylko **8 req/s** — gardło przy odbiorze faktur; lepszy `invoiceExport` z `_metadata.json`.
- **Schemat FA(3)** — struktura faktury.
- ⚠️ Wersja API zmienia się co 4–6 tygodni (2.9.0 na PR vs 2.11.0 wg aktualności 03.12.2026) — przed integracją zawsze świeży changelog.

### A2. Jak konkurencja KSeF ma zrobione (1:1)

- **myWspolnota:** dedykowany **moduł KSeF** (pobieranie faktur kosztowych, numery KSeF, archiwizacja) + MT940 parowanie „po numerach lokali i subkontach" + eksporty FK: **Optima XML, Symfonia TXT 3.0, InsERT EDI++, CSV** + eksport kompletu danych przy wypowiedzeniu (30 dni).
- **Weles3:** **najbogatsza dokumentacja techniczna KSeF** (podręcznik pobrany 3,1 MB): NIP zasobu, miesiąc startu wysyłek per klient (2026-04 → 2027-01), role podmiotu trzeciego (JST/JW).
- **OsiedleApp:** **brak deklaracji modułu KSeF/MT940** na stronie głównej (z zaokrągleniem pozycjonowania — ma tylko MT940/CAMT.053 + XLSX, bez KSeF).
- **wOsiedle:** import KSeF certyfikatem vs ZIP; **Wspólnoty.app:** wirtualny numer rachunku per lokal.

### A3. MT940 / CAMT.053 / subkonta IBAN (technika)

- Struktura tagów `:20:/:25:/:28C:/:60F:/:61:/:62F:/:86:` z pułapkami: przecinek dziesiętny, strona kodowa per bank, pole `:86:` niestandardowe (opis transakcji).
- **CAMT.053.001.08** w Polsce (mBank; od 25.04.2025 tylko korporacyjne) — plik opisu pobrany.
- **Eksporty FK:** Optima (MT940 wbudowany; CSV z ograniczeniami: 1 linia nagłówka, brak stopki), Symfonia (Repozytorium Dokumentów + mapowanie CSV jako JSON `O.AccountingDate`/`O.Amount`), Rewizor GT (Homebanking + parsery per bank).
- **Subkonta wirtualne IBAN:** PKO BP (format `CC OOOO OOOO RRRR NNNN NNNN NNNN` — 12 cyfr zarządzanych przez klienta), **ING SIMP + IBANATOR** (kod SIMP zarządcy + kod wspólnoty, raporty co noc 23:50 — manual pobrany), raport EBA o vIBAN (brak definicji prawnej, ryzyka AML).
- **Parowanie:** myWspolnota „po numerach lokali i subkontach"; OsiedleApp „po IBAN, nie tytule" („nawet jeśli lokator wpisze «za mieszkanie», środki zostają zaksięgowane").

Pliki źródłowe (12, w `/data/knowledge/ksef-import-knowhow/zrodla/pliki/`): OpenAPI KSeF v2 (752 KB), 2 szkolenia MF dla wspólnot, podręcznik KSeF 2.0 Weles3, opis CAMT.053 mBank, struktura MT940 Alior i BNP, manual IBANATOR ING, raport EBA vIBAN. (Citi Handlowy — WAF zablokował, pokryte innymi bankami.)

## CZĘŚĆ B — Jak rozwiązali zgłoszenia, rozliczenia, uchwały, głosowania (1:1)

### B1. Zgłoszenia usterek

| | myWspolnota | OsiedleApp |
|---|---|---|
| Wejście | QR na klatce → zdjęcie (≤10 MB) + kategoria | 3 ścieżki: konto / **publicznie bez logowania z tokenem śledzenia** / bramka osiedle↔gmina |
| Cykl | zarządca 1 klik → zlecenie e-mail konserwatorowi (unikalny nr, adres, opis, foto) → statusy „W toku/Naprawione", wszyscy widzą | statusy **„przyjęte/w toku/zamknięte"** + priorytet + **Kanban konserwatorów**; foto „przed i po" live |
| Unikalne | **algorytm detekcji duplikatów** (grupowanie + scalanie 1 klik + auto-powiadomienie zgłaszających); moduł ofertowania (kosztorys ≤10 MB → akceptacja Członka Zarządu z uzasadnieniem) | **GPS-routing TERYT/Geoportal**: teren osiedla → Kanban; pas publiczny → **gotowe pismo urzędowe** (sygnatura GPS, art. 19 ustawy o drogach publicznych) |
| Wykonawcy | dyspozytornia + rejestr zaufanych | rejestr zaufanych + panel usługodawcy + rozliczenia usług |
| SLA usterek | brak (tylko SLA dostępności 99,5%) | brak („-65% czas naprawy" = marketing) |

### B2. Uchwały i głosowania

- **myWspolnota:** 3 kroki (publikacja z kosztorysami/załącznikami + auto e-mail → ZA/PRZECIW/WSTRZYMAM SIĘ, „70% głosów w 24 h" → zamknięcie ręczne >50% udziałów); protokół **PDF+DOCX** z zestawieniem głosów; kworum live, udziały do 4 miejsc; **dwa tryby: art. 23 ust. 2 (udziały) i ust. 2a (1 właściciel=1 głos)**; **generator imiennych kart papierowych PDF** + tryb mieszany (wprowadzanie głosów „w 5 sekund"); „48 h do kworum" (hero). **Brak sumy kontrolnej/IP/timestamp w dokumentacji.**
- **OsiedleApp:** wagi „ułamkiem udziału z KW" + **współwłasność małżeńska i pełnomocnictwa**; protokół **PDF z sumą kontrolną i rejestrem IP + pieczęcią czasu**, „niezmienność protokołu" (przeciw zaskarżeniu art. 25 UWL); identyfikacja przez wpisanie KW w „Moja nieruchomość"; ankiety przeduchwałowe; **karty papierowe niedokumentowane** (FAQ ucięte).
- **Wniosek (nasza luka do wypełnienia):** nikt nie ma pakietu „karty papierowe + suma kontrolna + rejestr IP + tryby art. 23" w jednym.

### B3. Rozliczenia roczne i czynsz

- **myWspolnota:** **brak workflow rozliczenia rocznego** (tylko historia odczytów z podziałem na okresy + „nadpłata/niedopłata bez oczekiwania na papierowy bilans"); czynsz: rozbite pozycje (eksploatacja, fundusz remontowy, c.o., woda, śmieci, garaż), naliczenia masowe z Excel/CSV + szablony stawek, **automatyczne korekty liczników widoczne natychmiast**, QR ZBP z subkonta + kwota + tytuł z numerem lokalu, 0 zł prowizji, MT940 100% parowanie.
- **OsiedleApp:** **workflow rocznego zebrania** (blog art. 30 UWL): zebranie do Q1 (sprawozdanie + plan + absolutorium), zawiadomienie elektroniczne legalne przy pisemnej zgodzie + adresie elektronicznym (art. 32 ust. 1 zd. 2), formuła hybrydowa: zebranie → głosowanie w trakcie → indywidualne zbieranie 48–72 h → **auto-zamknięcie >50% udziałów + protokół**; rozliczenie roczne mediów: „system generuje przejrzyste rozliczenie graficzne" + porównanie rok-do-roku; termin marcowy (SN I CSK 360/11). Czynsz (Finanse Pro): subkonta IBAN banku wspólnoty, przypomnienia o płatnościach; **brak eksportów FK nazwanych**; korekty liczników nieudokumentowane.

### B4. Powiadomienia / e-doręczenia

- **myWspolnota: wyłącznie e-mail** (regulamin §2) — przy uchwale, przypisaniu konserwatora, statusie naprawy. Brak SMS/push.
- **OsiedleApp: push + SMS + e-mail**, kierowanie do klatek/budynków/osiedla, **„potwierdzenia odbioru z datą i godziną"**, plakaty A4 z QR; jedyna deklaracja **e-doręczeń art. 32 UWL (14 dni)** — bez mechaniki art. 32a–32c.

## CZĘŚĆ C — Security i logowanie (OSINT 08.12)

- **Mobilne:** **OsiedleApp i myWspolnota NIE MAJĄ aplikacji** (web-only). Jedyna dojrzała apka w branży: **Mieszczanin/e-kartoteka** (`pl.ekartoteka.app`, 1,96 tys. opinii Play; iOS 3,46★/446; v5.0) — dominujące skargi: **prowizje/BLIK**. Znamy się apka: 10–17 pobrań, 0 ocen; App Store „not identified as a trader".
- **Logowanie/2FA:** e-kartoteka — bez kodu, weryfikacja tylko e-mail, SSO FB/Google/X, reset link 24 h; myWspolnota — deklarowane **2FA E-mail/TOTP**, NextAuth/JWT/Redis, OVH Warszawa; Znamy się — SMS-verification + zarządzanie sesjami, SSO Google/Apple (CSP); **OsiedleApp — brak opisanej 2FA** (luka).
- **Nagłówki (probe, nie audyt):** OsiedleApp **bez HSTS/CSP/XFO** (najsłabszy); mieszczanin.pl ujawnia PHP 8.5.13 + Apache; info.e-kartoteka.pl eksponuje sentry_key w CSP; znamy-sie.pl (trusted-types, `api.s3.znamy-sie.pl`) i mywspolnota.pl (HSTS 2 lata preload) najsolidniejsze.
- **Incydent RODO myWspolnota:** publiczny payload `/cennik` z 11 realnymi wspólnotami + internal-ID (z poprzedniego deep-dive).

## CZĘŚĆ D — Marketing (OSINT 08.12)

- **Meta Ad Library (keyword PL, wszystkie statusy): żadna z 4 konkurencji nie prowadzi reklam Meta** (mywspolnota.pl: potwierdzone „No ads"); trafienia to przypadkowe dopasowania słów.
- **Jedyny realny reklamodawca w tej przestrzeni: Open Mercato** (~66 reklam) — kampanie głównie LinkedIn (lnkd.in → openmercato.com, luma.com eventy, webinar 17.12); brak publicznie zaindeksowanych UTM konkurencji.
- Wniosek: **przestrzeń paid social na Facebooku w tej niszy jest pusta** — nasza kampania testowa nie ma tam bezpośredniej konkurencji.

## CZĘŚĆ E — Jak Zachód używa AI w aplikacjach (z badania USA 05.12)

| Platforma | AI w produkcie | Szczegóły/ceny |
|---|---|---|
| AppFolio | **Realm-X / Performers** | asystent zarządzania; „+35% showings, 55% więcej leadów after-hours" |
| Buildium (RealPage) | **Lumina** | AI listing/ad writing |
| Vantaca | **HOAi** | $0,54/door/mies. (jedyna jawna liczba) |
| CINC | **Cephai** | >1 mln faktur przetworzonych 2026, 30% klientów |
| Entrata | **Pro / Forge / ELI** | agent conversational |
| Yardi | **Chat IQ + Virtuoso** | AI leasing + Virtuoso Connector dla Claude (MCP) |
| DoorLoop | agenci AI | workflow automation |
| RentRedi | **AI Accounting** | jeden plan $144/rok |
| Property Meld (+Mezo) | **MAX** | AI w standardzie bez dopłaty po fuzji |
| KSeF-podobne | — | żaden z USA nie ma odpowiednika KSeF (to nasza przewaga specyficzna dla PL) |
- Wniosek: Zachód sprzedażowo skupia AI na leasingu/komunikacji/fakturach z OCR — **analogicznie do naszego planu analiza faktur + triage**; wzorzec wyceny per door (HOAi $0,54) ≈ 2 zł/lokal/mc — zgodny z rynkiem PL (Weles3 1,60–2,10 zł).

## CZĘŚĆ F — Indeks plików źródłowych (Baza-Konkurencja/)

1. `KSEF-IMPORT-KNOWHOW-2026-12-08.md` (33 KB, 8 sekcji) + 9 PDF-ów w `/data/knowledge/ksef-import-knowhow/zrodla/pliki/` + 21 zrzutów stron
2. `FUNKCJE-1DO1-MYWSPOLNOTA-OSIEDLEAPP-2026-12-08.md` (26 KB, cytat 1:1)
3. `OSINT-SECURITY-LOGIN-MARKETING-2026-12-08.md` (20,7 KB)
4. `MYWSPOLNOTA-DEEP-DIVE-2026-12-06.md`, `OSIEDLEAPP-vs-MYWSPOLNOTA-vs-MESTIO-2026-12-06.md`, `BIALY-WYWIAD-PL-2026-12-05.md`
5. USA: `PLATFORMY-WORK-ORDER-USA-2026-12-05.md`, `PORTALE-REZYDENTA-HOA-USA-2026-12-05.md`, `SYSTEMY-311-MIEJSKIE-USA-2026-12-05.md`, `ENTERPRISE-TICKETING-SERVICE-DESK-2026-12-05.md`

## Czego nie da się pozyskać bez trialu (do domknięcia)

1. myWspolnota: timestamp/IP w protokole głosowania (nieudokumentowane), praktyka rozliczenia rocznego.
2. OsiedleApp: odpowiedź FAQ o kartach papierowych (ucięta), pełne bullets Finanse Pro, PDF `marketing/carousels/voting_governance_carousel.pdf`, dostawca modelu AI w ODPN.
3. Kompetencja KSeF u OsiedleApp (brak deklaracji — zaokrąglenie).
