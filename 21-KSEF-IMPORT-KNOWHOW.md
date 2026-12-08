# Know-how: KSeF 2.0 i import danych (wspólnoty mieszkaniowe / zarządcy)

**Stan wiedzy: 2026-12-08.** Wszystko z publicznych źródeł, z linkami i cytatami.
Surowe zrzuty stron: `zrodla/`. Pobrane pliki (PDF/JSON): `zrodla/pliki/`.

---

## 1. KSeF 2.0 — oficjalna dokumentacja MF

### 1.1. Harmonogram obowiązków (ksef.podatki.gov.pl)

Źródło: [Etapy wdrożenia KSeF 2.0](https://ksef.podatki.gov.pl/etapy-wdrozenia-ksef/) oraz
[Od kiedy trzeba wystawiać faktury w KSeF?](https://ksef.podatki.gov.pl/od-kiedy-trzeba-wystawiac-faktury-w-ksef/) (akt. 30.04.2026).

> „Obowiązek wystawiania faktur w KSeF wszedł etapami:
> - od 1 lutego 2026 r. dla firm, które w 2024 r. miały sprzedaż powyżej 200 mln zł (z VAT),
> - od 1 kwietnia 2026 r. dla pozostałych.
> Dodatkowo do 31 grudnia 2026 r. można jeszcze wystawiać faktury poza KSeF (papierowe lub elektroniczne), jeśli w danym miesiącu suma sprzedaży z VAT na takich fakturach nie przekroczy 10 000 zł."

> „### 1 stycznia 2027 r. KSeF obowiązkowy dla wszystkich
> KSeF 2.0 obowiązkowy dla wcześniej zwolnionych przedsiębiorców (do 10 tys. zł miesięcznie)."

Kluczowe kamienie milowe (z [Etapy wdrożenia](https://ksef.podatki.gov.pl/etapy-wdrozenia-ksef/)):

| Data | Wydarzenie |
|---|---|
| 30.06.2025 | publikacja dokumentacji API KSeF 2.0 („Wsparcie dla Integratorów") |
| 30.09.2025 | otwarte testy API KSeF 2.0 (środowisko testowe) |
| 15.10.2025 | API KSeF 2.0 w środowisku przedprodukcyjnym (Demo) |
| 01.11.2025 | uruchomienie Modułu Certyfikatów i Uprawnień (MCU) |
| 03.11.2025 / 15.11.2025 | Aplikacja Podatnika KSeF 2.0: testowa / demo |
| 26–31.01.2026 | **przerwa techniczna KSeF 1.0** (system + MCU niedostępne; uprawnienia tylko przez ZAW-FA) |
| 01.02.2026 | **KSeF 2.0 jedynym obowiązującym systemem; KSeF 1.0 trwale wyłączony**; obowiązek dla firm >200 mln zł (sprzedaż 2024) |
| 01.04.2026 | KSeF obowiązkowy dla pozostałych (poza ≤10 tys. zł/mc — zwolnienie do końca 2026) |
| 01.01.2027 | KSeF obowiązkowy dla wszystkich, w tym zwolnionych wcześniej |
| 01.01.2026 | moduł zgłoszeń faktur z załącznikiem w e-US (załącznik = integralna część faktury) |

> „Otrzymywanie faktur przy użyciu KSeF będzie obowiązkowe już od 1 lutego 2026 r." —
> [Zakres obowiązkowego KSeF](https://ksef.podatki.gov.pl/informacje-ogolne-ksef-20/zakres-obowiazkowego-ksef/)

Wyłączenia z obowiązku wystawiania (tamże): m.in. faktury na **osobę fizyczną nieprowadzącą działalności**, podmioty bez siedziby w PL, procedury OSS/IOSS i inne (rozporządzenie wykonawcze). „Pomimo braku obowiązku, podatnicy mogą wystawiać wyżej wymienione faktury dobrowolnie w KSeF." Objaśnienia podatkowe MF z 28.01.2026 o stałym miejscu prowadzenia działalności: [gov.pl](https://www.gov.pl/web/finanse/objasnienia-podatkowe-z-28-stycznia-2026-r-dotyczace-zasad-ustalania-stalego-miejsca-prowadzenia-dzialalnosci-gospodarczej-na-terytorium-kraju-dla-potrzeb-wystawiania-faktur-przy-uzyciu-krajowego-systemu-e-faktur).

### 1.2. Środowiska i adresy API

Dokumentacja interaktywna per środowisko: `https://api-<środowisko>.ksef.mf.gov.pl/docs/v2`; OpenAPI (maszynowy, do generowania klientów):
[https://api.ksef.mf.gov.pl/docs/v2/openapi.json](https://api.ksef.mf.gov.pl/docs/v2/openapi.json) (**lokalna kopia: `zrodla/pliki/ksef-openapi-v2.json`**, 752 KB).

| Środowisko | API | Aplikacja Podatnika | QR | Zastosowanie |
|---|---|---|---|---|
| TEST | https://api-test.ksef.mf.gov.pl/v2 | ap-test.ksef.mf.gov.pl | qr-test.ksef.mf.gov.pl | testy integracji, RC; **certyfikaty samopodpisane**; dane współdzielone → losowe NIP-y |
| DEMO | https://api-demo.ksef.mf.gov.pl/v2 | ap-demo.ksef.mf.gov.pl | qr-demo.ksef.mf.gov.pl | ostateczne sprawdzenie w konfiguracji jak na produkcji |
| PROD | https://api.ksef.mf.gov.pl/v2 | ap.ksef.mf.gov.pl | qr.ksef.mf.gov.pl | faktury o pełnej mocy prawnej |

Źródła: [komunikat MF o zmianie adresów środowisk](https://ksef.podatki.gov.pl/komunikaty-techniczne/zmiana-adresow-srodowisk-ksef-komunikat-dla-integratorow/) (stare adresy aktywne przejściowo), opisy: repo MF `srodowiska.md` w [GitHub CIRFMF/ksef-docs](https://github.com/CIRFMF/ksef-docs); zbiór z linkami w [pit.pl](https://pit.pl/aktualnosci/zmiana-adresow-srodowisk-ksef) i [ksefshop.pl](https://ksefshop.pl/en/guides/ksef-test-environment). Środowisko testowe 1.0 było pod `ksef-test.mf.gov.pl` — dla API 2.0 obowiązują adresy `api-*` ([wyjaśnienie MF](https://ksef.podatki.gov.pl/wyjasnienia/start-otwartych-testow-api-ksef-20)).

Wersja API: strona api.ksef.mf.gov.pl (stan 08.12.2026) deklaruje **API v2.9.0 (build 2.9.0-pr-20261015.1)**; wg
[devstockacademy](https://devstockacademy.pl/blog/programowanie-i-technologie-webowe/ksef-api-jak-zaczac-uwierzytelnianie-test-demo-prod) (stan 3.12.2026) najnowsza specyfikacja to **2.11.0 opublikowana 2.12.2026, na produkcję 10.12.2026**. **Wniosek: specyfikacja zmienia się co 4–6 tygodni — integrator musi śledzić changelog.**

Repozytoria MF na GitHub (MIT): [CIRFMF/ksef-api](https://github.com/CIRFMF/ksef-api) (z `api-changelog.md` — **lokalna kopia: `zrodla/ksef-api-github-changelog.md`**) i [CIRFMF/ksef-docs](https://github.com/CIRFMF/ksef-docs).

### 1.3. Uwierzytelnianie i sesje (z API v2)

Metody uwierzytelnienia rozpoznawane przez system (endpoint listy sesji, [api.ksef.mf.gov.pl](https://api.ksef.mf.gov.pl)):

> „**Token** | Token KSeF. **TrustedProfile** | Profil Zaufany. **InternalCertificate** | Certyfikat KSeF. **QualifiedSignature** | Podpis kwalifikowany. **QualifiedSeal** | Pieczęć kwalifikowana. **PersonalSignature** | Podpis osobisty. **PeppolSignature** | Podpis dostawcy usług Peppol."

> „**XadesSignature** | Uwierzytelnienie podpisem Xades. **NationalNode** | Uwierzytelnienie za pomocą Węzła Krajowego (login.gov.pl). **Token** | Uwierzytelnienie tokenem."

Przebieg po ścieżce kryptograficznej: `POST /auth/challenge` (bez auth — test: `curl -X POST https://api-test.ksef.mf.gov.pl/v2/auth/challenge` → `{"challenge":"20261203-CR-...","timestamp":...,"clientIp":...}`) → podpisanie/szyfrowanie wyzwania → `Pobranie tokenów dostępowych` → odpowiedź:

> „**accessToken**: Token w formacie JWT (+ `validUntil`), **refreshToken**: Token umożliwiający odświeżenie tokenu dostępu."

Sesje wysyłki faktur (dwa tryby, [api.ksef.mf.gov.pl](https://api.ksef.mf.gov.pl)):
- **Interaktywna**: `Otwarcie sesji interaktywnej` → `Wysłanie faktury` (odpowiedź: `referenceNumber`, 36 znaków) → status faktury / sesji.
- **Wsadowa**: `Otwarcie sesji wsadowej` → przesyłka w częściach, każda oddzielnym żądaniem HTTP:

> „Każdą część przesyła się oddzielnym żądaniem HTTP. Zwracane kody odpowiedzi: **201** – poprawne przyjęcie pliku, **400** – błędne dane, **401** – nieprawidłowe uwierzytelnienie, **403** – brak uprawnień do zapisu (np. upłynął czas na zapis)." (część = `ordinalNumber`, `method`, `url`, `headers`)

→ `Zamknięcie sesji wsadowej` (204) → `Pobranie statusu sesji` (m.in. `successfulInvoiceCount`, `failedInvoiceCount`, strony **UPO** sesyjnego) → `Pobranie niepoprawnie przetworzonych faktur sesji` (kody błędów per faktura) → `Pobranie UPO dla sesji` (XML).

Uprawnienia w endpointach: `InvoiceWrite`, `InvoiceRead`, `Introspection`, `PefInvoiceWrite`, `EnforcementOperations`, `SubunitManage`; osobne API nadawania uprawnień osobom/podmiotom, w tym „Nadanie uprawnień w sposób pośredni" i „Nadanie uprawnień administratora podmiotu podrzędnego" (jednostki podległe — istotne dla zarządców obsługujących wiele wspólnot: **każda wspólnota = własny NIP = własny kontekst**).

### 1.4. Certyfikaty i szyfrowanie

`GET` „Pobranie certyfikatów" (klucze publiczne MF per środowisko) zwraca usage (cytat z API):

> „**KsefTokenEncryption** | Szyfrowanie tokenów KSeF przesyłanych w trakcie procesu uwierzytelniania.
> **SymmetricKeyEncryption** | Szyfrowanie klucza symetrycznego wykorzystywanego do szyfrowania przesyłanych faktur."

Czyli dwa typy certyfikatów: (a) do zaszyfrowania tokenu sesji w żądaniu uwierzytelnienia, (b) do zaszyfrowania klucza AES faktury (faktury w sesji wsadowej są szyfrowane). Limit certyfikatów per podmiot zwraca `Pobranie limitów dla bieżącego podmiotu` (`certificate.maxCertificates`). Zob. też [ksbot.pl o certyfikatach](https://ksbot.pl/api/ksef-api-certyfikaty-szyfrowanie).

### 1.5. Limity API (design integracji!)

API publikuje bieżące limity (`Pobranie aktualnie obowiązujących limitów API`) — zgrupowane per operacja: `invoiceSend`, `sessionInvoiceList`, `sessionMisc`, `invoiceMetadata`, `invoiceExport`, `invoiceExportStatus`, `invoiceDownload`, `collectiveIdentifier`, `global` (per IP). Widoczne w specyfikacji poziomy przy endpointach, np.:

- ogólne uwierzytelnienie: 60 req/s,
- zamknięcie sesji wsadowej: 20 req/s, 40/min,
- lista faktur sesji: 10 req/s, 20/min,
- pobranie faktury po numerze KSeF (`invoiceDownload`): **8 req/s, 16/min, 64/h** (zwężony gardło dla odbioru faktur!),
- 429 zawsze z nagłówkiem `Retry-After` i opcjonalnym `X-Error-Format: problem-details`.

**Implikacja dla wspólnot (dziesiątki–setki faktur/mc na NIP):** odbiór kosztowych przez `invoiceDownload` wymaga kolejkowania i retry; lepszy jest `invoiceExport` (paczka faktur):

> „Paczka eksportu zawiera dodatkowy plik z metadanymi faktur w formacie JSON (`_metadata.json`). Zawartość pliku to obiekt z tablicą **invoices**, gdzie każdy element jest obiektem typu **InvoiceMetadata** (taki jak zwracany przez endpoint `POST /invoices/query/metadata`)."

Eksport jest **zaszyfrowany**: request wymaga `encryption.encryptedSymmetricKey` (AES). Metadane faktury zawierają m.in. `invoiceNumber`, `issueDate`, `invoicingDate` (przyjęcie w KSeF), `acquisitionDate` (nadanie numeru KSeF), `permanentStorageDate`, sprzedawcę, `invoicingMode` (Online/Offline), `invoiceType` (Vat/Zal/Kor/Roz/Upr/KorZal/KorRoz/VatPef/VatRr/…).

### 1.6. Schemat faktury FA(3)

> „Faktura w Krajowym Systemie e-Faktur to plik XML o ustalonej strukturze logicznej (obecna nazywa się **FA(3)** i jest opublikowana na stronie ksef.podatki.gov.pl). To, co widzi człowiek, to jej **wizualizacja**" — [technikgospodarkinieruchomosciami.pl, ćwiczenie Weles3](https://technikgospodarkinieruchomosciami.pl/post/faktury-i-dekrety-w-praktyce-cwiczenie-weles3.html) (zapis surowy: `zrodla/weles3-fa3-xml.md`)

---

## 2. Konkurencja — jak opisują integrację KSeF

### 2.1. myWspolnota (portal wspólnot)

Strony: [strona główna](https://mywspolnota.pl/), [dla zarządców](https://mywspolnota.pl/dla-zarzadcow), [FAQ](https://mywspolnota.pl/faq), [cennik](https://mywspolnota.pl/cennik). Zrzuty: `zrodla/mywspolnota-*.md`.

**Moduł KSeF** (FAQ):

> „Tak. myWspolnota posiada **dedykowany moduł obsługi KSeF, umożliwiający pobieranie faktur kosztowych wspólnoty, nadawanie numerów KSeF oraz archiwizację dokumentów zgodnie z wymogami Ministerstwa Finansów**."

> „Jak działa automatyczne księgowanie wyciągów bankowych MT940? Zarządca pobiera plik wyciągu MT940 ze swojego banku i przeciąga go do systemu. Algorytm paruje wpłaty po numerach lokali i subkont, automatycznie rozliczając salda lokali w ułamku sekundy."

**Strona zarządców** (multi-wspólnota):

> „Automatyzacja importu wyciągów bankowych MT940, gotowość na KSeF, integracje z systemami FK (Optima, Symfonia, InsERT) oraz uprawnienia dla pracowników."

> „### Błyskawiczne auto-księgowanie MT940 — Pobierz plik wyciągu MT940 ze swojego banku (PKO, mBank, Santander, ING, Millennium itp.) i upuść go w systemie. myWspolnota automatycznie rozpozna numery subkont i nazwiska, parując wpłaty ze 100% precyzją. Czas księgowania 100 wpłat spada z 4 godzin do 30 sekund."

> „### KSeF 2026 i pełna zgodność z przepisami — System przygotowany na obowiązkowy Krajowy System e-Faktur (KSeF). Automatyczne archiwizowanie dokumentów kosztowych wspólnoty, **pobieranie faktur i rejestr zgodny z przepisami skarbowymi**."

**Eksporty FK** (strona główna — dokładne formaty):

> „Gotowe paczki księgowe eksportujesz bezpośrednio do swojego programu FK: **Comarch Optima (XML), Symfonia (TXT 3.0), InsERT Rewizor (EDI++)** oraz CSV."

Cennik: „od 0,94 zł za lokal"; Pakiet Pełny: do 50 lokali 125 zł/mc, do 150 lokali 299 zł, do 500 lokali 749 zł (netto).

### 2.2. Weles3 (program online dla zarządców)

Dokumentacja: [doc.weles3.pl/ksiegowe/ksef](https://doc.weles3.pl/ksiegowe/ksef/zmiany-pod-ksef.html); zrzuty: `zrodla/weles3-*.md`; **pobrany podręcznik: `zrodla/pliki/weles3-podrecznik-ksef20-cz2.pdf`** („Podręcznik KSeF 2.0 cz. II — Wystawianie i otrzymywanie faktur w KSeF", 1,8 MB).

Konfiguracja przedstartowa (technicznie najbogatszy opis konkurencji):

> „Dla każdego zasobu należy uzupełnić `Dane podatkowe` - będą one używane jako dane sprzedawcy na fakturach `KSeF`."
> „Krytyczną rolę odgrywa tutaj pole `NIP` zasobu - prosimy sprawdzić lub uzupełnić NIPy nieruchomości."
> „Pole `Opcje` > `Wyłączenie wysyłki do KSeF` > zaznaczenie tej opcji powoduje wyłączenie wysyłki `Faktur VAT` do `KSeF`... Nadal będzie można odbierać faktury kosztowe z KSeF."
> „Pole `Miesiąc rozpoczęcia wysyłek do KSeF` > definiuje miesiąc od którego rozpocznie się wysyłka potencjalnych `Faktur VAT` do `KSeF`. **Domyślnie jest od `2026-04`, można ją przesunąć maksymalnie do `2027-01`.** Jeśli w KSeF znajdują się faktury elektroniczne sprzedażowe, to system `Weles 3` będzie wymuszał wysyłkę faktur do KSeF."
> „do `KSeF` trafią tylko i wyłącznie systemowe dokumenty o nazwie `Faktura VAT`. Wielu naszych klientów wystawia `Rachunki` ze zmienioną nazwą na `Faktura` - takie dokumenty nie trafią do `KSeF`."
> „Pole `NIP` > ... pole jest obowiązkowe jeśli odbiorca ma otrzymać fakturę przez KSeF. Inaczej mówiąc, to te pole decyduje czy faktura trafi do KSeF. Z programu można też wystawiać faktury na osoby fizyczne, takich faktury nie trzeba przesyłać do KSeF."
> „Pole `Rola podmiotu trzeciego` ... `Rola 8 - JST odbiorca` ... `Rola 2 - Odbiorca jednostka wewnętrzna` (JW)... Pole `NIP lub IDwew` > dla `JST` podajemy NIP jednostki podległej, dla `JW` wpisujemy `NIP-IDwew` podany przez nabywcę, przykład: `123456789-12345`."

Wizerunek w prasie branżowej ([mieszkanie-i-wspolnota.pl, 4.11.2025](https://mieszkanie-i-wspolnota.pl/artykul/ksef-w-praktyce-zarzadcow-i-ksiegowych-jak-weles3-upraszcza-nowy-obowiazek-i-automatyzuje-procesy)):

> „Umożliwia on bezpośrednie połączenie z KSeF. Faktury są wysyłane i odbierane automatycznie, a dane trafiają wprost do odpowiednich rozliczeń i zestawień księgowych."

> „Dokument nie jest już plikiem, ale zestawem danych, które muszą zostać pobrane przez system, sprawdzone, zaksięgowane i powiązane z odpowiednią nieruchomością." — [artykuł „Ekosystem narzędzi dla zarządców"](https://mieszkanie-i-wspolnota.pl/artykul/ekosystem-narzedzi-dla-zarzadcow-jak-weles3-wprowadza-spojnosc-procesow-ksiegowych-i-administracyjnych-w-erze-ksef)

Weles3 marketingowo łączy: „pobieranie faktur z KSeF, księgowanie dokumentów, kontrola płatności, rozliczenia mediów, import wyciągów bankowych".

### 2.3. OsiedleApp

[strona główna](https://osiedleapp.pl/) (zrzut: `zrodla/osiedleapp-glowna.md`): platforma dla wspólnot/osiedli (zgłoszenia, finanse/rachunki, dokumenty, głosowania, społeczność, rynek usług, KW i udziały; cennik kalkulator „349 zł/mies." dla 30 lokali w wariancie Wspólnota). **Uwaga:** na stronie głównej nie znaleziono deklaracji modułu KSeF ani MT940 — pozycjonowanie bardziej „aplikacja osiedlowa" niż księgowość. Weryfikuj osobne podstrony przed porównaniem ofert.

### 2.4. wOsiedle.pl (kontrolny punkt odniesienia)

[zrzut: `zrodla/wosiedle.md`]:

> „Ilustracja przedstawiająca proces cyfrowego pobierania i zarządzania fakturami z systemu KSeF. **Faktury + Import z KSeF (Certyfikat) + Import z Ksef (Zip file) + Akceptacja faktury** — Zobacz instrukcję (https://wosiedle.pl/instrukcja/finanse/faktury)"

Ciekawy podział techniczny: **import certyfikatem** (bezpośrednio z API) vs **import pliku ZIP** (paczka eksportu z Aplikacji Podatnika). Dwa poziomy integracji w jednym produkcie.

### 2.5. Wspólnoty.app (następca programu „Administrator")

[zrzut: `zrodla/wspolnoty-app.md`]:

> „### Bank i wpłaty — Wyciągi MT940 i **wirtualny numer rachunku dla każdego lokalu**. Wpłaty przypisują się do lokali same, a program uczy się na Twoich przypisaniach."
> „Program w przeglądarce do prowadzenia wspólnot mieszkaniowych: naliczenia, wpłaty, księgowość, KSeF, JPK i rozliczenia mediów w jednym miejscu."

**Wniosek konkurencyjny:** rynkowy standard to zestaw trzech integracji: (1) KSeF — automatyczny odbiór kosztowych + archiwizacja, (2) MT940/subkonta — auto-parowanie wpłat, (3) eksport FK. OsiedleApp nie ma pierwszych dwóch; liderzy (Weles3, myWspolnota, Wspólnoty.app) mają komplet.

---

## 3. Formaty MT940 i CAMT.053

### 3.1. MT940 (Customer Statement Message)

Główne źródło: [artelis.pl — Budowa pliku SWIFT MT940: pola 60F, 61 i 86](https://artelis.pl/artykuly/900454/budowa-pliku-swift-mt940-pola-60f-61-i-86-w-ksiegowosci-firm) (Marcin Kleinert, 14.11.2026; zrzut: `zrodla/mt940-artelis.md`). Dokumentacje banków: **Alior** (struktura eksportu, `pliki/alior-mt940-eksport.pdf`), **BNP Paribas** (`pliki/bnpparibas-mt940.pdf`), mBank (opis MT940 v1.4 — link w §3.3).

> „Mimo rozwoju schematów XML z rodziny ISO 20022 (camt.053), w zdecydowanej większości polskich programów finansowo-księgowych podstawowym, najstabilniej obsługiwanym nośnikiem danych ... pozostaje tekstowy komunikat SWIFT MT940 ... zapisywany najczęściej z rozszerzeniem **.STA, .MT940 lub .TXT**."

Struktura (tagi dwukropkowe; jeden plik = jeden lub wiele wyciągów):

- `:20:` — Transaction Reference Number (do 16 znaków); parser rozpoznaje po nim początek wyciągu.
- `:25:` — identyfikator rachunku: 26-cyfrowy NRB lub IBAN (PL + 26 cyfr), czasem z kodem oddziału po ukośniku.

> „Jeżeli numer w polu `:25:` różni się choćby obecnością spacji od numeru wpisanego w definicji rachunku bankowego w systemie FK, program odmówi automatycznego przypisania wyciągu do rejestru pieniężnego."

- `:28C:` — numer wyciągu/arkusza (np. `00142/001`); kontrola ciągłości numeracji i podwójnego importu.
- `:60F:` — saldo otwarcia: `C|D + RRMMDD + waluta ISO 4217 + kwota` — **separatorem dziesiętnym przecinek, nigdy kropka** (np. `:60F:C261102PLN48250,75`).
- `:61:` — operacja: data waluty, data księgowania (RRMMDD), C/D/RC/DB, kwota, kody (np. kod transakcji ZBP), referencja, data kursu. Wiersz ściśle pozycyjny.
- `:62F:` — saldo zamknięcia; **parowanie 60F + suma 61 = 62F jest podstawową kontrolą importu**.
- `:86:` — opis operacji (tytuł, dane kontrahenta); max 6 wierszy po 65 znaków; **format zależny od banku**:

> „Choć standard SWIFT definiuje sztywno pola :60F:, :61: oraz :62F:, zawartość pola opisowego :86: (maksymalnie 6 wierszy po 65 znaków) została pozostawiona w gestii krajowych izb rozliczeniowych i poszczególnych banków."

Praktyka: strony kodowe (Windows-1250 / ISO 8859-2 / Mazovia / UTF-8) różnią się per bank — to częste źródło „krzaków" przy imporcie.

### 3.2. CAMT.053 (ISO 20022, Bank to Customer Statement)

XML, namespace `urn:iso:std:iso:20022:tech:xsd:camt.053.001.02` … `001.08`; struktura: `Document > BkToCstmrStmt > GrpHdr + Stmt > Bal (saldo otwarcia/zamknięcia) + Ntry (operacje) + NtryDtls/TxDtls` (przykładowy plik: [Goldman Sachs developer docs](https://developer.gs.com/docs/services/transaction-banking/camt-053-uetr-sample-01); opis SWIFT: [Bank of America reference guide CAMT.053](https://images.em.bankofamerica.com/GTS/ISO_20022/ReferenceGuideBanktoCustomerStatement(CAMT.053).pdf)).

W Polsce: **mBank udostępnia CAMT.053.001.08 od 25.04.2025 (tylko rachunki korporacyjne)** w CompanyNet, MultiCash (EBICS), SWIFTNet —
[mBank: opis formatu eksportu wyciągów dziennych CAMT.053.001.08](https://www.mbank.pl/pdf/msp-korporacje/bankowosc-elektroniczna/opis-formatu-pliku-eksportu-wyciagow-dziennych-camt.053.001.08.pdf) (**lokalna kopia: `pliki/mbank-camt053-00108.pdf`**, 0,9 MB).

> „The CAMT.053 Bank to Customer Statement message is used to inform an account owner or authorized party of entries booked to the account and to provide balance information." — [Rabobank, format description CAMT.053](https://media.rabobank.com/asset/c52f6b6c-47b0-43bc-b929-a1f53e8e0819/Format-description-CAMT-053.pdf)

**Dla wspólnot praktycznie:** bankowość masowa (wspólnoty zarządzane przez banki detaliczne) nadal daje MT940/CSV; CAMT.053 jako pierwsze dostają rachunki korporacyjne. Parser warto budować dla obu (wspólny model wewnętrzny: saldo otwarcia → pozycje {data, kwota, znak, kontrahent, tytuł} → saldo zamknięcia).

---

## 4. Eksporty FK (Optima / Symfonia / Rewizor)

### 4.1. Comarch ERP Optima

Źródła: [warstw.ai — Jak zaimportować wyciąg MT940 lub CSV do Optimy i Rewizora](https://warstwai.pl/artykuly/import-wyciagu-mt940-do-optimy-rewizora/) (stan 29.10.2026; zrzut: `zrodla/optima-rewizor-mt940-warstwa.md`); dokumentacja Comarch: [Elektroniczna wymiana danych z bankiem](https://pomoc.comarch.pl/optima/pl/2026/dokumentacja/elektroniczna-wymiana-danych-z-bankiem/), [OPT070 — formaty EWDZ](https://pomoc.comarch.pl/optima/pl/2026/dokumentacja/opt070-formaty-elektronicznej-wymiany-danych-z-bankiem-eksport-import-przelewow/).

- **MT940 wbudowany** (format nieedytowalny): Kasa/Bank → Zapisy kasowe/bankowe → otwarty raport; wybór strony kodowej (Windows 1250, Latin II, Mazovia, ISO 8859-2, UTF-8); zwykle pliki `.STA`; „Możesz też zdecydować, czy program ma wczytać operacje z innych rachunków znajdujących się w tym samym pliku. Kontrahentów Optima rozpoznaje po numerach rachunków."
- **CSV — własny format importu** (Ogólne → Inne → Formaty przelewów): wymagane co najmniej pola *Data dokumentu* i *Kwota płatności*; tylko **jedna linia nagłówka** i **brak stopki** (linia/stopki trzeba z pliku usunąć wcześniej); obsługiwany zapis kwot w groszach; dopasowanie kontrahenta: najpierw po akronimie, potem po numerze rachunku z karty.

### 4.2. Symfonia Finanse i Księgowość (Sage)

Źródła: [Import wyciągów bankowych — pomoc.symfonia.pl](https://pomoc.symfonia.pl/Help/s50/fk50c/-/65707), [Format wyciągów CSV (Repozytorium Dokumentów)](https://pomoc.symfonia.pl/data/rd/ERP/2025/data/format_wyciagow_csv.htm) (zrzut: `zrodla/symfonia-format-csv.md`), [Import wyciągu do Repozytorium Dokumentów](https://finanse.wsparcie.symfonia.pl/hc/pl/articles/40015258340242).

Model: plik wyciągu wchodzi najpierw do **Repozytorium Dokumentów** (Rachunki bankowe → Wyciągi), potem import do FK. Wspierane formaty: MT940 („Zaawansowany import wyciągów bankowych") **oraz CSV z pełną konfiguracją**: rozszerzenia plików, separatory (dziesiętny, tysięcy, pól), kwalifikator tekstu, wiersze nagłówka/stopki (min/max), **regex detekcji nagłówka**, kodowanie (auto-rozpoznanie) i **mapowanie kolumn jako słownik JSON**:

> `{ "O.AccountingDate": "C01", "O.Amount": "C02", "O.ClientAccount": "C03", "O.ContractorAccount": "C04", "O.ContractorAddress": "C05", "O.ContractorName": "C06", "O.Title": "\"Tyt: \" + C07 + C08" }`

Kody kolumn Symfonii (wybór): `O.AccountingDate` (wymagane), `O.Amount` (wymagane), `O.ClientAccount`, `O.ClientReference` („Unikalny numer referencyjny z przelewu. Np.: SYMF0000012345"), `O.ContractorAccount/Name/Address`, `O.Currency`, `O.CurrencyDate`, `O.Description`, `O.OperationCode`, `O.OperationCodeGVC`, `O.BankReference`. **Eksporter z systemu zarządcy powinien produkować te kody 1:1** (myWspolnota deklaruje „Symfonia TXT 3.0").

### 4.3. Rewizor GT (InsERT)

Źródło: [InsERT GT — Jak wczytać wyciąg MT 940?](https://www.insert.com.pl/dla_uzytkownikow/e-pomoc_techniczna/1497,insert-gt-%E2%80%93-jak-wczytac-wyciag-mt-940.html) (akt. 15.12.2023; zrzut: `zrodla/insert-rewizor-mt940.md`).

> „W programie przejść do modułu **Finanse – Homebanking**. W module Homebanking wybrać odpowiedni Rachunek bankowy, a następnie kliknąć przycisk **Wczytaj wyciąg bankowy**... wybrać odpowiedni **Parser wyciągów MT 940** oraz **Stronę kodową**. Informacje o parserze oraz stronie kodowej danego wyciągu uzyskają Państwo w banku... Jeśli wyciąg nie posiada dedykowanego parsera, to można posłużyć się tzw. **Parserem ogólnym**, który współpracuje z większością plików MT 940."

Lista parserów per bank: [InsERT — parsery MT940](https://www.insert.com.pl/dla_uzytkownikow/e-pomoc_techniczna/2668%2cinsert-gt-lista-obslugiwanych-parserow-mt940.html); wbudowany moduł Homebanking pozwala też „automatyczne rozliczanie rozrachunków". Trzecie parsery np. [ISS Homebanking GT](https://www.iss.com.pl/oprogramowanie/homebankinggt/) czy [emSzmal](https://www.emszmal.pl/index.php?zobacz=import_wyciagow_bankowych_subiekt_gt).

**Porównanie:** Optima = MT940 z pudełka + elastyczny CSV; Symfonia = konfigurowalne mapowanie CSV (JSON) + MT940; Rewizor = MT940 przez parsery per bank. Eksporter z naszego systemu powinien dać: **Optima XML (eksport zapisów), Symfonia TXT 3.0 / CSV, Rewizor EDI++, plus surowy CSV** — dokładnie ten zestaw deklaruje myWspolnota (§2.1).

---

## 5. Subkonta wirtualne IBAN — jak działają technicznie

### 5.1. Ramka regulacyjna

**EBA, Report on virtual IBANs (EBA/Rep/2024/08, maj 2024)** — **lokalna kopia: `zrodla/pliki/eba-report-virtual-ibans-2024.pdf`** (0,6 MB); [strona EBA](https://www.eba.europa.eu/sites/default/files/2024-05/612f03de-965a-4157-b638-1b4c5b081f87/EBA%20Report%20on%20virtual%20IBANs.pdf):

> „There is currently **no legal definition of vIBANs at EU level**, and no uniform understanding across NCAs and the industry of what vIBANs are."

Raport opisuje use-casy (własny wIBAN banku, wIBAN wydawany przez PSP partnerskiego, przekierowanie na rachunek w innym kraju — ryzyka AML; por. też [raport ACPR/TRACFIN](https://acpr.banque-france.fr/system/files/2026-04/20260422_ACPR_TRACFIN_report_vIBAN.pdf) o vIBAN-ach z kodem kraju innym niż kraj rachunku głównego).

### 5.2. Mechanika numery (PKO BP)

[PKO BP — Rachunki Wirtualne](https://www.pkobp.pl/korporacje/biezaca-dzialalnosc/rachunki-wirtualne) (zrzut: `zrodla/pko-rachunki-wirtualne.md`):

> „Format rachunku wirtualnego wygląda następująco: **CC OOOO OOOO RRRR NNNN NNNN NNNN**, gdzie:
> - **CC** – liczba kontrolna wyliczona na podstawie pozostałych 24 cyfr rachunku. Dzięki temu numer rachunku jest akceptowany w całym polskim systemie bankowym (format NRB)
> - **OOOO OOOO** – numer rozliczeniowy banku, który Ci wskażemy
> - **RRRR** – nadany przez nas Twój identyfikator, dzięki któremu: wiemy, że jest to rachunek wirtualny; potrafimy powiązać rachunek wirtualny z Twoim rachunkiem bieżącym
> - **NNNN NNNN NNNN** – zmienna część rachunku, którą możesz dowolnie zmienić, np. umieścić w niej numer faktury lub numer ewidencyjny kontrahenta"

> „Ile cyfr rachunku wirtualnego mogę określić samodzielnie? Możesz zarządzać **12 ostatnimi cyframi** rachunku... Przekazujemy Ci numery rachunków wirtualnych wraz z informacją o otrzymanej płatności. Dzięki temu możesz automatycznie zidentyfikować płatnika lub płatność w systemie finansowo-księgowym firmy."

Kluczowa cecha: **nie ma osobnych kont** — wpłata księgowana jest na jeden rachunek bieżący, a bank raportuje (pliki do systemu FK) mapę: numer wirtualny + kwota + płatnik. Lista docelowych klientów PKO BP obejmuje wprost **wspólnoty mieszkaniowe**.

### 5.3. ING SIMP + IBANATOR (dla wspólnot)

[ING — Przewodnik po usłudze SIMP dla wspólnot mieszkaniowych](https://www.ing.pl/_fileserver/item/i0t180k) (zrzut: `zrodla/ing-simp-wspolnoty.md`) i **ING IBANATOR — manual Zarządcy** (`zrodla/pliki/ing-ibanator-manual.pdf`, 0,4 MB):

> „**IBANator służy do generowania spełniających standard NRB numerów rachunków wirtualnych, zawierających kod SIMP zarządcy i kod wspólnoty mieszkaniowej.**" — [ING IBANATOR manual](https://www.ing.pl/_fileserver/item/exdlniq)

> „Nie musisz nam przekazywać utworzonych rachunków, jakie będziesz dystrybuować Twoim mieszkańcom. **Identyfikacja płatności przychodzących od Twoich mieszkańców odbywa się na podstawie numeru rozliczeniowego oraz Twojego identyfikatora usługi SIMP.**"

> „Pobierz bieżące raporty SIMP, które udostępnimy Ci **codziennie o godzinie 23:50** na ekranie SIMP - Pliki do pobrania."

Czyli architektura ING: zarządca (biuro) ma **kod SIMP**, każda wspólnota ma **kod**, rachunek wirtualny = bank rozliczeniowy ING + kod SIMP + kod wspólnoty + część identyfikująca lokal. Bank rozpoznaje wpłatę bez rejestracji rachunków i co noc (23:50) wystawia raport dopasowań. IBANATOR (program zarządcy lub arkusz) generuje numery offline — bank nie musi ich znać z góry.

### 5.4. Jak to spina się z importem danych (wzorzec produktowy)

1. Generowanie subkont: kod SIMP zarządcy + kod wspólnoty + nr lokalu (lub zmienne 12 cyfr pod nr faktury/nr ewidencyjny).
2. Numer wirtualny trafia do zawiadomienia/naliczenia dla mieszkańca (i do kodu QR płatności — standard Rekomendacji ZBP, patrz myWspolnota §2.1).
3. Wpłata ląduje na rachunku bieżącym wspólnoty; bank w pliku (MT940 — numer wirtualny w polu `:25:`/:86: lub raporcie SIMP/„plików z płatnościami") zwraca parę: **numer wirtualny → kwota → data**.
4. System parsuje numer wirtualny (kody SIMP/wspólnota/lokal) → automatyczna dekretacja na lokal bez tytułu przelewu — dokładnie to deklarują myWspolnota („paruje wpłaty po numerach lokali i subkont") i Wspólnoty.app („wirtualny numer rachunku dla każdego lokalu. Wpłaty przypisują się do lokali same").

**Zaleta vs tytuł przelewu:** mieszkaniec może zapisać numer raz w banku i płacić stałym zleceniem; identyfikacja nie zależy od tego, co wpisze w tytule.

---

## 6. Pobrane pliki (lokalne kopie, `zrodla/pliki/`)

| Plik | Rozmiar | Źródło |
|---|---|---|
| ksef-openapi-v2.json | 752 KB | https://api.ksef.mf.gov.pl/docs/v2/openapi.json (OpenAPI KSeF 2.0) |
| ksef-szkolenie-wspolnoty.pdf | 3,1 MB | https://ksef.podatki.gov.pl/media/hb0mye13/ksef-szkolenia-dla-branzy-wspolnoty-spoldzielnie-ias-olsztyn.pdf (MF: wspólnoty/spółdzielnie — status w KSeF) |
| ksef-szkolenie-wspolnoty-v2.pdf | 3,1 MB | https://ksef.podatki.gov.pl/media/tc0llsyo/ksef-20-szkolenia-dla-branzy-wspolnoty-i-spoldzielnie-mieszkaniowe-ogrodki-dzialkowe.pdf (MF: wystawianie i odbieranie faktur) |
| weles3-podrecznik-ksef20-cz2.pdf | 1,7 MB | https://doc.weles3.pl/ksiegowe/ksef/podrecznik-ksef-20-cz-ii-wystawianie-i-otrzymywanie-faktur-w-ksef-20260209.pdf |
| mbank-camt053-00108.pdf | 0,9 MB | https://www.mbank.pl/pdf/msp-korporacje/bankowosc-elektroniczna/opis-formatu-pliku-eksportu-wyciagow-dziennych-camt.053.001.08.pdf |
| alior-mt940-eksport.pdf | 0,8 MB | https://www.aliorbank.pl/dam/jcr:8e7bf063-b024-4578-a0db-920a4e7bca62/eksport_struktura_plikow.pdf (struktura plików eksportu: MT940, wymagalność pól) |
| bnpparibas-mt940.pdf | 0,2 MB | https://www.bnpparibas.pl/_fileserver/item/1504995 (opis wyciągu MT940 BNP) |
| ing-ibanator-manual.pdf | 0,4 MB | https://www.ing.pl/_fileserver/item/exdlniq (IBANATOR — manual Zarządcy) |
| eba-report-virtual-ibans-2024.pdf | 0,6 MB | https://www.eba.europa.eu/sites/default/files/2024-05/612f03de-965a-4157-b638-1b4c5b081f87/EBA%20Report%20on%20virtual%20IBANs.pdf |

Nieudane: przewodnik Citi Handlowy MT940 (WAF zwraca gzip z błędem HTML) — temat pokryty przez Alior/BNP/artelis.

## 7. Surowe zrzuty stron (`zrodla/`)

`ksef-etapy-wdrozenia.md`, `ksef-od-kiedy.md`, `ksef-zakres-obowiazkowego.md`, `ksef-api-glowna.md`, `ksef-api-github-changelog.md`, `mywspolnota-glowna.md`, `mywspolnota-dla-zarzadcow.md`, `mywspolnota-faq.md`, `weles3-zmiany-pod-ksef.md`, `weles3-ksef-praktyka.md`, `weles3-ekosystem-ksef.md`, `weles3-fa3-xml.md`, `osiedleapp-glowna.md`, `wosiedle.md`, `wspolnoty-app.md`, `mt940-artelis.md`, `symfonia-format-csv.md`, `optima-rewizor-mt940-warstwa.md`, `insert-rewizor-mt940.md`, `pko-rachunki-wirtualne.md`, `ing-simp-wspolnoty.md`.

## 8. Otwarte kwestie / co zweryfikować dalej

- Środowiska KSeF: przed budową integracji sprawdzić bieżący build API na `api.ksef.mf.gov.pl` i `api-changelog.md` (MF zmienia wersję co ~4–6 tygodni; PR-build ≠ specyfikacja produkcyjna).
- Camt.053: dopytać banki wspólnot (detaliczne: PKO/mBank/Santander/ING/Millennium) o realną dostępność dla rachunków wspólnot — obecnie potwierdzona tylko dla korporacyjnych mBank.
- Eksport FK: dokładne układy plików „Optima XML" / „Symfonia TXT 3.0" / „EDI++" potwierdzić na plikach wzorcowych (do pobrania od integratorów, np. emSzmal/KTSoft konwertery).
