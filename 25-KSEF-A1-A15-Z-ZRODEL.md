# KSeF 2.0 — odpowiedzi na listę kontrolną A1–A15 (wyciąg ze źródeł lokalnych)

Źródła (lokalne kopie w `zrodla/pliki/`):
- **W3** = `weles3-podrecznik-ksef20-cz2.pdf` (Podręcznik KSeF 2.0 cz. II, stan prawny 1.02.2026) — cytuję rozdz./stronę
- **SZ1** = `ksef-szkolenie-wspolnoty.pdf` (MF: status w KSeF — wspólnoty/spółdzielnie/ROD)
- **SZ2** = `ksef-szkolenie-wspolnoty-v2.pdf` (MF: wystawianie i odbieranie faktur — wspólnoty/spółdzielnie/ROD)
- **OAS** = `ksef-openapi-v2.json` (KSeF API v2.10.1, build 2.10.1-pr-20261202.1) — cytuję endpoint/schemat

Uwaga metodyczna: lista A1–A15 nie istnieje jako plik w repo — numeracja poniżej odpowiada tematycznie kolejności z polecenia (autoryzacja/tokeny/uprawnienia → HWM → limity odbioru → kody błędów → DEMO → tokeny po 31.12.2026 → kody QR → offline/awaria).

---

## A1. Kolejność autoryzacji (uwierzytelnienie w API)

Wymagana sekwencja kroków (OAS, tag „Uzyskiwanie dostępu”):

1. `POST /auth/challenge` — „Generuje unikalny challenge wymagany w kolejnym kroku operacji uwierzytelnienia” (limit 60 req/s).
2. Wybór metody:
   - `POST /auth/ksef-token` — „Token KSeF wraz z timestampem z challenge'a (format `token|timestamp`) powinien zostać zaszyfrowany dedykowanym kluczem publicznym; algorytm **RSA-OAEP (SHA-256)**, timestamp = milisekundy Unix”.
   - `POST /auth/xades-signature` — „Uwierzytelnienie za pomocą dokumentu XML podpisanego podpisem elektronicznym XAdES” (schematy auth v2.0 / v2.1).
3. `GET /auth/{referenceNumber}` (rev2: `GET /auth/rev2/...`; stary endpoint wycofany 15.06.2027) — odpytywanie statusu uwierzytelniania.
4. `POST /auth/token/redeem` — „Pobiera parę tokenów (access token i refresh token)… **Tokeny można pobrać tylko raz**”.
5. `POST /auth/token/refresh` — nowy access token na podstawie ważnego refresh tokena.

Klucz publiczny MF do zaszyfrowania tokenu: `GET /security/public-key-certificates` (usage **KsefTokenEncryption**; drugi typ — **SymmetricKeyEncryption** — do szyfrowania klucza AES faktur w sesji wsadowej).

## A2. Metody uwierzytelniania (poziom człowieka/podmiotu)

SZ2, sl. 23 i 42; W3 rozdz. 1.5 KROK 2 (str. 14–15):
- Węzeł Krajowy (w tym mObywatel, mojeID — bankowość elektroniczna, Profil Zaufany, e-dowód), podpis kwalifikowany „z atrybutem NIP lub PESEL”, podpis kwalifikowany „bez atrybutu”, pieczęć kwalifikowana, **token**, **certyfikat KSeF**.
- Podmiot niebędący osobą fizyczną (np. wspólnota mieszkaniowa): pieczęć kwalifikowana **lub** ZAW-FA wyznaczające osobę fizyczną (W3 str. 14–15; SZ1 sl. 23).
- Enum metod w sesjach (OAS, `GET /auth/sessions`): `Token`, `TrustedProfile`, `InternalCertificate`, `QualifiedSignature`, `QualifiedSeal`, `PersonalSignature`, `PeppolSignature`, `XadesSignature`, `NationalNode`.

## A3. Tokeny KSeF (generowanie, statusy, ważność)

