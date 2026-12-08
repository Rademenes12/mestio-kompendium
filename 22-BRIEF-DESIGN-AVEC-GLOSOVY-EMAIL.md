# BRIEF DESIGN: Avec (iOS) — „głosowy e-mail" jako wzorzec dla Mestio — dla Perplexity i Claude Design

Data: 2026-12-08 · Do wklejenia w Perplexity (Research) i Claude Design (osobno, dwa przebiegi) · Źródła: wyłącznie publiczne (App Store listing, iTunes Lookup API, publiczne zrzuty marketingowe Apple) — **katalogu Mobbin nie wydobywamy za paywallem**; to samo know-how jest w publicznych materiałach Apple.

## 0. Twoja rola

Jesteś design system engineerem + motion designerem. Z materiału poniżej (opisy ekranów, paleta, komponenty, flow głosowy) masz zbudować **specyfikację designu „głosowego e-mailu" dla aplikacji mobilnej Mestio** (RN/Expo): tokens (kolory/typografia/spacing/radius), komponenty (karta e-maila, karta nagrywania z falą, toast akcji, stack swipe), specyfikacje animacji i warianty w naszej palecie. Rozdzielaj FAKT (z ekranu/źródła) od WNIOSKOWANIA i REKOMENDACJI.

## 1. Kontekst zamrożony (Mestio)

- Mestio = polski SaaS dla zarządców i wspólnot; aplikacja mobilna (RN/Expo) = komunikat zarząd ↔ administrator ↔ mieszkaniec (zgłoszenia, powiadomienia, dokumenty) — NIE pełny klient poczty.
- Styl zatwierdzony: **JASNY + premium** (jasne tła, miękki szacunek dla glassmorphism na małych elementach; uwaga Android/blur).
- AI→człowiek: propozycje AI, człowiek zatwierdza — design musi mieć widoczne „stan propozycji AI" i akcje zatwierdź/edytuj/odrzuć.
- Zadanie wzorcowe: „pierwszy e-mail głosowy" — mieszkaniec/zarządca dyktuje odpowiedź na zgłoszenie usterki, AI robi z tego e-mail, człowiek zatwierdza.

## 2. FAKTY: co Avec jest i jak wygląda (z publicznych zrzutów Apple)

Produkt: „Avec - Clear your inbox in 60s" (Nearly Extraterrestrial Technology, Inc.), 4,9★/523 ocen, iOS 17+, Gmail-only layer („nie zamiennik — warstwa nad Gmailem; nic nie wysyła bez pozwolenia"). Nowa wersja 1.2.25: **„A big liquid glass UI refresh!"** (iOS 26 liquid glass), schedule-send, ostrzeżenie phishingowe.

### Paleta i styl (z 6 publicznych zrzutów marketingowych)

