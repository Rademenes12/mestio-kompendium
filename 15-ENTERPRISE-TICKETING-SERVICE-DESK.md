---
tags: [research, helpdesk, ticketing, api, security, compliance]
data: 2026-12-05
status: gotowe
---

# Enterprise ticketing / service desk — API, sandbox/trial, certyfikaty, workflow (7 platform)

**Cel:** przegląd Zendesk, Freshdesk, Jira Service Management (JSM), ServiceNow, HubSpot Service Hub, Intercom, Zoho Desk pod kątem: dokumentacji API, sandbox/trial, certyfikatów bezpieczeństwa i workflow obsługi zgłoszeń. Wszystkie dane z oficjalnych stron vendorów (data dostępu: 2026-12-05).

## Szybkie porównanie

| Platforma | API (wersja / auth) | Sandbox / trial | Kluczowe certyfikaty | Workflow |
|---|---|---|---|---|
| Zendesk | API v2, Basic API token + OAuth Bearer | 14-dniowy trial; sandbox w planach Enterprise (1–2); sponsored account dla partnerów | SOC 2 Type II, ISO 27001:2022, ISO 27017 | Triggers (natychmiast) + automations (co godzinę), SLA policies (First Reply, RWT, AWT, Pausable Update), macros |
| Freshdesk (Freshworks) | API v2, API key + OAuth 2.0 scope'owane | 14-dniowy trial pełne funkcje; Free Program 2 agentów/6 mies.; limit API w trial 50/min | SOC 2 Type II, SOC 1, ISO 27001:2022, ISO 27701:2019, ISO 27017/27018, Cyber Essentials Plus, TX-RAMP, FedRAMP (wg Trust Center) | Automations (Dispatch'r, scenario), SLA policies, ai resources; API z SLAs endpoint |
| Jira Service Management (Atlassian) | REST `/rest/servicedeskapi/`, Basic / OAuth 2.0 (3LO) / Forge-Connect (JWT) | Free plan 3 agentów na zawsze; 7-dniowy trial Standard/Premium (do 30 dni na prośbę) | SOC 1 Type 2 + SOC 2 Type 2 (Jira/JSM/Confluence), ISO 27001, AES-256 at rest, TLS 1.2+ | Request types + workflows oparte o Jira (status transitions), kolejki (queues), organizacje; typy serwisu Public/Open/Closed |
| ServiceNow | Table API `/api/now/table/{table}` (incident, problem, change…), Scripted REST, Import Sets | Free Personal Developer Instance (PDI) dla członków Developer Program | SOC 1 Type 2, SOC 2 Type II, ISO 27001:2022/27017/27018/27701/42001, FedRAMP High P-ATO, DoD IL4/IL5, HITRUST, C5, MTCS L3 | Full ITSM: incident/problem/change z polami state, priority, SLA (`sla_due`, `made_sla`), assignment groups, workflow engine |
| HubSpot Service Hub | CRM API `/crm/v3/objects/tickets`, OAuth lub private app token | Do 10 darmowych developer test accounts (90-dniowy trial Enterprise); standard/development sandbox tylko w Enterprise | SOC 2 Type II (+ SOC 1, SOC 3, HIPAA attestation), EU Cloud Code of Conduct L2; infrastruktura AWS z ISO 27001/SOC 2 | Tickets jako obiekt CRM: pipeline + `hs_pipeline_stage`, custom properties, asocjacje (contacts/companies/deals) |
| Intercom | REST API 2.18, Bearer access token / OAuth; serwery US/EU/AU | Darmowy developer workspace; 14-dniowy trial produktu | SOC 2 Type II, ISO 27001:2022, ISO 27018, ISO 27701, ISO 42001, AIUC-1 (Fin), HIPAA (na wybranych planach) | Tickets + Conversations, ticket types/attributes, Fin AI Agent, team assignment, CSAT |
| Zoho Desk | REST API v1 (OpenAPI 3.1.0), OAuth 2.0 + `orgId` header; system API credits | 15-dniowy trial dowolnej edycji bez karty; Free plan 3 userów; sandbox (3 instancje) tylko w Enterprise | ISO 27001 (do 21.08.2028), ISO 27701, SOC 2 Type 2, SOC 2+HIPAA Type 2 (zawiera Zoho Desk), SOC 1 | Departments, Blueprints (przepisy procesów), assignment rules, SLA, macros, workflow rules testowane w sandbox |

## 1. Zendesk

