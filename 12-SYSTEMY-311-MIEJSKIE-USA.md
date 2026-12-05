# Systemy zgłoszeń miejskich USA (311/CRM) — biały wywiad

Data badania: 2026-12-05 · Kontekst: research dla Mestio (zgłoszenia w ogóle, nie tylko nieruchomości) · Zasada: tylko publiczne źródła, oficjalne docs/sandboxy — bez nieautoryzowanych prób.

## 1. Open311 (GeoReport v2) — standard, nie produkt

- **Czym jest:** otwarta specyfikacja REST API dla "service requests" (6 metod: GET services, GET service definition, POST request, GET requests, GET request; opcjonalnie token). Koncepcja `jurisdiction_id`, Service Discovery (`/discovery`) opisujący endpointy production/test. Spec **zamrożony/stabilny** od dawna.
- **Dokumentacja:** `wiki.open311.org/GeoReport_v2` (GitHub Pages), Apiary blueprint, lista serwerów `wiki.open311.org/GeoReport_v2/Servers`. **Uwaga (2026): `open311.org` nie resolvuje się** (brak rekordu A) — żyje tylko wiki; monitor `status.open311.org` śledzi już tylko 4 endpointy (Bloomington, Chicago, Köln, Rostock), a lista serwerów jest przeterminowana (SF/Boston/DC etc. wymagają samodzielnej weryfikacji). Przykładowe żywe endpointy: Brookline (`spot.brooklinema.gov/open311/v2`, pełne live-docs), Boston (`311.boston.gov/open311/docs`).
- **Sandbox:** historyczny `sandbox.georeport.org` (narzędzia konwersji XML→JSON); dziś testowe endpointy per-miasto (`type: "test"` w discovery). Validator CLI: `SeeClickFix/open311-validator` (GitHub).
- **Bezpieczeństwo:** `api_key` wymagany per spec przy POST; GET bez klucza (Brookline/Boston: GET bez klucza działa z niższym rate-limitem, Boston default 10 req/min). Rozszerzenia miejskie (Boston: Bearer w nagłówku, `extensions=true`) nie gwarantowane. Klucze przez **ręczne formularze** (Boston/SF). Ryzyko: publiczne zgłoszenia zawierają adresy/opisy/zdjęcia (wyciek PII), niektóre miasta odsłaniają kontakt obywatela przez rozszerzenia; status "closed" bywa kłamliwy (work-order bez realnej naprawy).

## 2. SeeClickFix / CivicPlus 311 CRM (wolumenowy lider)

- **Czym jest:** platforma zgłoszeń obywatelskich z mapą, kupiona przez CivicPlus; rebranding na "SeeClickFix 311 CRM".
- **Dokumentacja:** `dev.seeclickfix.com` (API v2 — REST, rate limity, blacklisting 403, CORS `Access-Control-Allow-Origin: *`); help CivicPlus (`civicplus.help/seeclickfix/docs`). Oficjalnie **dwa API, oba read/pull**: Open311 (dane publiczne, bez auth, endpoint per-organizacja `seeclickfix.com/open311/v2/:org_id` + agregat) i prywatne APIv2 (auth, dla dashboardów/reportingu). **Write nie jest udokumentowany publicznie** (POST Open311 zwracał 403 w testach) — najważniejszy fakt integracyjny.
- **Sandbox:** brak formalnego; publiczne endpointy Open311 są samym środowiskiem testowym.
- **Bezpieczeństwo:** szeroki CORS i publiczny nieauthentykowany odczyt = dane publiczne z założenia; integracje z Accela wymagają licencji API po stronie klienta.

## 3. Tyler Technologies — PublicStuff / Enterprise 311