OAS, tag „Tokeny KSeF”:
- `POST /tokens` — token „zwracany tylko raz”; aktywny od statusu `Active`; generowany tylko w kontekście NIP lub identyfikatora wewnętrznego; **od 01.01.2027 ważny 90 dni od wygenerowania**.
- Pierwszy token tylko po uwierzytelnieniu **Węzłem Krajowym lub XAdES**; kolejne można generować w sesji tokenowej (`POST /tokens/rev2`).
- `POST /tokens/rev2` (dostępny od 01.01.2027): kontrolowany okres ważności — `validFrom` ≤ 60 dni po inicjacji, `validTo` ≤ 365 dni po `validFrom` (domyślnie 90 dni); statusy `NotYetActive`, `Active`, `AwaitingApproval`, `ApprovalExpired` (→ `Revoked`), `Expired` (→ `Revoked`), `Revoked`.
- Statusy/operacje: `GET /tokens/rev2/{referenceNumber}`, `POST /tokens/{referenceNumber}/approve` (zatwierdzenie tokenu w statusie `AwaitingApproval` — dotyczy tylko tokenów z rev2 wygenerowanych po auth tokenem), `DELETE /tokens/{referenceNumber}` (unieważnienie).
- Limit: `GET /limits/context` → `tokens.maxTokens = 100` (błąd 26006 „Osiągnięto limit tokenów w kontekście”).
- Błędy tokenowe (OAS, tablice ExceptionCode): 26001 „Nie można nadać tokenowi uprawnień których nie posiadasz”, 26002 „Nie można wygenerować tokena dla obecnego typu kontekstu”, 26004 „Status tokena nie pozwala na wykonanie operacji”, 26005 „Brak możliwości zatwierdzenia tokena dla wykorzystanego sposobu uwierzytelnienia”.

## A4. Uprawnienia (właścicielskie, ZAW-FA, nadawanie przez API)

- **Uprawnienie właścicielskie**: „przypisane domyślnie, systemowo do identyfikatora NIP podatnika” (SZ1 sl. 26–27; SZ2 analogicznie).
- Podmiot niebędący osobą fizyczną (wspólnota/spółdzielnia/ROD): z pieczęcią kwalifikowaną z NIP korzysta z uprawnień właścicielskich bez zgłoszeń w US; bez pieczęci składa **ZAW-FA** (w ZAW-FA tylko jedna osoba „z pełnią uprawnień”; kolejne dodaje elektronicznie ta pierwsza osoba); ZAW-FA papierowo (osobiście/poczta) lub elektronicznie (e-Urząd Skarbowy/e-doręczenia, podpis elektroniczny) — SZ1 sl. 27–30; W3 str. 14–15 (KROK 1).
- Nadawanie przez API (OAS, tag „Uprawnienia”): `POST /permissions/persons/grants`, `POST /permissions/entities/grants`, `POST /permissions/authorizations/grants`, `POST /permissions/indirect/grants` („nadanie uprawnień w sposób pośredni”), `POST /permissions/subunits/grants` (administrator podmiotu podrzędnego), `POST /permissions/eu-entities/{administration/}grants`; odebranie: `DELETE /permissions/common/grants/{permissionId}` i `DELETE /permissions/authorizations/grants/{permissionId}`; status operacji: `GET /permissions/operations/{referenceNumber}`; zapytania: `POST /permissions/query/{personal,persons,entities,authorizations,subunits,eu-entities}/grants`, `GET /permissions/query/entities/roles`, `POST /permissions/query/subordinate-entities/roles`.
- Uprawnienia per operacja (OAS, enum przy tokenach/endpointach): `InvoiceRead`, `InvoiceWrite`, `Introspection`, `PefInvoiceWrite`, `EnforcementOperations`, `CredentialsManage`, `CredentialsRead`, `CollectiveIdentifierManage`.
- Jednostki wewnętrzne/podległe: identyfikator `IDWew` w części `Podmiot3/DaneIdentyfikacyjne` struktury FA(3) — „Warunkiem poprawnego działania modelu uprawnień… jest każdorazowe wskazanie unikalnego identyfikatora” (W3 rozdz. 2.2.5, str. 41–42; uprawnienia do faktur „dotyczących danego pracownika/jednostki” — W3 2.15, str. 63–64).

## A5. Środowiska: TEST / DEMO (przedprodukcyjne) / PROD

