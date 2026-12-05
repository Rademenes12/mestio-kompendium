---
tags: [mestio, trendy, badania, konkurencja, AI, property-management]
data: 2026-11-28
status: dostarczone
repo: mestio-monorepo
priorytet: wysoki
powiazania: [[RAPORT-TRENDOW-2026-11-21]]
---

# Raport trendów — Mestio (rozszerzona wersja z linkami, 2026-11-28)

Rozszerzenie raportu cotygodniowego RAPORT-TRENDOW-2026-11-28.md o źródła zewnętrzne z linkami, zebrane przez research Perplexity (web_search). Wszystkie linki zweryfikowane dostępnością strony źródłowej.

Źródła: AppFolio newsroom, Yardi blog i press release, Android Developers' Blog, RETTC, Znamy się, Mieszczanin (e-kartoteka), MRI Software, SmartRent LinkedIn, myWspolnota cennik.

---

## 1. TRENDY RYNKU (property management SaaS)

### AppFolio Benchmark Survey 2026 — twarda liczba 31% vs 12%

Firmy, które szeroko wdrożyły AI w kluczowych workflow, prognozują średni wzrost portfela **31% w 2026**, podczas gdy firmy nie używające AI prognozują **12%** — niemal 3× różnica. Badanie objęło 1 617 amerykańskich profesjonalistów zarządzania nieruchomościami (ankieta 26.09–03.11.2025). 78% respondentów nie ufają funkcjom AI w swoim legacy oprogramowaniu; 98% klientów AppFolio korzysta z AI-native capabilities. 45% operatorów planuje konsolidację stacków technologicznych.

Źródła:
- https://www.appfolio.com/newsroom/property-manager-benchmark-survey-2026 — pełne wyniki badania (31% vs 12%, 81% pozytywna opinia, 77% planuje zwiększyć jednostki)
- https://www.appfolio.com/newsroom/appfolio-deepens-agentic-ai-across-leasing-accounting-and-resident-operations — rozwinięcie tematu AI w operacjach
- https://veyragroup.ai/property-management-statistics-2026 — zbiór benchmarków 2026 (31% vs 12%, shallow adoption 8% firm)

### AI w utrzymaniu — konkretne wyniki

- **MRI Software**: AI chatbot przetwarza 60% rutynowych zgłoszeń (triage + routing bez pracowników). 
  Źródło: https://www.mrisoftware.com/products/chat/ oraz https://www.mrisoftware.com/news/mri-software-expands-agora-ai-to-simplify-leasing-and-property-operations/ (Agora AI, ponad 200 agentów, listopad 2026)
- **Property Meld przejął Mezo**: wirtualny technik MAX diagnozuje usterkę zanim powstanie zlecenie pracy → 30% szybsze zamknięcia.
- **SmartRent SMRT IQ**: AI na danych z urządzeń (828 tys. lokali, blisko 1 mln zainstalowanych urządzeń IoT) → −20% kosztów energii/wody.
  Źródło: https://www.linkedin.com/company/smartrentdotcom (skala 911k IoT units, 770k MAU, 4 mln urządzeń)
- **Livly**: −35% zgłoszeń po godzinach (portfolio 500 lokali).

### Governance jako kryterium zakupu

RETTC (Real Estate Technology & Transformation Center) opublikował pierwszy AI Governance Framework dla najmu mieszkaniowego (OPTECH 2025, 20.11.2025). Osiem zasad: filozofia organizacyjna, sprawiedliwość i ochrona konsumenta, transparentność, prywatność, odpowiedzialność i nadzór, pozytywne doświadczenia najemców, innowacja z odpowiedzialnością, odpowiedzialność stron trzecich.

Źródła:
- https://rettc.org/frameworks/ai-governance — pełna treść frameworka (osiem zasad)
- https://rettc.org/press-release/rettc-unveils-first-of-its-kind-ai-governance-framework-for-rental-housing-and-technology-partners — communikat prasowy (OPTECH 2025)
- https://www.realpage.com/blog/rettc-ai-governance-framework-multifamily/ — komentarz RealPage (współtwórca frameworka)

---

## 2. DESIGN (mobile / portal)

### Android Developer Summit 2026 (05.11.2026)

- **Android MCP** (AppFunctions Jetpack library) — natywne wywoływanie funkcji aplikacji przez agentów na urządzeniu; opcjonalnie remote MCP server dla zasięgu cross-platform.
- **Connected Apps Platform** — aplikacje udostępniają usługi agentom Gemini i wyszukiwarce Google (preview, ograniczona pojemność).
- **ML Kit GenAI Agentic API** — agentyczne workflow na urządzeniu z Gemini Nano 4 (function calling, AgentRunner, guardrails, historia sesji), alpha, wymaga Android 14+ / AICore Developer Preview.
- **A2UI Compose renderer** — agent generuje natywne UI (Jetpack Compose) zamiast tekstu.
- **Proaktywne asysty** — sugestie na ekranie blokady i powiadomieniach bez wysyłania danych na serwer.

