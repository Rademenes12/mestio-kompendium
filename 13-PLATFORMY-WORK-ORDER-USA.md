---
tags: [research, software-vendors, maintenance, work-orders]
data: 2026-12-05
status: done
---

# Platformy work order / maintenance (USA) — dokumentacja, trial/sandbox, security

Zbadano 9 platform. Uwaga strukturalna: **Mezo zostało przejęte przez Property Meld (14.01.2025)** — MAX™ (virtual maintenance technician) weszło do Property Meld; do dwóch wpisów poniżej traktować jako jeden ekosystem.

## Podsumowanie (tabela)

| Platforma | Dokumentacja / API | Trial / Sandbox | Security (publiczne) |
|---|---|---|---|
| **Property Meld** | docs.propertymeld.com — Developer Hub, REST API v2, OpenAPI schema; **API v1 deprecated: koniec wsparcia 31.12.2026** | Brak self-serve trial — tylko demo form (book-a-demo); API v2 credentials przez Support (brak publicznego sandbox) | **Brak publicznego trust center/SOC 2** (propertymeld.com/security = 404); tylko privacy policy. Największa luka security disclosure w zestawieniu |
| **Mezo (mezo.io)** | Brak publicznych docs; strona marketingowa „Our Platform" (AI intake → diagnose → deliver, integracje PMS: Yardi, AppFolio i inne) | Tylko „Schedule a Demo" (redirect do propertymeld.com); brak trial | Brak własnych deklaracji; po akwizycji dziedziczy po Property Meld |
| **AppFolio Maintenance** | appfolio.com/stack/partners/api — REST API (Work Orders get/create/update, attachments, vendors); dostęp partnerski, nie self-serve | Brak trial — tylko free demo form (property-manager/free-demo) | appfolio.com/trust (enterprise-grade, 24/7 monitoring, fraud prevention); **SOC 2 Type 2 potwierdzony dla AppFolio Investment Manager** (trust.appfolioinvestmentmanagement.com) — dla core Property Manager brak jawnych certyfikatów na stronie |
| **Buildium Work Orders** | developer.buildium.com — Open API: pełna referencja (Work Orders, Tasks, Webhooks), API keys self-service | **Publiczna API Sandbox** + mock data + changelog (docs); app trial: strona promo istnieje, długość niepotwierdzona na stronach vendora | buildium.com/security-policy + features/data-security: TLS 2048-bit/SHA-256, 2FA, bcrypt, AWS RDS encryption at rest, WAF, pentesty; **Open API tylko w planie Premium** (od $420/mo); realpage.com (RealPage) |
| **UpKeep** | developers.onupkeep.com — pełna REST API v2 (Work Orders, PM, Assets, Parts, Webhooks), auth Session-Token | **Free trial, no credit card** + 7-Day Trial Guide (lp/trial-guide); demo form | **trust.upkeep.com (SafeBase): SOC 2 Type 2, CCPA, GDPR, pentest report, CAIQ, HECVAT Full, AI Governance doc**; AWS US-only, MFA, RBAC, RTO 48-72h |
| **Fiix (Rockwell Automation)** | fiixlabs.github.io/api-documentation — guide + API reference, SDK Java/JS, **Developer Sandbox** (sandbox tenant URL) | **Fiix Free — darmowy CMMS bez expiry, no credit card** (25 PMs, unlimited work orders/requests); plany Basic $45/user/mo, Professional, Enterprise; demo form | fiixsoftware.com/security + trust-portal: **ISO 27001:2022, ISO 27017:2015, SOC 2 (raport via email)**, TLS 1.3, AES-256, AWS, annual pentesty, SBOM, SIEM; 2FA/MFA, SSO (Enterprise) |
| **ServiceTitan** | developer.servicetitan.io — REST + Webhooks, OAuth 2.0, **Integration Environment** (api-integration.servicetitan.io) = sandbox; Production tylko dla klientów | Brak self-serve trial — pricing quote-based (pakiety Core/Demand AI/Field AI/MAX, „contact us"); developer access przez rejestrację app + client ID/secret od admina ServiceTitan | **security.servicetitan.com (SafeBase Trust Center): ISO 27001, ISO 27018, ISO 27701, PCI DSS, SOC 1, SOC 2**; statuspage.io, responsible disclosure, AWS |
| **Jobber** | developer.getjobber.com — **GraphQL API**, Developer Center, OAuth, GraphiQL; kreator: test Jobber account + registered app | **Free trial, no credit card** („Try Jobber for free... Pick a plan later"); plany: Core $29/mo, Connect $99, Grow $149 (annual) | getjobber.com/security: least-privilege dostępy, płatności przez Recurly/Stripe; **brak własnego deklarowanego SOC 2/ISO** — claims SOC 2 Type II/ISO 27001/HIPAA pojawiają się tylko u stron trzecich (niezweryfikowane) |
| **Housecall Pro** | docs.housecallpro.com (Stoplight) — REST, API key + OAuth 2.0, Partner Jobs API; **Open API tylko w planie MAX** (MAX: $299/mo annual; Basic $59, Essentials $149) | **14 dni trial, pełne funkcje MAX, no credit card** (FAQ pricing page) | **housecallpro.safebase.us (SafeBase): SOC 2 Type 2, PCI DSS**, UpGuard A, SSL Labs A+, AWS, encryption at rest/in transit, MFA, pentesty |

## Kluczowe wnioski

1. **Najlepszy dev experience (self-serve sandbox + API)**: Buildium (publiczna API Sandbox + mock data), Fiix (developer sandbox + SDK), ServiceTitan (integration env z kopią danych prod dla klientów), Jobber (test account przy rejestracji app).
2. **Najsilniejsze security disclosure**: ServiceTitan i Housecall Pro (SafeBase trust centers), UpKeep (SafeBase + pentest + HECVAT), Fiix (ISO 27001 + SOC 2 + Rockwell GRC). 
3. **Najsłabsze security disclosure**: Property Meld i Mezo — brak trust center, brak certyfikatów na stronie (ryzyko dla klientów enterprise/federalnych).
4. **Trial realnie dostępny**: Housecall Pro (14 dni, pełny MAX), UpKeep (trial + 7-day guide), Fiix (free forever), Jobber (trial, no CC). Demo-only: AppFolio, ServiceTitan, Property Meld, Mezo.
5. **Gate na API według planu**: Buildium Open API = Premium; Housecall Pro API = MAX. Property Meld credentials tylko przez Support.
6. **Konsolidacja**: Property Meld + Mezo (01/2025) = AI intake/triage (MAX™); MAX™ miał być w standardowej cenie od 02/2025 bez dopłaty.

## Źródła

| # | Tytuł | URL | Data dostępu |
|---|---|---|---|
| 1 | Property Meld Developer Hub | https://docs.propertymeld.com/ | 2026-12-05 |
| 2 | Property Meld Pricing | https://propertymeld.com/pricing/ | 2026-12-05 |
| 3 | Property Meld Book a Demo | https://propertymeld.com/book-a-demo/ | 2026-12-05 |
| 4 | Property Meld acquires Mezo (blog) | https://propertymeld.com/blog/property-meld-acquires-mezo-advancing-ai-driven-property-maintenance-operations/ | 2026-12-05 |
| 5 | Mezo Our Platform | https://www.mezo.io/our-platform | 2026-12-05 |
| 6 | AppFolio Maintenance | https://appfolio.com/property-manager/maintenance | 2026-12-05 |
| 7 | AppFolio Free Demo | https://www.appfolio.com/property-manager/free-demo | 2026-12-05 |
| 8 | AppFolio Stack API (Work Orders) | https://www.appfolio.com/stack/partners/api | 2026-12-05 |
| 9 | AppFolio Trust | https://www.appfolio.com/trust/ | 2026-12-05 |
| 10 | Buildium Open API docs | https://developer.buildium.com/ | 2026-12-05 |
| 11 | Buildium Open API (marketing) | https://www.buildium.com/features/open-api/ | 2026-12-05 |
| 12 | Buildium Pricing | https://buildium.com/pricing | 2026-12-05 |
| 13 | Buildium Security Policy | https://www.buildium.com/security-policy/ | 2026-12-05 |
| 14 | Buildium Data Security | https://www.buildium.com/features/data-security/ | 2026-12-05 |
| 15 | UpKeep API Reference | https://developers.onupkeep.com/ | 2026-12-05 |
| 16 | UpKeep Trust Center | https://trust.upkeep.com/ | 2026-12-05 |
| 17 | UpKeep Free Trial Signup | https://upkeep.com/free-trial-signup/ | 2026-12-05 |
| 18 | UpKeep 7-Day Trial Guide | https://upkeep.com/lp/trial-guide/ | 2026-12-05 |
| 19 | Fiix API Developer's Guide | https://fiixlabs.github.io/api-documentation/guide.html | 2026-12-05 |
| 20 | Fiix Security | https://fiixsoftware.com/security | 2026-12-05 |
| 21 | Fiix Trust Portal | https://fiixsoftware.com/trust-portal | 2026-12-05 |
| 22 | Fiix Free CMMS | https://fiixsoftware.com/free-cmms/ | 2026-12-05 |
| 23 | Fiix Pricing | https://fiixsoftware.com/cmms/pricing/ | 2026-12-05 |
| 24 | ServiceTitan Trust Center | https://security.servicetitan.com/ | 2026-12-05 |
| 25 | ServiceTitan Environments (docs) | https://developer.servicetitan.io/docs/getting-started/environments | 2026-12-05 |
| 26 | ServiceTitan Pricing | https://www.servicetitan.com/pricing | 2026-12-05 |
| 27 | Jobber Developer Getting Started | https://developer.getjobber.com/docs/getting_started/ | 2026-12-05 |
| 28 | Jobber Security | https://www.getjobber.com/security/ | 2026-12-05 |
| 29 | Jobber Pricing | https://www.getjobber.com/pricing/ | 2026-12-05 |
| 30 | Housecall Pro API docs | https://docs.housecallpro.com | 2026-12-05 |
| 31 | Housecall Pro Trust Center | https://housecallpro.safebase.us/ | 2026-12-05 |
| 32 | Housecall Pro Pricing (14-day trial) | https://www.housecallpro.com/pricing/ | 2026-12-05 |
| 33 | Housecall Pro HCP Data FAQ | https://help.housecallpro.com/en/articles/5449431-faqs-about-hcp-data | 2026-12-05 |