W3 rozdz. 3.2 (str. 65–66); adresy wg `ksef.podatki.gov.pl` (kopia: README §1.2):
- **TEST** (`api-test.ksef.mf.gov.pl/v2`): od 30.09.2025, nadal dostępny po 1.02.2026; publiczny — „należy używać zanonimizowanych danych… nie należy używać rzeczywistych numerów NIP i PESEL”; dopuszczalny samodzielnie wygenerowany certyfikat będący odpowiednikiem kwalifikowanego; dokumenty bez skutków prawnych.
- **DEMO (przedprodukcyjne)** (`api-demo.ksef.mf.gov.pl/v2`): „opiera się o faktyczne dane uwierzytelniające, zgodne z rejestrem informacji o właścicielach firm”; logowanie wymaga „faktycznych uprawnień, analogicznych jak dla środowiska produkcyjnego”; testowanie nie jest dostępne publicznie; „działanie… jest analogiczne do docelowego systemu produkcyjnego z tą różnicą, że wystawione dokumenty… nie wywołują skutków prawnych”; **nadal dostępne po 1.02.2026**.
- **PROD** (`api.ksef.mf.gov.pl/v2`): od 1.02.2026, pełnoprawne faktury; **„Niedopuszczalne jest przesyłanie faktur testowych do środowiska produkcyjnego”** (ryzyko art. 108 ustawy — obowiązek zapłaty podatku).

## A6. HWM (High Water Mark — `PermanentStorageHwmDate`)

OAS (schema `QueryInvoicesMetadataResponse`, `InvoiceExportStatusResponse`, `POST /invoices/query/metadata`, `POST /invoices/exports`):
- Pole `permanentStorageHwmDate` — „Dotyczy wyłącznie zapytań filtrowanych po typie daty **PermanentStorage**. Jeśli zapytanie dotyczyło najnowszego okresu, wartość…” = najpóźniejsza data trwałego zapisu, dla której wyniki są kompletne; przy eksportach pełni rolę markera uciętej paczki (przyrostowe pobieranie).
- Parametr wejściowy `restrictToPermanentStorageHwmDate` (boolean): „Gdy `true`, system ogranicza filtrowanie tak, aby `dateRange.to` nie przekraczało `PermanentStorageHwmDate`; gdy `null/false`, filtrowanie może wykraczać poza HWM”.
- Błędy związane z HWM: **21183** (metadata) i **420** (eksport): „Zakres filtrowania wykracza poza dostępny zakres danych — Parametr `dateRange.from` jest późniejszy niż `PermanentStorageHwmDate` przy włączonym `restrictToPermanentStorageHwmDate`”.
- Typy dat: enum `InvoiceQueryDateType` = `Issue`, `Invoicing`, `PermanentStorage`. Dla pobierania przyrostowego MF zaleca wyłącznie `PermanentStorage` + sortowanie Asc.

## A7. Limity API — odbiór faktur (rate limits)

`GET /rate-limits` (OAS; wartości z przykładu):
| Grupa | req/s | req/min | req/h |
|---|---|---|---|
| `invoiceMetadata` (`POST /invoices/query/metadata`) | 8 | 16 | 20 |
| `invoiceExport` (`POST /invoices/exports`) | 8 | 16 | 20 |
| `invoiceExportStatus` | 10 | 60 | 600 |
| `invoiceDownload` (`GET /invoices/ksef/{ksefNumber}`) | **8** | **16** | **64** |
| `sessionInvoiceList` | 10 | 20 | 200 |
| `invoiceStatus` | 30 | 120 | 1200 |
| `sessionMisc` (UPO) | 10 | 120 | 1200 |
| `invoiceSend` | 10 | 30 | 180 |
| `anonymous` (QR/anonimowy dostęp) | 60 | – | – |

- 429 zawsze opisuje tabelą limitów grupy (np. przy `POST /invoices/exports` 429: „10/60/600, grupa invoiceExportStatus”); błędy zwracane w formacie Problem Details przy nagłówku `X-Error-Format: problem-details`.
- **Gardło odbioru**: pojedyncze pobranie faktury = max **64/h** na kontekst → dla masowego odbioru kosztowych zalecany eksport paczek (`invoiceExport`), nie pętla po `GET /invoices/ksef/...` (W3 nie opisuje; wniosek z OAS — patrz A9).

## A8. Limity kontekstu i sesji (jakościowe)