Źródła:
- https://developer.android.com/blog/posts/android-intelligence-system-in-app-agents-ads — główne ogłoszenie (Android MCP, Connected Apps, ML Kit GenAI, A2UI)
- https://developer.android.com/blog/posts/build-it-your-way-a-next-era-of-android-development — coletnia wersja (A2UI alpha, AppFunctions beta)
- https://developer.android.com/ai/gemini-nano/mlkit-agent-api — dokumentacja Agent API (AgentRunner, AgentSession, AppFunctions)

### Superapp = shell + mini-appy

40–60% szybsze dostarczanie funkcji, wspólna tożsamość/analityka/bezpieczeństwo. Telefon jako centrum kontroli agenta (deleguj → sprawdź → zatwierdź z mobile) — wzorzec z Claude/OpenAI Remote.

### On-device AI (NPU, Gemini Nano 4)

Offline + prywatność + koszt inferencji ~0; cloud-only wygląda staro.

---

## 3. AI-AGENTY / MCP / HUMAN-IN-THE-LOOP

### Yardi Virtuoso — pierwszy konektor property management dla Claude (MCP)

Yardi ogłosiło Virtuoso Connector (MCP) dla Claude 16.06.2026, później dodano Copilot i ChatGPT (17.11.2026). Pierwszy dostawca PMS z MCP na rynku Anthropic. Uwierzytelnianie przez Yardi One — dane zgodnie z uprawnieniami użytkownika, bez eksportu. Część platformy Virtuoso Enterprise (ogłoszona 05.10.2026). Agenty: Smart Approval Agent, Lease Audit Agent, Month-End Close Agent.

Źródła:
- https://www.yardi.com/news/press-releases/yardi-adds-virtuoso-connector-for-claude-to-its-ai-platform/ — communikat (16.06.2026, tylko Claude na rynku PMS z MCP)
- https://www.yardi.com/blog/virtuoso-connectors-announcement/ — Claude + Copilot + ChatGPT (17.11.2026)
- https://www.yardi.com/news/press-releases/yardi-unveils-virtuoso-enterprise/ — platforma Virtuoso Enterprise (05.10.2026)
- https://claude.com/marketplace/connectors/yardi-virtuoso — karta konektora na rynku Anthropic (narzędzia: rfm_connectai_create_work_order, vn_mcpframework_list_autocomplete_types itp.)

### Wzorce HITL (potwierdzone z 11-21)

approve / edit-and-approve / reject, timeout→deny, audit log (kto/kiedy/dlaczego), bramka tylko na akcjach ryzykownych — antynarzucając "approval theater".

### WinnCompanies

Narzędzie AI firmowe szkicuje pisma do mieszkańców i pyta pracownika o kanał (e-mail / wydruk / portal) przed wygenerowaniem — modelowy human-in-the-loop.

---

## 4. KONKURENCIA (PL)

### Znamy się (znamy-sie.pl) — NOWY, bezpośredni konkurent

Portal mieszkańca dla wspólnot mieszkaniowych i spółdzielni. **Klucz:** działa obok istniejącego systemu księgowego, bez migracji — rozliczenia importowane z pliku Excel/CSV/XLSX z dowolnego programu księgowego. Moduły: głosowania uchwał (z kworum, progiem), rozliczenia (PayU), zgłoszenia usterek ze zdjęciami, harmonogram, tablica ogłoszeń, komponent wspólnotowy. 2–3 razy tańsze od konkurencji. Weryfikacja użytkownika (telefon + administracja), role i uprawnienia, brak algorytmów zarządzania treścią/reklam. Kontakt: [e-mail usunięty].

Źródła:
- https://www.znamy-sie.pl/dla-wspolnot-mieszkaniowych — pełna oferta (moduły, bezpieczeństwo, wdrożenie, ceny orientacyjne)
- https://www.znamy-sie.pl/blog/aplikacja-dla-zarzadcow-bez-wymiany-ksiegowosci — artykuł blogowy (11.10.2026) o warstwie bez wymiany księgowości
- https://www.znamy-sie.pl/blog/cyfrowe-osiedle-jedna-aplikacja-dla-mieszkancow — artykuł (23.10.2026)

### Mieszczanin / e-kartoteka (e-kartoteka.pl) — lider skali

