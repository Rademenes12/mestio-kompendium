---
tags: [research, benchmark, hoa, portal, mestio]
data: 2026-12-05
status: done
powiazania: [mestio]
---

# Portale rezydenta / HOA w USA — benchmark dla portalu mieszkańca Mestio (2026-12-05)

Badanie 6 produktów: AppFolio (FolioSpace), Buildium (Resident Center), Vantaca Home, CINC Connect, RentRedi, Nabr Network (→ Enumerate Engage). "Frontgate" nie istnieje jako aktywny, samodzielny vendor portalu w USA — Nabr Network został przejęty przez Enumerate (luty 2022; wcześniej TOPS+Nabr → marka Enumerate od 2023). Prawdopodobna pomyłka z **Frontsteps** (HOA websites/portal) — do zweryfikowania z Pawłem, jeśli chodziło o coś innego.

## Tabela porównawcza

| Produkt | Segment | Zgłoszenia (funkcje) | Trial / demo | Docs (kanał dla rezydenta) | Security |
|---|---|---|---|---|---|
| **AppFolio — FolioSpace** (dawniej "Online Portal") | PR + multifamily | Zgłoszenia z portalu/app, zdjęcia, work orders, tracking statusu, komunikacja o postępie; po stronie operatora: Realm-X Maintenance Performer (AI koordynator, dispatch do Lula Vendor Network), kalendarz techników, inspekcje, unit turn board, audyt zmian | **Brak publicznego free trial** — tylko "Book a Free Demo" (potwierdzone przez porównania rynkowe) | appfolio.com/help/online-portal (FolioSpace help dla rezydenta); wsparcie PM przez support.appfolio.com | Strona trust: appfolio.com/trust — SOC 1 Type II, PCI DSS (SAQ A-EP + ROC prep), 24/7/365 monitoring, IDS, fraud prevention; **2FA opcjonalne w rezydencie (Authy)** |
| **Buildium — Resident Center** (RealPage) | PR | Zgłoszenia + upload zdjęć/szczegółów, status naprawy przydzielanej do staff/vendorów, umawianie wizyt w preset-slotach; payments, komunikacja 2-way, dokumenty, rezerwacja udogodnień | **14-dniowy free trial** (risk-free, bez karty) + demo | help.buildium.com (PM) + residentcenter.com/resident-center-help (rezydent: sekcje Requests, Documents, Security) + video library | TLS 2048-bit/SHA-256, hosting AWS, WAF, regularne pentesty, backupy; **2FA dla rezydenta** (security update, FAQ na residentcenter.com) |
| **Vantaca Home** | HOA czysto | Strona "Requests" + Inbox (wszystkie requesty, compliance notices, violations, rezerwacje w jednym); workflow Service Request→Work Order (action items); mimic mode dla wsparcia; pre-login page z guest pay; logowanie email+hasło LUB one-time passcode | Tylko demo (quote-only pricing, min. ~$500/mo wg bazy hoatechreport) | support.vantaca.com (Zendesk "Vantaca Library") — obszerny, w tym dedykowane artykuły o porcie | **SOC 2 Type II** + integracja SecureSky (monitoring cloud, threat detection, incident response) |
| **CINC Connect** | HOA czysto | Service Request: kategoria (per association), tytuł, opis, **upload foto i wideo**; inside-unit zgłoszenia z pozwalaniem/zabranianiem wstępu (entry permission); work orders i violations po stronie managera; amenity reservations, eVoting, community feed | Tylko demo ("Book a Demo") | cincsystems.com/knowledge-base (KB dla owners/residents/tenants, guide'y krok po kroku); Trust Center: trust.cincsystems.com | **SOC 1 + SOC 2 Type II** + Nacha compliance, hosting w US data centers (Trust Center) |
| **RentRedi** | landlord DIY (najem, nie HOA) | Zgłoszenia z app z opisem, **zdjęciami i wideo**, tracking statusu do zamknięcia; add-on 24/7 serwis (vetted vendors nationwide); powiadomienia na każdym etapie | **Brak free trial** — 30-dniowa gwarancja zwrotu; jeden plan: $29.95/mo, $20/mo (6-mc), **$12/mo (rocznie $144)**; demo wideo + live call | help.rentredi.com (Intercom, EN; osobny hiszpański tenant app) | Publiczne ujawnienia ograniczone (strona /security praktycznie pusta); płatności przez Stripe; **2FA obowiązkowe dla kont z płatnością w ostatnich 30 dniach** |
| **Nabr Network → Enumerate Engage** | HOA komunikacja | Komunikacja-first: broadcast email/SMS/push, targeted do grup/budynków, dokumenty, amenities, katalog rezydentów; **ARC/zgłoszenia = "basic", lżejsze niż pełny workflow** — recenzent wprost: to nie zastępuje maintenance/accounting, paruje się z Vantaca/AppFolio/TOPS; Numa AI (asystent odpowiedzi na inquiry rezydentów) | Tylko demo; od $500/mo (moduły), implementacja $2.5–15k, add-ony Numa AI $100–1500/mo | enumeratehomeownersupport.zendesk.com (rezydent) + support.goenumerate.com Knowledge Center (manager; logowanie) | Brak publicznego trust center dla samego Nabr/Engage — zaufanie budowane przez markę Enumerate; do dopytania w demo |

## Kluczowe wnioski dla Mestio

1. **Standard zgłoszeń w USA = foto/wideo + status tracking + komunikacja 2-way.** Wszystkie 5 badanych z pełnymi zgłoszeniami (AppFolio, Buildium, Vantaca, CINC, RentRedi) wspiera upload multimediów i widoczny status work ordera. Jeśli Mestio nie ma wideo w zgłoszeniu, to realna luka vs. CINC i RentRedi.
2. **Entry permission (zgoda na wejście do mieszkania) przy zgłoszeniu** to unikalny, drobny ale doceniany detal CINC — w Polsce przydatny odpowiednik: zgoda na wejście do lokalu przy zgłoszeniu awarii.
3. **Trial**: tylko Buildium daje publiczny 14-dniowy trial; RentRedi ma tani self-serve plan. Wszystkie enterprise/quote-only (AppFolio, Vantaca, CINC, Enumerate) ograniczają się do demo — wysoki próg wejścia jest tu normą, więc Mestio może swobodnie wybierać model demo vs. trial bez "wyglądania wstecz".
4. **Docs**: dwutorowy help (osobny dla PM/managera i osobny dla rezydenta) to standard (Buildium, AppFolio, Enumerate). Krok-po-kroku guide'y ze screenshotami (CINC KB) są wzorem do naśladowania.
5. **Security**: SOC 2 Type II to de facto baseline w HOA-space (Vantaca, CINC; AppFolio SOC 1+PCI). Trust center jako publiczna strona (CINC) dobry benchmark. W portalach rezydenta 2FA jest albo opcjonalne (AppFolio, Buildium), albo wymuszane przy płatnościach (RentRedi).
6. **Inbox jako hub** (Vantaca łączy zgłoszenia+violationy+rezerwacje+korespondencję w jedną skrzynkę z licznikiem nieprzeczytanych) — dobry wzorzec UX dla portalu mieszkańca Mestio.

## Źródła

| # | Tytuł | URL | Data dostępu |
|---|---|---|---|
| 1 | AppFolio FolioSpace Online Portal (help) | https://www.appfolio.com/help/online-portal | 2026-12-05 |
| 2 | AppFolio Maintenance Software | https://www.appfolio.com/features/maintenance | 2026-12-05 |
| 3 | AppFolio Trust | https://appfolio.com/trust | 2026-12-05 |
| 4 | Buildium reviews (free trial: brak u AppFolio, 14 dni u Buildium) | https://buildium.com/blog/appfolio-review | 2026-12-05 |
| 5 | Buildium Resident Center (features, 14-day free trial) | https://www.buildium.com/features/resident-center/ | 2026-12-05 |
| 6 | Buildium data security | https://www.buildium.com/features/data-security/ | 2026-12-05 |
| 7 | Resident Center Help Center | https://www.residentcenter.com/resident-center-help/ | 2026-12-05 |
| 8 | Vantaca Home Portal (support article) | https://support.vantaca.com/hc/en-us/articles/50088157976859-Vantaca-Home-Portal | 2026-12-05 |
| 9 | Vantaca Security (SOC 2 Type II, SecureSky) | https://www.vantaca.com/security | 2026-12-05 |
| 10 | CINC Boards & Residents (Connect) | https://cincsystems.com/boards-residents | 2026-12-05 |
| 11 | CINC KB — submit service request | https://cincsystems.com/knowledge-base/how-to-submit-a-maintenance/service-request | 2026-12-05 |
| 12 | CINC Trust Center (SOC 1, SOC 2 Type II, Nacha) | https://trust.cincsystems.com/ (i /faq) | 2026-12-05 |
| 13 | RentRedi Maintenance | https://rentredi.com/maintenance | 2026-12-05 |
| 14 | RentRedi Pricing ($12–29.95/mo, 30-dni gwarancja) | https://rentredi.com/pricing | 2026-12-05 |
| 15 | RentRedi 2FA (wymagane przy płatnościach) | https://help.rentredi.com/en/articles/8568835-two-factor-authentication-2fa | 2026-12-05 |
| 16 | Nabr Network review (features, ograniczenia zgłoszeń) | https://www.gfhoa.com/hoa-app-review/nabr-network | 2026-12-05 |
| 17 | Nabr Network pricing (Software Finder) | https://softwarefinder.com/property-management-software/nabr-network | 2026-12-05 |
| 18 | HOA vendor database (Enumerate = TOPS+Nabr, min $500/mo) | https://hoatechreport.com/downloads/hoa-software-vendor-database.csv | 2026-12-05 |
| 19 | Enumerate homeowner support (Engage) | https://enumeratehomeownersupport.zendesk.com/ | 2026-12-05 |
