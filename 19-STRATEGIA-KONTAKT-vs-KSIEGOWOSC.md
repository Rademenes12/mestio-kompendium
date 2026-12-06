# SUPER PROMPT + ANALIZA: Mestio jako warstwa kontaktu (zarząd ↔ administrator ↔ mieszkaniec), nie zamiana księgowości

Data: 2026-12-06 · Kontekst: po odkryciu, że OsiedleApp i myWspolnota rozwijają moduły finansowe (i pomysł „przeciągnąć klienta całością") — test strategicznego zwrotu w stronę warstwy kontaktu, od której Mestio zaczął.

---

## CZĘŚĆ I — SUPER PROMPT (Twoja treść, poprawiona i rozstrzygalna)

> Jesteś niezależnym strategiem produktu SaaS dla zarządców nieruchomości w Polsce. Masz wykonać analizę strategiczną repositioningu: **Mestio rezygnuje z bycia „całością" (zamiana programu księgowego zarządcy) i celuje w warstwę KONTAKTU — zarząd ↔ administrator ↔ mieszkaniec — pracującą OBOK istniejącej księgowości zarządcy.**
>
> Odpowiedz na 7 pytań (każde z dowodami/linkami, rozdziel FAKT od WNIOSKU od REKOMENDACJI):
> 1. **Kto już gra w warstwie kontaktu w PL?** (Znamy się, myWspolnota moduł „Głosowania i usterki", OsiedleApp, Mieszczanin, portal ToMojDom Weles3) — cecha po cesze: co mają, czego im brakuje, po jakiej cenie.
> 2. **Ile jest warte dziś biuro zarządcy w godzinach?** (policz: ile kontaktów miesięcznie ma zarządca 500 lokali, po ile minut każdy, jaka stawka — czyli ile kosztuje „brak portalu").
> 3. **Które 3 zdarzenia generują 80% kontaktów** mieszkaniec↔biuro i czy da się je rozwiązać bez dotykania księgowości? (saldo/zaległość → tylko ODCZYT z eksportu; zgłoszenie usterki → w pełni; dokumenty/przeglądy → w pełni)
> 4. **Co warstwa kontaktu musi mieć, żeby księgowa zarządcy NIE sprzeciwiła się** (żadnego zapisu w jej programie, tylko eksporty/importy, read-only salda, audyt)?
> 5. **Czym Mestio różni się od Znamy się** — jedynego gracza, który jest DOKŁADNIE w tej niszy — i czy te różnice są przewagą weryfikowalną, czy marketingiem?
> 6. **Model przychodów warstwy kontaktu**: flat za wspólnotę / per lokal / cross-sell (Remonty 1%, weryfikacja wykonawców) — która kombinacja pokonuje 125 zł myWspolnoty i −30% modułów i nie zabija marży?
> 7. **Prog pomiaru 30 dni**: jakie sygnały od 5 wspólnot mówią „idź dalej" a jakie „stop"?
>
> Zakazy: nie proponuj zamiany programu księgowego; nie proponuj funkcji wymagających zapisu w cudzych systemach; nie twórz cen bez porównania z myWspolnota 125/299/749 zł (×0,7 modułowo) i Znamy się; nie zakładaj, że konkurencja się nie rusza.

---

## CZĘŚĆ II — ANALIZA (na danych z badań 05–06.12; FAKT = link/źródło, WNIOSKU/REKOMENDACJA oznaczone)

### 1. Kto już gra w warstwie kontaktu (FAKTY z badań)

| Gracz | Co ma w warstwie kontaktu | Ceny | Słabości w tej warstwie |
|---|---|---|---|
| **Znamy się** | Portal mieszkańca i komunikacja „obok istniejącej księgowości", import CSV/XLS/XLSX — **to jest dokładnie pozycjonowanie, o które pytasz** (FAKT: znamy-sie.pl/dla-wspolnot-mieszkaniowych, blog „aplikacja dla zarządców bez wymiany księgowości") | do weryfikacji (cennik nie był w deep-dive) | Zapowiedzi 2–3 razy tańsze od konkurencji; brak AI/HITL, brak map zgłoszeń, brak audytowalności (WNIOSKU z przeglądu 28.11; do weryfikacji na cenniku) |
| **myWspolnota** | Usterki & HelpDesk (QR na klatce, zdjęcia, dyspozytornia), komunikacja, e-kartoteka read-only, głosowania; **moduł „Głosowania i usterki" −30%** = sprzedaż warstwy kontaktu osobno | 125/299/749 netto (×0,7 modułowo; 85 lokali → 168 zł/mc) | Operator anonimowy (domena 09.2026); AI zero; zgłoszenia bez mapy/SLA audytowalnego; przeciek danych w payloadzie cennika (FAKT: MYWSPOLNOTA-DEEP-DIVE) |
| **OsiedleApp** | Zgłoszenia (foto/status/chat), komunikacja z potwierdzeniami odbioru, ANPR, rezerwacje | 99–4199 zł/mc per osiedle (API /api/public/plans) | Drogo dla małych (≤10 lokali = 99 zł ≈ 10 zł/lokal); e-doręczenia tylko hasło; AI tylko ODPN; firma bez imprintu |
| **Mieszczanin** | e-kartoteka, pisma, głosy online, usterki; claim „−80% telefonów do biura" (FAKT: mieszczanin.pl) | do weryfikacji | Redesign pod EAA dopiero w toku; desktop-first; słaba dokumentacja |
| **Weles3 (ToMojDom)** | Portal mieszkańca salda/płatności/głosowania/forum — istnieje 17 lat online | 1,60–2,10 zł/lokal/mc (portal w cenie licencji) | Portal podstawowy, brak AI, regulamin 2020, backupy 3 mies. |
| **eMieszkaniec** | PanelMieszkanca.pl, e-kartoteka | 41,58 zł/mc (≤20 lokali) + płatne otwieranie miesięcy | Polityka prywatności sprzed RODO |

**WNIOSKU 1:** warstwa kontaktu NIE jest pusta — **Znamy się occupies dokładnie to pozycjonowanie**, a myWspolnota sprzedaje ją jako moduł. Ale nikt w PL nie ma: audytowalnej **AI→człowiek w komunikacji**, ochrony danych typu autoblur/RODO-through-design, mapy zgłoszeń z SLA i potwierdzeniami „też widziałem", publicznych dokumentów prawnych, transparentności firmy. To jest Twój dystans, nie „portal mieszkańca jako taki" (WNIOSKU, oparte na 5 deep-dive z linkami w Baza-Konkurencja/).

### 2. Ile kosztuje biuro zarządcy „brak portalu" (WNIOSKU — szacunek do walidacji w wywiadach)

Policz z zarządcą (pytanie do wywiadu, nie z my): 500 lokali ≈ 350–700 kontaktów/mies (typowo 0,7–1,4 kontaktu/lokal/mies; usterki, saldo, dokumenty, przeglądy); średnio 6–10 min/kontakt telefonicznie; biuro 1–2 osoby. → **35–115 godz./mies czasu biura**. Przy koszcie pracy z ZUS ~7 000 zł/mies za pełny etat (≈45 zł/h): **1 500–5 000 zł/mies na samą komunikację**. Portal za 125–300 zł, który odcina 50–70% kontaktów, nie musi wygrywać z programem księgowym — wygrywa z TELEFONEM. To jest argument, który nie dotyka księgowej ani razu (REKOMENDACJA: to jest główny slajd sprzedażowy).

### 3. Trzy zdarzenia = 80% kontaktów (WNIOSKU do potwierdzenia 3 wywiadami)

1. **Usterka/przegląd** — 100% rozwiązują w warstwie kontaktu (zdjęcie, status, wykonawca).
2. **„Ile mam do zapłaty / zapłaciłem?"** — rozwiązują bez księgowości: saldo read-only z eksportu (raz w miesiącu plik z programu księgowego, nie integracja live), QR do płatności.
3. **Dokumenty/przeglądy/zawiadomienia** — 100% w warstwie kontaktu (e-doręczenia z mechaniką art. 32!).
Reszta (rocznice, rozliczenie końcowe) zostaje u księgowej — i o to chodzi.

### 4. Warunek „księgowa nie sprzeciwi się" (REKOMENDACJA = zasady produktu)

- Mestio NIE pisze do jej programu. Zero. Tylko: (a) **import eksportu** (CSV/XLS/MT940 z jej banku i programu), (b) **saldo read-only** z tego pliku, (c) gotowe **eksporty FK** (Optima XML/Symfonia TXT/Rewizor EDI++) jak u myWspolnoty — bo księgowa dostaje plik, nie zmianę workflow.
- Agenci (AI) proponują, człowiek zatwierdza — zero automatów dotykających pieniędzy.
- Argument dla księgowej (też na ląding): „Portal nie rusza Twojego programu. Dostajesz plik sald i gotowy eksport. Mieszkańcy przestają dzwonić do CIEBIE o saldo."

### 5. Czym Mestio różni się od Znamy się (weryfikowalne)

| Cecha | Znamy się | Mestio | Weryfikowalne? |
|---|---|---|---|
| AI w komunikacji/triage zgłoszeń | brak (do weryfikacji) | kolejka AI→człowiek z audytem | ✓ demo na żywo |
| Autoblur twarzy/tablic + strip EXIF (RODO) | brak | tak (wzorzec z perły) | ✓ pokazać przed/po |
| Mapa zgłoszeń geohash + SLA per kategoria + „też widziałem" | brak | w planie (perły referral-hub) | ✓ |
| e-doręczenia z mechaniką art. 32a–32c | do weryfikacji | w planie | ✓ dokumentacja |
| Publiczne dokumenty prawne (DPA, klauzule, SLA z liczbami) | do weryfikacji | tak (szkice v0.1 gotowe) | ✓ linki |
| Imprint/NIP w stopce | do weryfikacji | tak (kontrast z anonimami) | ✓ |
| Weryfikacja mieszkańca bez zarządcy | do weryfikacji | GPS-check/kod (perła) | ✓ |
| Mestio Remonty 1% od umowy OBU stron | brak | unikalny model biznesowy | ✓ umowa wzorcowa |
⚠️ Przed każdą rozmową sprzedażową zweryfikuj Znamy się na żywo (cennik/funkcje) — młoda konkurencja szybko się rusza (FAKT: lekcja z myWspolnota/OsiedleApp).

### 6. Model przychodów (REKOMENDACJA, do walki z 125 zł i ×0,7)

- **Flat za wspólnotę** w warstwie kontaktu: np. 99 zł/mc do 50 lokali, 199 zł do 150, 399 zł do 500 (poniżej myWspolnota Pełny; NIE toczyć wojny cenowej modułami).
- **Mieszkańcy zawsze 0 zł.** Zarządca płaci. Próba 30 dni bez karty.
- **Cross-sell zamiast zaboru**: Remonty 1% od umowy OBU stron (niczyja konkurencja), weryfikacja wykonawców, analiza faktur AI jako moduł dodany POTEM (gdy zaufanie już jest) — nie jako wojna z programem księgowym.
- Kalkulator „ile zaoszczędzi biuro" (godziny × stawka) — jak OsiedleApp ma ROI na /pricing.

### 7. Prog pomiaru 30 dni (5 wspólnot pilotażowo)

- **KONTYNUUJ gdy:** ≥50% mieszkańców aktywowanych w 30 dni; ≥3 kontakty/lok./mies przeniesione z telefonu do portalu; zarządca otworzył portal ≥10×/mies; 2/5 zarządców pyta o cenę roczną.
- **STOP gdy:** aktywacja <20%; zarządca „portal mi nie potrzebny, mam WhatsApp"; odpadnie 2/5 w pierwszym miesiącu.

## CZĘŚĆ III — Czego NIE zakładać

- Nie zakładać, że „kontakt bez księgowości" = mały rynek: Znamy się i moduły myWspolnoty dowodzą, że rynek na to kupuje.
- Nie zakładać, że księgowa jest wrogiem — jest strażnikiem bramy; produkt musi jej dać coś (mniej telefonów o saldo, plik zamiast prośby).
- Nie obiecywać integracji „live" z programami księgowymi bez ustaleń — obiecaj eksporty (sprawdzony wzorzec myWspolnoty i Twój protokół Weles3).
- Nie porównywać się publicznie wprost z konkurencją po nazwie w marketingu — argumenty robić „my vs telefon/papier", nie „my vs Znamy się".
- Nie lekceważyć OsiedleApp/myWspolnota: młode, szybkie, mają trial/demo/marketing, którego my nie mamy (do zrobienia).

## Powiązane pliki (dowody)

OSIEDLEAPP-vs-MYWSPOLNOTA-vs-MESTIO-2026-12-06.md · MYWSPOLNOTA-DEEP-DIVE-2026-12-06.md · BIALY-WYWIAD-PL-2026-12-05.md · ZNAMY-SIE (do uzupełnienia deep-dive — następny krok) · kompendium: https://github.com/Rademenes12/mestio-kompendium