- `GET /limits/context` (przykład): `onlineSession`/`batchSession`: `maxInvoiceSizeInMB=1`, `maxInvoiceWithAttachmentSizeInMB=3`, `maxInvoices=10000`; `collectiveIdentifier.maxInvoices=500`; `tokens.maxTokens=100`. Analogicznie `GET /limits/subject` i `GET /certificates/limits` (limity certyfikatów; błędy 25006/25007).
- W3 str. 67–68 (rozdz. 3.3): sesja interaktywna — max rozmiar pliku 1 MB, brak załączników (poza korektą techniczną); sesja wsadowa — 1 MB / 3 MB z załącznikiem, **max 10 000 faktur w sesji**, **max 50 paczek ZIP po max 100 MB** każda; załączniki możliwe tylko w sesji wsadowej.
- Eksport (OAS `POST /invoices/exports`): max **10 równoczesnych eksportów** w kontekście (błąd 21182), limit paczki **10 000 faktur lub 1 GB skompresowanych danych**; plik `_metadata.json` nie wlicza się do limitów.
- Identyfikator zbiorczy: „dla co najmniej dwóch faktur… jednego odbiorcy” (SZ1 sl. 11); max 500 faktur (OAS); błędy 71001–71005.

## A9. Scenariusz odbioru faktur (API) i pobieranie przyrostowe

OAS:
1. `POST /invoices/query/metadata` (wymaga `InvoiceRead`) — metadane z filtrami; „Limit techniczny: ≤ 10 000 rekordów na zestaw filtrów, po osiągnięciu `isTruncated=true`” + algorytm stronnicowania (`hasMore`/`isTruncated`/`pageOffset`); „Do scenariusza przyrostowego należy używać daty PermanentStorage oraz kolejność sortowania Asc”.
2. `POST /invoices/exports` → asynchroniczna, **zaszyfrowana** paczka (wymaga `encryption.encryptedSymmetricKey` — AES); paczka zawiera faktury `{ksefNumber}.xml` + `_metadata.json` (obiekty `InvoiceMetadata`).
3. `GET /invoices/exports/{referenceNumber}` — status eksportu (link do paczki).
4. Pojedynczo: `GET /invoices/ksef/{ksefNumber}`; błąd **21165**: „Faktura o podanym numerze KSeF nie jest jeszcze dostępna [do pobrania]. Spróbuj ponownie później”; 21164 „nie istnieje”.
- KSeF **nie wysyła powiadomień** o nowej fakturze — program musi odpytywać (W3 rozdz. 6.4, str. 98; SZ1/SZ2 Q&A: „KSeF nie wysyła powiadomień”).
- Sprzedawca nie widzi, czy nabywca pobrał fakturę (W3 6.5, str. 98); nabywca nie może odrzucić faktury (W3 6.3, str. 97) — dostępne będą funkcje ukrycia/zgłoszenia faktury scamowej (wdrożone kilka miesięcy po starcie produkcyjnym).

## A10. Kody błędów z OpenAPI z opisami (ExceptionCode)

OAS — tablice błędów per endpoint (łącznie 57 unikalnych kodów; pełna lista w specyfikacji, tagi per grupa):

**Uwierzytelnianie/podpis**: 21001 „Nieczytelna treść”; 21111 „Nieprawidłowe wyzwanie autoryzacyjne”; 21115 „Nieprawidłowy certyfikat”; 21117 „Nieprawidłowy identyfikator podmiotu dla wskazanego typu kontekstu”; 21301 „Brak autoryzacji” (m.in. „Tokeny… zostały już pobrane”, „Status uwierzytelniania nie pozwala…”, „Token KSeF został unieważniony”); 21304 „Brak uwierzytelnienia”; 21308 „Próba wykorzystania metod autoryzacyjnych osoby zmarłej”; 21406 „Konflikt podpisu i typu uwierzytelnienia”; 9101 „Nieprawidłowy dokument”; 9102 „Brak podpisu”; 9103 „Przekroczona liczba dozwolonych podpisów”; 9105 „Nieprawidłowy podpis”.

**Sesje/wysyłka**: 21155 „Przekroczono dozwoloną liczbę faktur w sesji”; 21157 „Nieprawidłowy rozmiar części pakietu”; 21161 „Przekroczono dozwoloną liczbę części pakietu”; 21173 „Brak sesji o wskazanym numerze referencyjnym”; 21180 „Status sesji nie pozwala na wykonanie operacji”; 21184 „Sesja tymczasowo niedostępna” („Trwają prace serwisowe… Spróbuj ponownie później lub otwórz nową sesję”); 21205 „Pakiet nie może być pusty”; 21208 „Czas oczekiwania na requesty upload lub finish został przekroczony”; 21217 „Nieprawidłowe kodowanie znaków”; 21401 „Dokument nie jest zgodny ze schemą (xsd)”; 21402 „Nieprawidłowy rozmiar pliku”; 21403 „Nieprawidłowy skrót pliku”; 21470 „Przesłany identyfikator klucza jest nieznany lub wskazuje na wycofany klucz”.