- **Czym jest:** CRM zgłoszeń (Philadelphia/Philly311) przejęty przez Tyler; integracje z Lucity/Cartegraph/Maximo/Hansen i Cityworks.
- **Dokumentacja:** Swagger na `api.publicstuff.com/api/index.html?url=/api/api-docs.json` (kontrolery: sessions, requests, request_types, users, widgets…); program "Civic Developer" (`publicstuff.com/developers/api`); wewnętrzna wiki Atlassian (Client Resource Center).
- **Sandbox:** brak publicznego; klucz API przez formularz/mail (`Tech@PublicStuff.com`); uwaga: support PublicStuff **przejął Accela**.
- **Bezpieczeństwo:** REST z `PublicStuff-Session-Token` (sesje login/pass, w tym social-login); filtracja per-klient (`filters[client_id]=…`); example repo Asheville na GitHubie (schema Siren). Auth sesyjne, nie OAuth.

## 4. Cityworks (Trimble/Synergi) — GIS-owy AMS

- **Czym jest:** zarządzanie aktywami i zleceniami (work orders) zakotwiczone w ArcGIS; 311 → service requests.
- **Dokumentacja:** per-instancja: `https://<serwer>/<tenant>/Cityworks/apidocs/` (np. publiczne `cw.ddot.dc.gov` i demo `cwdemo.ddot.dc.gov/cityworksdemo/apidocs`; DC DDOT publikuje developer guide). Moduły: Ams/ServiceRequest, Ams/WorkOrder, Ams/Attachments, General/Authentication.
- **Sandbox:** realne **demo serwery publiczne** (cwdemo…) — główna droga poznania API bez zakupu.
- **Bezpieczeństwo:** token per-instancja (`General/Authentication/Authenticate`), ale **JSON autoryzacji podaje się jako pole `data` w query string GET** (w tym `LoginName`/`Password`) — hasła w URL/logach/proxy; antywzorzec.

## 5. QAlert / QScend (obecnie Catalis "Request 311")

- **Czym jest:** webowy CRM call-center 311 (małe/miejskie HR: typowo <8k do 2 mln mieszkańców); 6 kanałów zgłoszeń, aplikacje mobilne, CitiStat-raporty.
- **Dokumentacja:** **gated** — `developers.qscend.com`: formularz (opis aplikacji, miasto, **publiczne IP systemu klienckiego**) → weryfikacja zgody klienta → klucz + login do docs (PDF).
- **Sandbox:** brak publicznego; dostęp po weryfikacji.
- **Bezpieczeństwo:** model zamknięty: IP-allowlista + zgoda klienta-gminy; klucze per-deployment.

## 6. GovPilot

- **Czym jest:** chmurowa platforma zarządzania gminą (permits, code enforcement, 311/reporting) na wspólnej "property record".
- **Dokumentacja:** **minimalna publiczna** — opisy integracji (`govpilot.com/integrations-partnerships`); API tylko na życzenie/partnerstwo.
- **Sandbox:** brak publicznego.
- **Bezpieczeństwo:** dostęp wyłącznie kontraktowy; audit-trail jako argument sprzedażowy. Brak publicznych CVE.

## 7. Accela Civic Platform (najbogatszy API)

