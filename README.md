# Mestio — kompendium wiedzy (dla Perplexity)

Zestaw badawczy z 2026-12-05: jak zbudować Mestio — polski SaaS dla zarządców nieruchomości i wspólnot mieszkaniowych (portal mieszkańca, zgłoszenia usterek, głosowania, rozliczenia, rynek wykonawców). Zebrane przez Hermes Agent na podstawie badań publicznych źródeł; każda liczba w plikach ma link i datę.

**To jest punkt wyjścia, nie prawda objawiona** — Perplexity ma weryfikować źródła, wyjść poza te ustalenia i oznaczać FAKT vs WNIOSKOWANIE vs REKOMENDACJA.

## Kolejność czytania / wklejania do Perplexity

1. `01-MASTER-BRIEF-BUDOWA-MESTIO.md` — główny brief: kontekst zamrożony, konkurencja PL+świat w skrócie, bezpieczeństwo/izolacja AI, pytania, format odpowiedzi.
2. `02-METODA-MIGRACJI-DANYCH.md` — legalna ścieżka przeniesienia danych (faktury, rozrachunki) po poprzednim operatorze + 23 pytania.
3. `03-WZORY-DOKUMENTOW-SZKICE.md` — szkice: klauzula RODO art. 13, umowa powierzenia art. 28, regulamin portalu (v0.1, nie do podpisu bez prawnika).
4. `04-KONKURENCJA-PL-BIALY-WYWIAD.md` — Weles3 (deep-dive: cennik 1,60–2,10 zł/lokal/m-c, szablony umów), eMieszkaniec, iMieszkaniec, MMSoft, GRANOS + wynik: brak wprost zakazu scrapingu.
5. `05-KONKURENCJA-SWIAT-ONDEVICE-AI-MCP.md` — AppFolio/Buildium/Vantaca/CINC/Proprietio/DoorLoop/RentRedi/Yardi/Entrata: ceny, AI, certyfikaty; on-device AI (Apple FM ~3B, Gemini Nano); **prostowanie mitu MCP: rzeczywiste 41% w produkcji (Stacklok, n=300), nie „78%"**.
6. `06-PROTOKOL-WELES3-WERYFIKACJA.md` — odpowiedzialna weryfikacja na koncie produkcyjnym Weles3 (read-only, własny zasób, dokumentacja kroków) + pytania prawne.
7. `07-MOST-NEIGHBOURHOOD-WATCH.md`, `08-MOST-REFERRAL-HUB.md` — „most daleki": mechanizmy z obcych domen (weryfikacja mieszkańca GPS, autoblur twarzy, triage skierowań ≡ triage awarii, SLA per kategoria, idempotentny intake) mapowane na moduły Mestio.
8. `09-TRANSFER-DALEKI-11-KART.md` — 11 kart mechanizmów z obcych dziedzin (open-data leady, DCAL wiarygodność predykcji, kalkulatory zbrojenia, inspekcja przepustów…) z progami pomiaru.
9. `10-TRENDY-TYGODNIOWE-2026-12-05.md`, `11-TRENDY-2026-11-28-Z-LINKAMI.md` — trendy rynku (AI w portalach, super-app, MCP/HITL, konkurencja PL: OsiedleApp, myWspolnota, GateLynk, Yonelio).
10. `99-ZRODLA-WSZYSTKIE-LINKI.md` — **indeks wszystkich linków** z wszystkich plików (205 zdeduplikowanych pozycji), pogrupowany wg pliku.

## Część II: biały wywiad USA — systemy zgłoszeń (badanie 2026-12-05, nie tylko nieruchomości)

11. `12-SYSTEMY-311-MIEJSKIE-USA.md` — 311/CRM miejskie: SeeClickFix/CivicPlus, Open311 (standard), Tyler PublicStuff, Cityworks, QAlert/Catalis, GovPilot, Accela (App Sandbox), Granicus/CitySourced (sandbox STG/TST), Salesforce Public Sector. Antywzorce security do NIE kopiowania (hasła w query string, RCE 2016 Accela).
12. `13-PLATFORMY-WORK-ORDER-USA.md` — maintenance/work order: Property Meld+Mezo, Buildium (API Sandbox), UpKeep, Fiix, ServiceTitan (ISO 27001), Jobber, Housecall Pro; trial/sandbox/mapa certyfikatów.
13. `14-PORTALE-REZYDENTA-HOA-USA.md` — portale rezydenta: AppFolio FolioSpace, Buildium Resident Center, Vantaca Home (Inbox-hub), CINC Connect (entry permission), RentRedi (wymuszone 2FA), Enumerate/Engage; wzorce dokumentacji per-rola.
14. `15-ENTERPRISE-TICKETING-SERVICE-DESK.md` — Zendesk, Freshdesk, Jira Service Management, ServiceNow (FedRAMP High), HubSpot (tickets w CRM), Intercom (regionalne endpointy), Zoho Desk (API credits); sandboxy/trial per platforma; pułapka: ISO 27001 HubSpot = certyfikat AWS, nie HubSpot.

## Co wnosi Mestio (tezy do sprawdzenia)

- HITL („AI przygotowuje, człowiek zatwierdza") jako weryfikowalna cecha, nie marketing — GRANOS już gra tym hasłem.
- Luki vs konkurencja PL: e-doręczenia (art. 32 UWL), głosowania ważone udziałem z KW, QR-zgłoszenia bez logowania, sandbox demo, offline PWA, publiczne wzory RODO.
- Izolacja AI: dane finansowe/osobowe tylko na własnej infrastrukturze (model lokalny na VPS); zdjęcia mieszkańców z autoblurem twarzy/tablic i usuniętym EXIF lokalnie.
- Metoda migracji danych przez agenta z loginem klienta — bez zakazów w regulaminach, ale z formalną ścieżką (upoważnienie wspólnoty jako ADO + umowa powierzenia art. 28 + akceptacja narzędzia przez usługodawcę).

## Czego tu nie ma

Kodu aplikacji, danych klientów, sekretów, danych logowania, adresów infrastruktury, mockupów. Kopie źródłowe: prywatne repo wiedzy (nie publiczne).

## Integralność

MD5 plików podane w odpowiedzi do weryfikacji. Wszystkie badania wykonane 2026-12-05; ceny i statusy zmieniają się — otwieraj cenniki ponownie, nie cytuj tego repo jako „aktualnego stanu rynku".

## Słowniczek

ADO = administrator danych osobowych · umowa powierzenia = art. 28 RODO · e-BOK = elektroniczne biuro obsługowe · KSeF = Krajowy System e-Faktur · UWL = ustawa o własności lokali · HITL = human-in-the-loop · „most daleki" = przeniesienie mechanizmu z obcej domeny · MCP = Model Context Protocol · PWA = Progressive Web App