**Korekta techniczna**: 21166 „Korekta techniczna niedostępna”; 21167 „Status faktury nie pozwala na korektę techniczną”.

**Odbiór/eksport/UPO**: 21164 (nie istnieje), 21165 (jeszcze niedostępna), 21175 „Wynik zapytania… nie istnieje”; 21178 „Nie znaleziono UPO dla podanych kryteriów”; 21181 „Nieprawidłowe żądanie eksportu faktur”; 21182 „Osiągnięto limit trwających eksportów”; 21183 — patrz A6 (HWM); 21418 „Przesłany token kontynuacji ma nieprawidłowy format”.

**Certyfikaty (25xxx)**: 25001–25011, m.in. 25004 „Niepoprawny format CSR lub niepoprawny podpis CSR”, 25006 „Osiągnięto limit możliwych do złożenia wniosków certyfikacyjnych”, 25007 „Osiągnięto limit dopuszczalnej liczby posiadanych certyfikatów”, 25009 „Nie można odwołać… jest już odwołany, zablokowany lub nieważny”.

**Identyfikatory zbiorcze (71xxx)**: 71001 „Faktura o podanym identyfikatorze nie istnieje”; 71002 „Faktura jest już przypisana do maksymalnej liczby Identyfikatorów Zbiorczych”; 71004 „Faktury mają różnych sprzedawców”; 71005 „Powtórzony numer KSeF w żądaniu”.

## A11. Kody STATUSU faktury i sesji (InvoicingMode/status tabel)

OAS, schema `InvoiceStatusInfo` (status faktury w sesji):
| Kod | Znaczenie | Extensions |
|---|---|---|
| 100 | Faktura przyjęta do dalszego przetwarzania | – |
| 150 | Trwa przetwarzanie | – |
| 200 | Sukces | – |
| 405 | Przetwarzanie anulowane z powodu błędu sesji | – |
| 410 | Nieprawidłowy zakres uprawnień | – |
| 415 | Brak możliwości wysyłania faktury z załącznikiem | – |
| 430 | Błąd weryfikacji pliku faktury | – |
| 435 | Błąd odszyfrowania pliku | – |
| **440** | **Duplikat faktury** | `originalSessionReferenceNumber`, `originalKsefNumber` |
| 450 | Błąd weryfikacji semantyki dokumentu faktury | – |
| 500 | Nieznany błąd ({statusCode}) | – |
| 550 | Operacja została anulowana przez system („Spróbuj ponownie”) | – |

Duplikat 440: „Duplikat faktury. Faktura o numerze KSeF: … została już prawidłowo przesłana do systemu w sesji: …”. Mechanizm duplikatów w KSeF 2.0 — weryfikacja po (NIP sprzedawcy, P_2, RodzajFaktury), unikalność w horyzoncie 10 lat (W3 rozdz. 3.4, str. 69).

Statusy **sesji** (OAS, `SessionStatusResponse`→`StatusInfo`): wsadowa: 100 rozpoczęta, 150 przetwarzanie, 200 przetworzona pomyślnie, 405 błąd weryfikacji elementów paczki, 415 błąd odszyfrowania klucza, 420 „Przekroczony limit faktur w sesji”, 430 błąd dekompresji, 435 błąd odszyfrowania części archiwum, 440 „Sesja anulowana” („Przekroczono czas wysyłki” / „Nie przesłano faktur”), 445 „brak poprawnych faktur”, 500 nieznany; interaktywna: 100 otwarta, **170 zamknięta**, 200 przetworzona pomyślnie, 415, 440, 445. Sesja ma `validUntil` — po upływie zamyka się automatycznie.

## A12. Status tokenów po 31.12.2026