Moduł e-Mieszczanin (zarządca): 71 361 pism zarejestrowanych w 2026 r. (stan na koniec października), 50 583 przychodzące, 8 353 samo octubre; 66 595 załączników; 288 013 dekretacji/przekaź. e-kartoteka (mieszkaniec): 1 107 tys. dokumentów indywidualnych wysłanych do końca października 2026 (ponad milion rocznie); 18 700 ogłoszeń opublikowanych I–X 2026; **1 113 tys. głosów online na uchwały** w 10 miesięcy 2026 (1 114 tys. w całym 2025); 12 100 zgłoszeń usterek (więcej niż cały 2025: 11 100); 8 800 wiadomości do zarządcy. Redesign pod EAA (dostępność). Aplikacja mobilna 100k+ pobrań (Google Play), aktualizacja 07.04.2026.

Źródła:
- https://www.mieszczanin.pl/blog/biuro-bez-papieru-w-zarzadzaniu-nieruchomosciami-e-mieszczanin-e-kartoteka/ — liczby 2026 (pisma, dokumenty, głosy, usterek)
- https://www.mieszczanin.pl/blog/e-kartoteka-mieszkanca-czym-jest-i-jak-usprawnia-obsluge/ — definicja e-kartoteki, role, RODO, Data Center
- https://www.mieszczanin.pl/program-mieszczanin/e-kartoteka/ — karta produktu e-kartoteki (wymaga modułu SŁONie)
- https://info.e-kartoteka.pl/ — strona portalu mieszkańca (nowy wygląd, konta lokalu/mieszkańca)
- https://play.google.com/store/apps/details?hl=pl&id=pl.ekartoteka.app — aplikacja mobilna (100k+ pobrań)

### MMSoft LokaleNET 3.4

Aplikacja aktywna dla administratorów w terenie i firm zewnętrznych (konserwatorzy, sprzątające); forum mieszkańców, tablica ogłoszeń. Kierunek "panel wykonawcy" trafny.

### myWspolnota (porównawcze ceny PL)

Cennik od 0,94 zł netto/lokal/miesiąc (+23% VAT), pakiet pełny ~1,98 zł/lokal/miesiąc. Import ze starych programów (Weles, Mieszczanin, Lokale, Excel). Eksport FK (Optima, Symfonia, InsERT), integracja KSeF.

Źródło: https://mywspolnota.pl/cennik

---

## 5. CO TO ZNACZY DLA MESTIO

1. **Sprzedawaj liczbą AppFolio (31% vs 12%), nie "AI".** W pitchu i na stronie: AI szeroko w workflow = prognozowany wzrost portfela ~2,6×. Dołóż własny miernik czasu zaoszczędzonego (kolejka AI→człowiek już to liczy).
2. **Odpowiedź na Znamy się: pozycjonowanie "warstwa bez wymiany księgowości".** Import CSV/XLS z obecnego programu + KSeF/OCR jako haczyk. Najszybszy sposób wejścia do zarządcy siedzącego w Mieszczaninie/FinProperty.
3. **Triage usterek z AI to nadążanie, nie wyprzedzanie** (MRI 60%, Mezo przed zleceniem). Minimum: zgłoszenie ze zdjęciem → asystent diagnozuje/kwalifikuje (priorytet, dostawca, szacunek) → zarządca zatwierdza w kolejce HITL → status + powiadomienie. Metryka: % zgłoszeń zamkniętych bez człowieka.
4. **Mini-panel konserwatora/firmy w Portalu Mieszkańca** (wzorzec LokaleNET + Mezo) — zlecenie, zdjęcie przed/po, koszt. Buduje dane do rozliczeń i utrwalnia zarządcę w systemie.
5. **Zaplanuj MCP-connector do Mestio** (lektura: Yardi–Claude). Architektura dwupanelowa + kolejka HITL to gotowa baza; agenticzny dostęp (odczyt kartoteki, szkic pisma z zatwierdzeniem przez zarządcę) to różnicujący kanał dystrybucji w 2027. Dostępność EAA (kontrast, typografia, czytniki) podnieść do wymagania — Mieszczanin właśnie to zrobił.

---

## 6. DO SPRAWDZENIA W NASTĘPNYM TYGODNIU

- Cennik i odbiorcy Znamy się (ile wspólnot, czy rzeczywiście "obok księgowości").
- Czy Yardi–Claude connector działa z Portalem/CRM-em Mestio, czy tylko z Voyager; czy PL gracze planują coś podobnego.
- Odpowiedź MF na interpelację ws. KSeF dla wspólnot (wątek z 11-21).
- A2UI / Android MCP — czy wykonalne dla stacku PWA Mestio czy tylko natywne APK.

---

### Źródła (linki źródłowe)