- **API:** referencja na developer.zendesk.com — API dla ticketing, help center, live chat, voice, sales CRM. Quickstart „10-minute API" z 14-dniowym kontem trial. Auth: Basic (API token) i OAuth Bearer (`Authorization: Bearer …`).
- **Sandbox/trial:** darmowy 14-dniowy trial; developerzy-partnerzy mogą skonwertować trial na sponsored account do 5 agentów. Sandbox: Support Enterprise = 1 sandbox, Suite Enterprise/Plus = 2; Professional/Suite Growth+ mogą kupić sandbox jako add-on. Sandbox kopiuje konfigurację i opcjonalnie dane zgłoszeń (0 / 500 / 5 000 / 10 000 ticketów); zmiany z sandboxa NIE są deployowane do produkcji — odtwarza się je ręcznie.
- **Certyfikaty:** Trust Center: SOC 2 Type II (audyt roczny, raporty na życzenie pod NDA), ISO 27001:2022, ISO 27017:2015 (certyfikaty do pobrania).
- **Workflow:** Triggers działają natychmiast po utworzeniu/aktualizacji ticketu; automations co godzinę na otwartych ticketach; SLA policies mierzą First Reply Time, Requester Wait Time, Agent Work Time, Pausable Update; wymagane systemowe pole priority; np. recipe „outage + SLA breach" = SLA policy + trigger + automation tagująca `SLAbreach`.

## 2. Freshdesk (Freshworks)