- SZ2, sl. 23 i 42: metody uwierzytelnienia — „**Token (metoda dostępna do końca 2026 r.)**” oraz „**Certyfikat KSeF (docelowo ma zastąpić token)**”.
- OAS: sam endpoint tokenu NIE jest twardo wyłączany z końcem 2026 — zamiast tego następuje rewizja: `POST /tokens`/`GET /tokens`/`GET /tokens/{ref}` mają `x-sunset: 2027-09-30` („operacja jest przestarzała i zostanie wycofana 30.09.2027; zastępuje ją rev2”), a **`/tokens/rev2` staje się dostępne od 01.01.2027**; „Token wygenerowany od 01.01.2027 jest ważny przez 90 dni od momentu wygenerowania” (w rev2 maks. 365 dni przez `validTo`).
- Wniosek integracyjny: po 31.12.2026 integrator przechodzi na `/tokens/rev2` (z kontrolowanym okresem ważności i zatwierdzaniem `AwaitingApproval`) i równolegle przygotowuje **certyfikaty KSeF** (`/certificates/enrollments`, `POST /certificates/retrieve`, `POST /certificates/{serial}/revoke`, limit 25007), bo MF deklaruje, że certyfikat docelowo zastępuje token. Daty „31.12.2026” w samej specyfikacji OpenAPI nie ma — pochodzi ze szkoleń MF (SZ2 sl. 23/42).
- KSeF 1.0 (stary system/tokeny 1.0) został trwale wyłączony 01.02.2026 (README §1.1 wg etapy-wdrozenia).

## A13. Kody QR (KOD I / KOD II, wyróżnik, potwierdzenie transakcji)

W3 rozdz. 5.4 (str. 83–87), 5.5 (87–90), 5.6 (90), 5.7 (91–95); SZ1/SZ2 sl. 56:
- Obowiązek: faktura użyta/udostępniona **poza KSeF** musi być opatrzona kodem weryfikującym; ONLINE → **jeden kod (KOD I)** z numerem KSeF pod kodem; OFFLINE i nieprzesłana do KSeF → **dwa kody**: „OFFLINE” (KOD I) i „CERTYFIKAT” (KOD II). Norma **ISO/IEC 18004:2024**; kody generowane lokalnie w narzędziu fakturującym.
- **KOD I** (ONLINE lub OFFLINE) — dostęp do faktury i weryfikacja danych; składa się z: adresu zasobu oprogramowania interfejsowego (wg jego specyfikacji), daty wystawienia (P_1), NIP sprzedawcy, **wyróżnika faktury**.
- **KOD II** (tylko OFFLINE) — weryfikacja tożsamości wystawcy; „Do wygenerowania tego kodu niezbędne jest posiadanie **certyfikatu KSeF (typu 2)**”; elementy: adres zasobu, typ+wartość identyfikatora kontekstu, NIP sprzedawcy, identyfikator certyfikatu, wyróżnik — wszystko podpisane certyfikatem; API pozwala po zeskanowaniu sprawdzić, „czy certyfikat istnieje, czy jest aktywny i czy właściciel ma uprawnienia” (W3 5.6).
- **Wyróżnik faktury** = „skrót faktury”: unikalny ciąg na podstawie skrótu kryptograficznego XML 256-bit (rodzina SHA2).
- **Dostęp dwuetapowy** (po QR, bez logowania): krok 1 skan → podstawowe dane (nr KSeF, NIP sprzedawcy, data wystawienia, skrót, data nadania nr, typ schemy, tryb, zgodność dokumentu); krok 2 dane dostępowe: P_2 (nr faktury nadany przez podatnika), identyfikator nabywcy lub informacja o braku, P_15 (kwota należności ogółem) → pobranie XML/PDF. **Po kilkukrotnym podaniu błędnych danych — czasowa blokada na poziomie skrótu faktury (SHA256)** (W3 5.5).
- **Dostęp anonimowy** (bez QR, § 8 rozporządzenia): nr KSeF + P_2 + identyfikator nabywcy + imię/nazwisko lub nazwa nabywcy + P_15 (W3 5.7); usługa dostępna z Aplikacji Podatnika przed logowaniem.
- **Potwierdzenie transakcji** (W3 1.6.6, str. 22–28): dobrowolny dokument (nie jest fakturą) gdy faktura nie ma jeszcze nr KSeF; zawiera dane stron, P_2, P_15 i **dwa kody QR** z napisami „sprawdź fakturę w KSeF” i „zweryfikuj wystawcę faktury” (pod kodami **bez** napisów OFFLINE/CERTYFIKAT).

## A14. Tryby OFFLINE (offline24, offline-niedostępność, tryb awaryjny)