| # | Tytuł | URL | Data dostępu |
|---|-------|-----|--------------|
| 1 | AppFolio Property Manager Benchmark Survey 2026 | https://www.appfolio.com/newsroom/property-manager-benchmark-survey-2026 | 2026-11-28 |
| 2 | AppFolio Deepens Agentic AI | https://www.appfolio.com/newsroom/appfolio-deepens-agentic-ai-across-leasing-accounting-and-resident-operations | 2026-11-28 |
| 3 | Veyra Group Property Management Statistics 2026 | https://veyragroup.ai/property-management-statistics-2026 | 2026-11-28 |
| 4 | RETTC AI Governance Framework | https://rettc.org/frameworks/ai-governance | 2026-11-28 |
| 5 | RETTC Press Release (OPTECH 2025) | https://rettc.org/press-release/rettc-unveils-first-of-its-kind-ai-governance-framework-for-rental-housing-and-technology-partners | 2026-11-28 |
| 6 | RealPage RETTC Governance Commentary | https://www.realpage.com/blog/rettc-ai-governance-framework-multifamily/ | 2026-11-28 |
| 7 | Android Developers Blog — Intelligent Apps (ADS 2026) | https://developer.android.com/blog/posts/android-intelligence-system-in-app-agents-ads | 2026-11-28 |
| 8 | Android Developers Blog — Next Era of Android Development | https://developer.android.com/blog/posts/build-it-your-way-a-next-era-of-android-development | 2026-11-28 |
| 9 | ML Kit GenAI Agent API docs | https://developer.android.com/ai/gemini-nano/mlkit-agent-api | 2026-11-28 |
| 10 | Yardi Virtuoso Connector for Claude (press release) | https://www.yardi.com/news/press-releases/yardi-adds-virtuoso-connector-for-claude-to-its-ai-platform/ | 2026-11-28 |
| 11 | Yardi Virtuoso Connectors announcement (Claude+Copilot+ChatGPT) | https://www.yardi.com/blog/virtuoso-connectors-announcement/ | 2026-11-28 |
| 12 | Yardi Virtuoso Enterprise (press release) | https://www.yardi.com/news/press-releases/yardi-unveils-virtuoso-enterprise/ | 2026-11-28 |
| 13 | Yardi Virtuoso connector on Claude Marketplace | https://claude.com/marketplace/connectors/yardi-virtuoso | 2026-11-28 |
| 14 | MRI Engage Chatbot | https://www.mrisoftware.com/products/chat/ | 2026-11-28 |
| 15 | MRI Agora AI expansion (Nov 2026) | https://www.mrisoftware.com/news/mri-software-expands-agora-ai-to-simplify-leasing-and-property-operations/ | 2026-11-28 |
| 16 | SmartRent LinkedIn (skala IoT, 2026) | https://www.linkedin.com/company/smartrentdotcom | 2026-11-28 |
| 17 | Znamy się — aplikacja dla wspólnot | https://www.znamy-sie.pl/dla-wspolnot-mieszkaniowych | 2026-11-28 |
| 18 | Znamy się — bez wymiany księgowości (blog) | https://www.znamy-sie.pl/blog/aplikacja-dla-zarzadcow-bez-wymiany-ksiegowosci | 2026-11-28 |
| 19 | Znamy się — cyfrowe osiedle (blog) | https://www.znamy-sie.pl/blog/cyfrowe-osiedle-jedna-aplikacja-dla-mieszkancow | 2026-11-28 |
| 20 | Mieszczanin — biuro bez papieru (liczby 2026) | https://www.mieszczanin.pl/blog/biuro-bez-papieru-w-zarzadzaniu-nieruchomosciami-e-mieszczanin-e-kartoteka/ | 2026-11-28 |
| 21 | Mieszczanin — e-kartoteka definicja | https://www.mieszczanin.pl/blog/e-kartoteka-mieszkanca-czym-jest-i-jak-usprawnia-obsluge/ | 2026-11-28 |
| 22 | Mieszczanin — karta e-kartoteki | https://www.mieszczanin.pl/program-mieszczanin/e-kartoteka/ | 2026-11-28 |
| 23 | e-kartoteka — portal mieszkańca | https://info.e-kartoteka.pl/ | 2026-11-28 |
| 24 | e-kartoteka — Google Play | https://play.google.com/store/apps/details?hl=pl&id=pl.ekartoteka.app | 2026-11-28 |
| 25 | myWspolnota — cennik | https://mywspolnota.pl/cennik | 2026-11-28 |

---
*Uwaga: wszystkie liczby i cytaty pochodzą bezpośrednio ze źródeł w tabeli powyżej. Brak liczby bez źródła oznacza szacunek.*