- **API:** developers.freshdesk.com/api — API v2 (JSON tylko, HTTPS tylko), wyższe limity, nowe endpointy Business Hours, Products, Email Configs, **SLAs**; OAuth 2.0 scope'y (`freshdesk.tickets.edit` itd.); auth `yourapikey:X`. Deprecated: v1, XML.
- **Rate limits:** planowe — Growth 100/min, Pro 400/min, Enterprise 700/min (z limitem per endpoint, np. Ticket Create 280/min na Enterprise); trial: **50 wywołań/min**.
- **Sandbox/trial:** każde nowe konto = 14-dniowy trial z pełnym dostępem (można przełączać plany Growth/Pro/Enterprise). Free Program: 2 agentów przez 6 mies. (dawniej plan Free został wycofany 09.06.2025). Brak osobnej konfiguracyjnej „sandbox instancji" jak w Zendesk/Zoho — testuje się na trialu.
- **Certyfikaty:** Freshworks Trust Center (trust.freshworks.com): bez logowania — ISO 27001:2022, ISO 27701:2019, SOC 3, DPA, subprocessor list; na request (~2 dni robocze) — SOC 1 i SOC 2 Type 2, bridge letters, VAPT (pen-test), SIG/CAIQ. Freshdesk audytowany rocznie za: ISO 27001, ISO 27701, SOC 2 Type 2, VAPT; PCI compliant.
- **Workflow:** automatyzacje ticketowe (Dispatch'r — automatyczne przypisanie, Scenario Automation), SLA policies (endpoint API SLAs), kontakty/kompanie, custom fields (`required_for_agents`, `displayed_for_customers`).

## 3. Jira Service Management (Atlassian)

- **API:** REST na `/rest/servicedeskapi/` (resources: request, requesttype, servicedesk, customer, organization, queues, info). Auth: Basic (ad-hoc), OAuth 2.0 (3LO) przez `api.atlassian.com/ex/jira/{cloudid}/…`, Forge apps (scopes) i Connect apps (JWT, impersonation). Dodatkowo dostęp do platformowych Jira REST API (workflows, issues). Data Center: docs.atlassian.com/jira-servicedesk/REST (ver. 4.22.0).
- **Sandbox/trial:** darmowy plan na zawsze do **3 agentów** (2 GB storage, 1 250 kroków automatyzacji/mies., portal klienta, kolejk, KB); 7-dniowy trial Standard/Premium, extendowalny do 30 dni; site chmurowy tworzy się przy rejestracji (służy jako dev instance).
- **Certyfikaty:** Trust Center (customertrust.atlassian.com): SOC 2 Type 2 (FY26 za okres 10.2024–09.2025; „Jira, JSM, and Confluence SOC 1 Type 2 Report"), ISO 27001 certificate; szyfrowanie TLS 1.2+ z PFS i AES-256 at rest; IP allowlisting, SAML SSO + SCIM przez Atlassian Guard; pre-signed DPA (GDPR).
- **Workflow:** zgłoszenia = „requests" (customer raises request typu requesttype na service desk), status transitions zarządzane przez silnik Jira; dostęp klienta zależny od typu serwisu: Public (sign up), Open, Closed; permissions przez roles; SLA widoczne na requestach („review SLA performance").

## 4. ServiceNow

- **API:** Table API `https://{instance}.service-now.com/api/now/table/{tableName}` — GET/POST/PUT/PATCH/DELETE na dowolnej tabeli (incident, problem, change, sys_user…); wersjonowane API, REST API Explorer w instancji; Scripted REST i Import Sets dla niestandardowych integracji. Przykład: POST `/api/now/table/incident` z `short_description`, `assignment_group`, `urgency`, `impact`.
- **Sandbox/trial:** **Personal Developer Instance (PDI)** — darmowa instancja dla członków ServiceNow Developer Program (jedna na osobę); to realne, pełne środowisko do nauki i testów.
- **Certyfikaty (najbogatszy zestaw):** TrustShare/compliance: ISO 27001:2022 (od 2012), 27017 (2018), 27018 (2016), 27701 (2020), ISO 42001 (AI), ISO 20000, ISO 22301, ISO 9001; SOC 1 Type 2 (od 2011), SOC 2 Type II (od 2013); **FedRAMP High P-ATO** (GCC, od 2019), DoD IL4 i IL5 (National Security Cloud), HITRUST, BSI C5, CSA STAR L2, MTCS L3 (Singapur), ISMAP, EU Cloud CoC, PCI DSS.
- **Workflow:** pełny ITSM/ITIL: state, priority (impact×urgency), assignment groups, reassignment_count, approval, SLA (`sla_due`, `made_sla`), workflow engine z activity; problem/change/incident z relacjami (parent_incident, rfc, caused_by).

## 5. HubSpot Service Hub

- **API:** CRM API tickets: `POST /crm/v3/objects/tickets` (properties: `subject`, `hs_pipeline_stage`, opcjonalnie `hs_pipeline`), `GET /crm/v3/objects/tickets/{id}`, listy, batch read/delete (recycling bin — restore możliwe); custom properties przez `/crm/v3/properties/tickets`. Auth: OAuth lub private app token (DPA: „Public product APIs may be accessed using Oauth authorization or private app tokens"). Scopes: `crm.objects.tickets.read/write`.
- **Sandbox/trial:** **do 10 darmowych developer test accounts** z 90-dniowym trialem funkcji Enterprise (tworzenie w UI: Development > Testing > Test Accounts); standard sandbox (kopiuje strukturę produkcji + opcjonalny sync 5 000 kontaktów/100 ticketów) i development sandbox (tylko CLI) — **tylko subskrypcje Enterprise**; max 1 standard + 1 development sandbox.
- **Certyfikaty:** Trust Center (trust.hubspot.com): SOC 2 Type II (2025: okres 05.2024–04.2025), SOC 1, SOC 3, **HIPAA attestation**, EU Cloud Code of Conduct Level 2; **HubSpot samo nie jest ISO 27001 certified** — ISO 27001/SOC 2 dotyczy infrastruktury AWS (web hostingu); DPA z SCC i Data Privacy Framework; centra danych US/EU/CA/AU, EU Data Center od 2021.
- **Workflow:** tickets jako obiekt CRM przechodzą przez pipeline statuses (customizable pipelines); natywny Helpdesk UI (Service Hub) + automatyzacje oparte o workflows HubSpot; asocjacje tickets↔contacts/companies/deals dają kontekst.

## 6. Intercom

- **API:** REST API **v2.18** (OpenAPI, docs developers.intercom.com); auth: Access Token (private app, Bearer) lub OAuth (public apps — wymóg ToS, „Never ask users for their Access Token"); regionalne endpointy `api.intercom.io` / `api.eu.intercom.io` / `api.au.intercom.io`; versioning przez nagłówek `Intercom-Version`; endpointy obejmują m.in. Tickets, Ticket Types, Ticket Type Attributes, Conversations, Contacts, Companies, Data Export, Fin (AI Agent), Activity Logs, Webhooks.
- **Sandbox/trial:** **darmowy developer workspace** (tylko do developmentu) + można tworzyć aplikacje i robić pierwsze API calls; trial produktu 14 dni („Start free trial").
- **Certyfikaty:** intercom.com/security + trust.intercom.com: SOC 2 Type II, ISO 27001:2022, ISO 27018, ISO 27701, **ISO 42001** (AI management), **AIUC-1** dla Fin AI Agent, HIPAA compliance (BAA na wybranych planach), GDPR/CCPA; dokumenty compliance do pobrania samodzielnie w workspace (Settings > Security > Compliance documents).
- **Workflow:** model mieszany conversations+tickets (ticket types z custom attributes); Fin AI Agent jako first-line (Fin Agent Message/Replied events, CSAT events); assignment na Teams/Admins (away mode z reassignem), conversation access ograniczony prawami teammate'a, który wygenerował token.

## 7. Zoho Desk

- **API:** REST API v1 z OpenAPI **3.1.0** (spec na GitHub, JSON); base `https://desk.zoho.com/api/v1/`; każde wywołanie wymaga headerów `Authorization: Zoho-oauthtoken …` **i `orgId`**; OAuth 2.0 z scope'ami (`Desk.tickets.ALL/READ/WRITE/CREATE/UPDATE/DELETE`, `Desk.sandbox.*`); **system API credits** zamiast prostego rate limitu (np. Free/Trial 5 000 credits, Enterprise 100 000 + 1 000/user; fetch 1 credit, bulk update 25; concurrency 5–25 wg edycji); Multi-DC (endpointy regionalne).
- **Sandbox:** **wbudowany Sandbox** — do 3 instancji testowych w edycji **Enterprise** (tylko tam); kopiuje konfiguracje/layouts/workflows (ale nie dane ticketów/kontaktów), z change sets, selektywnym deployem do produkcji, wykrywaniem konfliktów i rebuildem (max 3×/dzień) — najpełniejszy deployment model w zestawie. Trial: 15 dni dowolnej edycji bez karty; potem Free plan (3 userów).
- **Certyfikaty:** zoho.com/compliance: ISO/IEC 27001 (ważny do **21.08.2028**, obejmuje wszystkie cloudowe usługi), ISO 27701, **SOC 2 Type 2**, SOC 1 Type 2, **SOC 2 + HIPAA Type 2 — wymieniono Zoho Desk wprost**; raporty za NDA przez portal compliance (tylko verified admini).
- **Workflow:** departamenty, **Blueprints** (wizualne przepisy procesów, testowalne w sandbox), assignment rules, SLA, macros, workflow rules; API gwarantuje zgodność OpenAPI.

## Kluczowe wnioski

1. **Najłatwiejszy start dev (darmowy, z pełnym API):** HubSpot (10 test accounts z 90-dniowym Enterprise trial), ServiceNow (PDI), Intercom (dev workspace), JSM (free 3 agentów). Zendesk/Freshdesk — trial 14 dni; Zoho Desk — 15 dni.
2. **Najbogatsze sandboxy z deployem:** Zoho Desk Enterprise (change sets + selective deploy), Zendesk (replikacja ticketów 0–10k, ale brak auto-deploy), HubSpot (standard sandbox z sync, Enterprise tylko).
3. **Certyfikaty do sektora publicznego:** ServiceNow jedyny z FedRAMP High P-ATO + DoD IL5; Freshworks podaje FedRAMP/TX-RAMP w Trust Center; Atlassian/Zendesk/HubSpot — SOC 2 + ISO bez FedRAMP.
4. **Pułapka HubSpot:** ISO 27001 dotyczy AWS, nie samego HubSpotu — ważne przy due diligence.
5. **Rate limiting:** Freshdesk planowy (100–700/min, trial 50/min), Zoho Desk credits + concurrency, HubSpot/Zendesk/Intercom burst quotas.
6. **API auth:** wszystkie wspierają OAuth 2.0; ServiceNow dodatkowo Basic; HubSpot też private app token; Zoho Desk wymaga `orgId` w każdym requeście.

## Źródła (data dostępu: 2026-12-05)

| # | Tytuł | URL |
|---|---|---|
| 1 | Zendesk API Reference Home | https://developer.zendesk.com/api-reference/ |
| 2 | Zendesk Dev Docs — trial 14 dni, quickstart | https://developer.zendesk.com/documentation/ |
| 3 | Zendesk Trust Center (SOC 2 Type II, ISO 27001:2022, ISO 27017) | https://www.zendesk.com/trust-center/ |
| 4 | Zendesk Security and authentication | https://developer.zendesk.com/api-reference/introduction/security-and-auth/ |
| 5 | Zendesk trial/sponsored account | https://developer.zendesk.com/documentation/developer-tools/getting-started/getting-a-trial-or-sponsored-account-for-development |
| 6 | Zendesk sandbox (dostępność wg planów, replikacja ticketów) | https://support.zendesk.com/hc/en-us/articles/4408822049818-Creating-a-sandbox-environment-to-test-changes |
| 7 | Zendesk triggers | https://support.zendesk.com/hc/en-us/articles/4408822236058-About-Zendesk-triggers-and-how-they-work |
| 8 | Zendesk workflow part 2 (triggers, automations, SLA) | https://support.zendesk.com/hc/en-us/articles/4408882066202-Fine-Tuning-How-to-build-your-ideal-workflow-Part-2 |
| 9 | Freshdesk API v2 (rate limits, OAuth scope'y, SLA endpoint) | https://developers.freshdesk.com/api/ |
| 10 | Freshdesk rate limits wg planu | https://support.freshdesk.com/support/solutions/articles/225439 |
| 11 | Freshdesk 14-dniowy trial i Free Program | https://support.freshdesk.com/en/support/solutions/articles/50000011778-understanding-freshdesk-pricing-plans |
| 12 | Freshworks Trust Center (certyfikaty, dostępność dokumentów) | https://trust.freshworks.com/ |
| 13 | Freshdesk audyty ISO/SOC/VAPT, PCI | https://partnersupport.freshworks.com/support/solutions/articles/50000002361-signing-dpa-nda-and-data-compliance-with-freshdesk- |
| 14 | JSM Cloud REST API (auth, scopes, resource summary, service desk types) | https://developer.atlassian.com/cloud/jira/service-desk/rest/intro/ |
| 15 | JSM Security (TLS, AES-256, Guard, DPA) | https://www.atlassian.com/software/jira/service-management/security |
| 16 | Atlassian Trust Center (SOC 2 FY26, JSM SOC 1, ISO 27001) | https://customertrust.atlassian.com/d/atlassian-cloud-products-soc-2/ZVBk5o?lng=en |
| 17 | JSM Free plan / trial | https://www.atlassian.com/collections/service/pricing |
| 18 | ServiceNow PDI guide | https://www.servicenow.com/docs/r/zurich/application-development/personal_developer_instance_guide.html |
| 19 | ServiceNow Table API | https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html |
| 20 | ServiceNow TrustShare — Certifications | https://trust.servicenow.com/certifications |
| 21 | ServiceNow Compliance (ISO, SOC, FedRAMP High, DoD IL4/IL5) | https://www.servicenow.com/company/trust/compliance.html |
| 22 | HubSpot Tickets API | https://developers.hubspot.com/docs/guides/api/crm/objects/tickets |
| 23 | HubSpot Account Types (10 test accounts, sandboxy Enterprise) | https://developers.hubspot.com/docs/getting-started/account-types |
| 24 | HubSpot Trust Center (SOC 2 2025, HIPAA, EU CoC L2) | https://trust.hubspot.com/d/hub-spot-application-pen-test-report-2025/8TfzQW |
| 25 | HubSpot hosting FAQ (ISO 27001 = AWS, nie HubSpot) | https://knowledge.hubspot.com/account-security/hubspot-cloud-infrastructure-and-data-hosting-frequently-asked-questions |
| 26 | HubSpot DPA (OAuth/private app tokens) | https://legal.hubspot.com/dpa |
| 27 | Intercom Developer FAQs (dev workspace, API 2.18, endpointy) | https://www.intercom.com/help/en/articles/9071694-intercom-developer-faqs |
| 28 | Intercom Authentication (token vs OAuth) | https://developers.intercom.com/docs/build-an-integration/learn-more/authentication |
| 29 | Intercom REST API (regiony US/EU/AU) | https://developers.intercom.com/docs/build-an-integration/learn-more/rest-apis |
| 30 | Intercom Security (SOC 2, ISO 27001/27018/27701/42001, AIUC-1, HIPAA) | https://intercom.com/security |
| 31 | Zoho Desk API Documentation (OpenAPI 3.1.0, credits, sandbox API, scope'y) | https://desk.zoho.com/DeskAPIDocument |
| 32 | Zoho Compliance (ISO 27001 do 21.08.2028, SOC 2 Type 2, SOC 2+HIPAA zawiera Zoho Desk) | https://www.zoho.com/compliance.html |
| 33 | Zoho Desk Sandbox (Enterprise, 3 instancje, selective deploy) | https://www.zoho.com/desk/multi-sandbox.html |
| 34 | Zoho Desk Pricing (15-dniowy trial, Free 3 userów) | https://www.zoho.com/desk/pricing.html |