W3 1.4 (str. 13), 1.6.6 (str. 22–27), 1.8 (str. 31–32), 4.1.3 (str. 72–73), rozdz. 7 (str. 99); SZ1/SZ2 sl. 32:
- **offline24** (art. 106nda): stosowany bez ograniczeń; faktura uznana za offline24, gdy data przesłania do KSeF jest późniejsza niż P_1; przesłanie najpóźniej **następnego dnia roboczego**; data w P_1 z przyszłości → odrzucenie pliku; obowiązek przesłania do KSeF.
- **offline – niedostępność KSeF** (art. 106nh): na wypadek zaplanowanych prac serwisowych.
- **tryb awaryjny** (art. 106nf): przy awarii KSeF ogłoszonej w **BIP MF oraz oprogramowaniu interfejsowym**; faktura wydawana nabywcy w sposób uzgodniony niezależnie od statusu nabywcy.
- Kody QR w trybach OFFLINE: dwa kody (OFFLINE/CERTYFIKAT) dopóki faktura nie jest w KSeF; po nadaniu nr KSeF — jeden kod z numerem KSeF.
- Faktury offline **muszą** trafić do KSeF i są tam przechowywane 10 lat od końca roku wystawienia (razem z online) — W3 rozdz. 7, str. 99–100; podatnik nie musi ich przechowywać we własnym zakresie (art. 112/112a nie stosuje się), ale przy dłuższym terminie przedawnienia musi pobrać z KSeF z wyprzedzeniem.
- Faktura korygująca do faktury offline (106nda/106nf/106nh) **musi zawierać numer KSeF** faktury korygowanej (po nadaniu) — W3 4.1.3.
- Odliczenie VAT z faktury otrzymanej poza KSeF (luty–grudzień 2026): prawo od momentu faktycznego otrzymania (art. 86 ust. 10b); **do 31.12.2026 podatnicy nie są karani za błędy związane ze stosowaniem KSeF** (W3 1.7–1.8).

## A15. Awarie i odporność operacyjna (design integracji)

- Komunikaty o awariach/niedostępności: strona gov.pl „Komunikaty – informacja o niedostępności systemu, pracach serwisowych” (SZ1, sekcja „Informacje o KSeF”); tryb awaryjny ogłaszany w BIP MF (SZ1 sl. 32).
- Przerwa techniczna KSeF 1.0: 26–31.01.2026 (system + MCU niedostępne; uprawnienia tylko ZAW-FA) — README §1.1 wg ksef.podatki.gov.pl/etapy-wdrozenia.
- Zachowanie API przy pracach serwisowych: błąd **21184** „Trwają prace serwisowe i sesja … jest tymczasowo niedostępna. Spróbuj ponownie później lub otwórz nową sesję”; **550** „Operacja została anulowana przez system — Spróbuj ponownie”; **21208** timeout upload/finish; status sesji 440 „Sesja anulowana — Przekroczono czas wysyłki / Nie przesłano faktur”; `validUntil` sesji → automatyczne zamknięcie.
- Płatności MPP/VAT-owy: obowiązek podawania nr KSeF (lub identyfikatora zbiorczego) od **1.01.2027**; **nie dotyczy faktur z awarii (tryb 106nf)** ani faktur offline nieprzesłanych z powodu ogłoszonej awarii (W3 4.1.4–4.1.5, str. 73–74).
- Brak powiadomień systemowych (W3 6.4) → integracja musi samodzielnie pollować (`POST /invoices/query/metadata` wg A9, przyrost po `PermanentStorage`) z retry na 429 (nagłówek `Retry-After`) i na 21165/21184.

---

### Luki/zastrzeżenia
- W plikach lokalnych nie znaleziono listy A1–A15 jako takiej — numeracja powyżej odwzorowuje tematykę z polecenia.
- W `ksef-openapi-v2.json` brak wprost daty 31.12.2026 i informacji o DEMO (serwery = tylko PROD); twierdzenia o DEMO i o tokenie „do końca 2026” pochodzą z podręcznika W3 (3.2.2) i szkoleń MF (SZ2 sl. 23/42) oraz README §1.2 (adresy api-demo/ap-demo/qr-demo).
- Kody 9101–9105 dotyczą weryfikacji podpisu; pełne tablice błędów per endpoint są w OpenAPI (122 tablice; powyżej zgrubnie per grupa).