- **Czym jest:** platforma rządowa (permits, licensing, inspections, service requests/311) — SRM Civic Application; PublicStuff pod nią.
- **Dokumentacja:** `developer.accela.com` — Construct API v4, pełny **OpenAPI/Swagger per moduł** (np. Citizens, Records), base `apis.accela.com/v4/…`.
- **Sandbox:** tak — **App Sandbox** po rejestracji aplikacji na Developer Portal; test tokens, header `x-accela-agency` per tenant.
- **Bezpieczeństwo:** trójpoziomowe: OAuth2 access token, app credentials (`x-accela-appid`/`appsecret`), anonimowy dostęp obywatelski. Brak programatycznego OIDC discovery. **Historia CVE:** CVE-2016-5660 (XSS w AttachmentsList.aspx), CVE-2016-5661 (arbitrary file upload → RCE w Citizen Access — walidacja plików po stronie klienta; CERT VU#665280). Uwaga na `Authorization Type: No authorization required` w niektórych endpointach.

## 8. Granicus (govService / Firmstep + CitySourced/OneView)

- **Czym jest:** govService (low-code formularze/procesy + CRM 311, dziedzictwo Firmstep) + CitySourced/OneView (mobilne zgłoszenia 311, po przejęciu przez Granicus/Zencity).
- **Dokumentacja:** govService: `support.granicus.com` (Start Thread API, Fill Task API, Form Data API, Integrations Manager; OpenAPI/Swagger "na życzenie"). CitySourced: **`api-docs.citysourced.com`** (publiczne, aktualizacja 2026): 5 domen (USA/GovCloud `.us`/CAN/STG `platform.citysourced.net`/TST `platform-test.citysourced.net`).
- **Sandbox:** CitySourced: **STG + TST** z osobnymi kluczami per środowisko — realny sandbox. govService: brak publicznego.
- **Bezpieczeństwo:** CitySourced: 5 nagłówków na wywołanie (`X-ApiAuthKey`, `X-CustomerAppKey`, `X-PlatformAppKey`, `X-ApiToken` z `/launch`, 7-dniowe TTL). govService: API-key w query string (leak-prone), SAML/OAuth dla auth.

## 9. Salesforce (Public Sector Solutions / Government Cloud)

- **Czym jest:** Industry Cloud dla sektora publicznego; 311 = Case object + Service Process Studio + OmniStudio; wdrożenia wielkich miast.
- **Dokumentacja:** `developer.salesforce.com` — Public Sector Solutions Developer Guide (REST `/connect/…`, API v66–67), Trailhead, Partner Pocket Guide.
- **Sandbox:** najlepszy w zestawieniu: Trial Orgs (Learning/Base/PreRelease), Industry Demo Orgs, Partner Developer Edition, Government Cloud (na wniosek).
- **Bezpieczeństwo:** pełny model SFDC — OAuth, permission sets, API versioning, rate-limits. Koszt/kompleksowość = główna bariera.

## Wnioski przekrojowe (dla Mestio)

- **Gated vs open:** tylko Accela, Salesforce i CitySourced/Granicus mają realne sandboxy; QScend i GovPilot zamknięte (formularz + weryfikacja); SeeClickFix/PublicStuff/Open311 działają na publicznych danych produkcyjnych.
- **Rotacja standardu:** Open311 jako "standard front door" jest w rozpadzie (domena nie resolvuje, ~19/25 endpointów failowało w 2026 wg audytu) — przed integracją zawsze samodzielny probe.
- **Wzorce bezpieczeństwa — antywzorce do NIE kopiowania:** hasła/klucze w query string (Cityworks, govService), szeroki CORS (SeeClickFix), walidacja uploadu po stronie klienta (Accela 2016 → RCE), brak auth w niektórych endpointach. Wszystkie API eksponują PII w opisach/zdjęciach — filtrowanie przed dalszym przetwarzaniem obowiązkowe.
- **Wolumen vs API:** lider wolumenowy (SeeClickFix/CivicPlus) ma **najsłabszą** powierzchnię zapisu (read-only) — zapis zwykle wymaga kontraktowego API lub integratora. Wniosek dla Mestio: publiczny odczyt (mapa zgłoszeń) + kontraktowy zapis to prawidłowy podział.
- **Wzorce do skopiowania:** Open311 jako otwartą specyfikację zgłoszeń (jurisdiction_id = nasza wspólnota; discovery = manifest integracji); sandbox per-środowisko z osobnymi kluczami (CitySourced STG/TST); Problem Details + audytowalność (Accela/GovPilot jako argument sprzedażowy).

## Źródła (data dostępu 2026-12-05)

dev.seeclickfix.com · civicplus.help/seeclickfix/docs · wiki.open311.org · status.open311.org · 311.boston.gov/open311/docs · spot.brooklinema.gov/open311/docs · api.publicstuff.com · developers.qscend.com · ddotwiki.atlassian.net (Cityworks guide) · developer.accela.com · kb.cert.org VU#665280 · cve.org (CVE-2016-5660/61) · api-docs.citysourced.com · support.granicus.com · granicus.com/govservice/311-request-management · developer.salesforce.com (PSC API) · frenchydigital.com (audyt endpointów 2026) · sentrabridge.com