- **Tło:** intensywny royal blue (szac. `#0066FF`), pełnoekranowy, tekst nagłówka biały, bold, duży.
- **Karty:** białe/jasne (#FFF/#F5F5F5), duże zaokrąglenia (20–30 px), subtelny cień rzucany, bez inner shadows; **bez glassmorphism w screenach** (nieprzezroczyste, płaskie) — ale changelog obiecuje przejście na liquid glass.
- **Akcent akcji:** jaskrawy zielony (szac. `#00C853`) — nakładka „Done" przy swajpie w prawo (karta obrócona o kilka stopni = feedback gestu); „Later" biała pigułka z zielonym tekstem.
- **Awatary:** pastelowe koła (róż, lawenda, szałwia, jasny błękit) — kategorie/nadawcy.
- **Toast sukcesu:** niebieski, pigułkowy, biały checkmark + „Unsubscribed — 12 emails trashed" (biały bold).
- **Typografia:** systemowy sans-serif (SF Pro), hierarchia: duży bold nagłówek na tle → regularny tekst kart → bold nazwa nadawcy → jasnoszare metadane („↑ 34 grouped").
- **Gesty:** Tinder-like stack — prawo=Done, lewo=Later, dół=stop nadawcy; Undo zawsze; jedna karta naraz („one at a time").

### Flow głosowy „Write emails with your voice" (kluczowy wzorzec)

1. **Karta nagrywania:** ciemniejszy odcień niebieskiego od tła, u góry **waveform (pionowe słupki różnej wysokości)**, pod nią transkrypcja w cudzysłowie: „Sounds good, tell me how to prep".
2. **Podgląd wyniku AI:** biały karta-mail z nagłówkiem „Reply all" (strzałki, menu, spinacz), treść: „Hey Marsha," + body **w fioletowo-niebieskim gradiencie** (wizualne „to jest propozycja AI") + podpis „Diego".
3. Sens: dyktujesz punkty → AI robi z tego idealny mail → przeglądasz, poprawiasz głosem, wysyłasz.

### Notyfikacje (wzorzec „tell the whole story")

- Lock screen: nie „sender+subject", tylko **jednozdaniowe streszczenie treści i demandu**: „New departure Thurs 7:45 PM. Seat 2A. Get boarding pass." — akcje bez otwierania apki.
- Kategorie alertów: najważniejsze / każda ważna / tylko kody logowania; kody logowania autofillują się do innych apki.

## 3. Mapowanie na Mestio (WNIOSKOWANIA/REKOMENDACJE — do oceny)

1. **Stack kart zamiast skrzynki-listy** dla zgłoszeń usterki mieszkaniec↔zarządca: jedna karta naraz, swipe: prawo=przyjęte, lewo=później, dół=wycisz nadawcę; zawsze Undo. Dla zarządcy: swipe = akcje zatwierdzenia (nasza kolejka AI→człowiek ma natywny gest!).
2. **Karta nagrywania głosowego z waveforem** na ciemniejszym odcieniu tła + transkrypt live → pod nią **podgląd propozycji AI z gradientowym tekstem** (semantyka „to propozycja, nie fakt") → zatwierdzenie/edycja głosem. U nas: odpowiedź na zgłoszenie usterki.
3. **Toast sukcesu** po każdej akcji („Zgłoszenie przyjęte — 3 osoby powiadomione").
4. **Notyfikacje jednozdaniowe z demandem** na lock screen: nie „Kowalski: zgłoszenie", tylko „Wyciek u Pani Nowak, woda. Potrzebna decyzja: hydraulik czy rzut na maj." (AI streszcza) + akcje szybkie.
5. **Adaptacja palety:** zamiast royal blue na pełnym ekranie — nasz jasny premium: tło jasne, karty białe z miękkim cieniem, akcent akcji zielony (Done) / bursztyn (Later), notyfikacje kategorii pastelami. Ewentualnie dark wariant „emerald glass" dla zarządcy.
6. **Liquid glass (iOS 26):** `expo-glass-effect` na karcie nagrywania i toastach (małe elementy!); Android: fallback bez bluru.
7. **Licznik „34 grouped"** → u nas „12 zgłoszeń scalonych" (deduplikacja jak u myWspolnota) — expandable karta.

## 4. Pytania dla Perplexity (Research)

1. Jakie dokładnie fonty używa Avec (meta plików IPA są publiczne? opisy designu, wywiady twórców „Nearly Extraterrestrial Technology")? Podaj źródło.
2. Jakie biblioteki RN/SwiftUI do waveform nagrywania są standardem 2026 (linki, benchmarki)?
3. Jak konkurenci (Superhuman, Shortwave, Cora, Granola) rozwiązali design głosu→mail i czego możemy się nauczyć (publiczne materiały, blogi designowe)?
4. Zasady dostępności (WCAG) dla stack-swipe i notyfikacji jednozdaniowych — kontrasty, gesty alternatywne dla seniors (nasza grupa: mieszkańcy 60+).

## 5. Zadania dla Claude Design

1. Zaprojektuj komponent `VoiceEmailCard` (RN): karta nagrywania (waveform animowany, Reanimated), transkrypt live, podgląd propozycji AI z gradientem, przyciski zatwierdź/edytuj/wyślij — jasny wariant Mestio + dark „emerald".
2. Zaprojektuj `ActionToast` (sukces/zatwierdzenie) i `LockScreenSummary` (notyfikacja jednozdaniowa z demandem + 2 szybkie akcje).
3. Tokens: paleta jasna Mestio z akcentami zielonym/bursztynowym, radius 20–30, cień miękki, spacing 8-pt grid; podaj JSON tokens + komponenty w Tailwind/NativeWind.
4. Motion spec: wejście karty (blur→ostry + scale 0.96→1), swipe feedback (obrót 4°, kolor nakładki), toast (spring), waveform (60 FPS, amplitude od RMS).

## 6. Czego NIE zakładać

- Nie kopiować UX 1:1 z Avec w kodzie (to cudzy produkt) — bierzemy WZORCE (stack, waveform, toast, notyfikacja-demand) i implementujemy własne.
- Nie stosować royal blue pełnoekranowego w Mestio (nasz styl = jasny premium; ewentualnie dark emerald wariant).
- Nie stosować glassmorphism na Androidzie na dużych powierzchniach.
- Nie obiecywać funkcji Avec (Gmail-only layer, phishing detection) jako naszych — mapujemy wzorce na naszą domenę (zgłoszenia/komunikacja, nie klient poczty).

## 7. Źródła (data dostępu 08.12.2026)

- App Store listing: https://apps.apple.com/us/app/avec-clear-your-inbox-in-60s/id6742199038 (opis funkcji, oceny, changelog „liquid glass UI refresh")
- iTunes Lookup API: https://itunes.apple.com/lookup?id=6742199038 (metadane + URL-e publicznych zrzutów)
- 6 publicznych zrzutów marketingowych Apple (is1-ssl.mzstatic.com — pobrane lokalnie, analiza wizualna powyżej)
- Mobbin (tylko landing publiczny; treść flows za paywallem — NIE wydobywane): https://mobbin.com/apps/avec-ios-b416fbbe-fcfb-4307-9526-4fb670cacd86/
