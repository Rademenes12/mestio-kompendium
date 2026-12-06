# Deep-dive: myWspolnota (mywspolnota.pl) — stan na 6.12.2026

Kontekst: badanie konkurencji dla Mestio po pytaniu Pawła („mają analizę faktur przez AI"). Metodologia: wszystkie cytaty z bezpośredniego pobrania stron (HTML/RSC), FAQ (schema.org Q&A), payloadów JS klienta i interakcji przeglądarką; RDAP z rdap.dns.pl. Biały wywiad — tylko publiczne źródła.

## Kluczowe wnioski

1. **Młody, anonimowy prawnie operator** — domena zarejestrowana 11.09.2026 (~3 mies.), rejestrant schowany (OVH); w regulaminie i stopce brak NIP/REGON/nazwy spółki. Dla B2B SaaS finansów wspólnot = luka zaufania.
2. **Realna oś kosztów:** 125/299/749 zł netto (do 50/150/500 lokali), interpolacja liniowa, rocznie ×0,9, pakiety modułowe ×0,7 (np. 85 lokali rocznie → 1,98 zł/lokal, 168 zł/mies.); dysk S3 0,15 zł/GB/mies.; 30 dni darmo, bez karty, bezpłatny import.
3. **Demo to klikalny symulator bez logowania** (`/demo`, `?role=manager|resident`) — mock data („Zielony Park", 32 lokale); realny KSeF/bank dopiero na koncie.
4. **„AI analiza faktur" NIE istnieje w ofercie publicznej** — skan 15 podstron + payloady RSC/JS (regexy AI/sztuczna inteligencja/OCR/openai) = 0 trafień. Mają: **moduł KSeF** (pobieranie faktur kosztowych, numery KSeF, archiwizacja) i **algorytmiczne parowanie MT940** („100 wpłat z 4 h → 30 s").
5. **Dokumenty prawne konkretne, z wyjątkiem anonimowości operatora:** SLA 99,5%/mies., DPA RODO, wypowiedzenie 1 mies., 30 dni na eksport po zakończeniu, tryb „Wspólnota Samorządna" po rezygnacji zarządcy.
6. **Znalezisko bezpieczeństwa:** publiczny payload `/cennik` embeduje **11 realnych wspólnot z internal-ID** (Inflancka 31 Łódź, Zagajnikowa 131, „Wspólnota Małgorzata", imiona/nazwiska, `id` bazodane) — przeciek danych klientów produkcyjnych do komponentu kalkulatora. Realne narażenie RODO dla młodego produktu.
7. Migracja konkurencji wprost: „importujemy z Weles, Mieszczanin, Lokale, Excel" — celują w przejmowanie klientów Weles3/Mieszczanin.

## 1. Produkt i identyfikacja

Portal Mieszkańca i Zarządcy Wspólnot (SaaS, Next.js/chmura): „Finanse, uchwały online z kworum, zgłoszenia usterek, komunikacja i dokumenty — w jednym portalu dla mieszkańców i zarządcy." Kontakt: admin@mywspolnota.pl, +48 515 099 373. RDAP: rejestracja 11.09.2026, registrar OVH SAS, rejestrant schowany.

## 2. Cennik (FAQ, cyt.)

„3 oficjalne pakiety: **Pakiet Pełny** (100% funkcji), **Pakiet Czynsze i kartoteka** (−30%), **Pakiet Głosowania i usterki** (−30%). Stawki bazowe Pakietu Pełnego (netto): do 50 lokali — 125 zł (113 zł rocznie), do 150 — 299 zł (269 rocznie), do 500 — 749 zł (674 rocznie, już od 0,94 zł/lokal), powyżej 500 — dedykowane warunki B2B z bezpłatną migracją baz."
Dysk S3: „+1 GB na lokal (do 50 GB), każdy rozpoczęty 1 GB = 0,15 zł netto/mies., transfer nielimitowany, dodawanie plików nie jest blokowane". Rocznie −10%. Klauzula: cennik = „zaproszenie do zawarcia umowy (art. 71 k.c.)", wiążąca jest indywidualna Umowa Licencyjna.

## 3. Funkcje (4 moduły)

① Głosowania i Uchwały (kworum na żywo udziałami, karty PDF dla „wykluczonych cyfrowo", protokoły DOCX/PDF; obsługa art. 23 UWL — udziałowy i „jeden właściciel = jeden głos"); ② Finanse & E-kartoteka (saldo 24/7, zaliczki, liczniki, archiwum PDF); ③ Płatności QR ZBP (0 zł prowizji; „nie jesteśmy instytucją płatniczą"); ④ Usterki & HelpDesk (QR na klatce, zdjęcia, dyspozytornia).

## 4. Integracje

- **Eksport FK:** Comarch Optima (XML), Symfonia (TXT 3.0), InsERT Rewizor (EDI++), CSV.
- **MT940:** import z każdego polskiego banku, auto-parowanie po subkontach.
- **KSeF:** „pełna zgodność z przepisami" — pobieranie faktur kosztowych, archiwizacja, rejestr.

## 5. Regulamin (akt. 20.10.2026)

Umowa: Umowa Licencyjna SaaS + DPA zgodna z RODO; czas nieokreślony, wypowiedzenie 1 mies.; 30 dni na bezpłatny eksport danych po zakończeniu; grace 7/14 dni; SLA 99,5%/mies.; reklamacje 14 dni; dane mieszkańców bezpłatne; zmiany regulaminu z 14-dniowym wyprzedzeniem; prawo polskie.

## 6. RODO

Dwa ADO: mieszkańcy/rozliczenia → **Wspólnota** (operator = procesor na DPA); formularz kontaktowy → operator. Zakres danych: adres lokalu, kod domofonu, subkonto, historia wpłat i głosów, IP + znaczniki czasu (audytowalność głosowań). Podstawy: art. 6(1)(b),(c),(f). Cookies „wyłącznie techniczne" — ale banner mówi o „statystykach" i CSP zawiera GTM (rozbieżność). Brak IOD z imienia.

## 7. Bezpieczeństwo

Deklaracje: OVH Warszawa ISO 27001, „dane nie opuszczają Polski", TLS 1.3/AES-256, 2FA (E-mail/TOTP), rejestr audytu, kopie dzienne. Techniczna weryfikacja HEAD: HSTS preload ✓, XFO ✓, nosniff ✓, Permissions-Policy ✓; CSP z unsafe-inline/eval (osłabia XSS). Szyfrowanie opisane błędnie jako „end-to-end". Brak podstrony bezpieczeństwa.

## Źródła (data dostępu 2026-12-06)

- https://mywspolnota.pl (+ /program-do-zarzadzania-wspolnota, /glosowanie-uchwal-online, /e-kartoteka-lokalu, /dla-zarzadcow, /dla-wspolnot, /cennik, /demo, /platnosci-kodem-qr, /zglaszanie-usterek, /funkcje, /faq, /regulamin, /polityka-prywatnosci, /login, /register)
- RDAP: rdap.dns.pl (domena mywspolnota.pl)
