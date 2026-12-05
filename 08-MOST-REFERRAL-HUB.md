---
tags: [perla, gem, mestio]
repo: ricardoasouz/referral-hub
url: https://github.com/ricardoasouz/referral-hub
licencja: MIT
jezyk: Java (Spring Boot), TypeScript (Angular)
gwiazdki: 0
projekt: mestio
data_przechwytu: 2026-12-05
zrodlo: wskazane ręcznie przez Pawła (Telegram)
werdykt: WZORCE (MIT — kod wolno, ale stack inny: bierzemy mechanizmy pod Supabase)
dzien: 2026-12-05
---

# ricardoasouz/referral-hub

**Co to jest.** Przyjęcie i triage ambulatoryjnych skierowań medycznych (GP → specjalista) dla grupy szpitalnej: dwa kanały wejścia (JSON i XML z XSD), idempotentny intake, workflow Received→triaged→scheduled→completed/rejected z audytem i optimistic lockingiem (409), powiadomienia zwrotne przez transactional outbox→Kafka, dzienny raport SLA (przekroczone czasy oczekiwania) bez danych osobowych. Java 21, Spring Boot, Kafka, PostgreSQL, Angular 22, Testcontainers, CI z CodeQL/Trivy/Gitleaks, budowane z AI (Claude Code). ★0, utworzone 04.12, portfolio z danymi fikcyjnymi.

## Daleki most: medyczne skierowanie → zgłoszenie awarii w Mestio

Izomorfizm domen: **skierowanie (GP → specjalista, lista oczekujących, target czasu) ≡ awaria (mieszkaniec → zarządca → wykonawca, SLA naprawy)**. Oba = przyjęcie → klasyfikacja pilności → kierowanie do zasobu → informacja zwrotna → raport przekroczeń.

1. **Dwa kanały, jeden schemat:** intake zgłoszeń awarii z wielu kanałów (portal, e-mail, telefon/CSV z systemu zarządcy, przyszły Weles-import) na WSPÓLNY schemat walidacji — XML/CSV parsowane bezpiecznie (bez XXE), każdy błąd zwracany z numerem linii naraz (UX formularza: użytkownik widzi wszystkie błędy, nie po jednym).
2. **Idempotentny intake:** ID wiadomości unikalny — retry z e-maila/SMS/reimportu z Weles3 NIGDY nie tworzy duplikatu zgłoszenia. Nasz standard: test podwójnego uruchomienia w Definition of Done.
3. **Workflow triage:** Received → triaged → scheduled → completed / rejected; **każda zmiana audytowana**; optimistic locking = dwie osoby nie nadpisują sobie zgłoszenia (409) — dokładnie nasza kolejka AI→człowiek: AI proponuje triage (pilność, kategoria), człowiek zatwierdza.
4. **Target czasu oczekiwania per specyficzność:** w medycynie per specjalizacja; u nas **SLA per kategoria awarii** (przeciek zimą ≠ zardzewiały zamykacz bramy) + **dzienny raport CSV przekroczonych** SLA bez danych osobowych — pod rozliczenie 1% i kar umownych wykonawców.
5. **Transactional outbox:** powiadomienia zwrotne do zgłaszającego (mieszkaniec) i wykonawcy w kolejności, konsument idempotentny, porażki do dead-letter — w Supabase: tabela outbox + worker (cisza nocna 23–06), żeby status nie zgubił się przy awarii.
6. **Operacyjność jako pierwsza klasa:** Problem Details RFC 9457, correlation ids od przeglądarki do workera, runbook + alert rules — praktyka do przeniesienia w moduł zgłoszeń (dowód dla klienta B2B: „widzimy, co się stało i kiedy").
7. **DevSecOps repo jako wzorzec:** Gitleaks w CI, SBOM (CycloneDX), AI review w CI, nie-root kontenery — wzorzec dla naszych repo.

**Werdykt:** WZORCE (MIT). Stack obcy (Java/Angular/Kafka) — nie kopiujemy kodu; mechanizmy implementujemy w naszym stacku (Supabase/Vercel/VPS). Archiwum 1:1: `archiwum-1:1 (VPS)
