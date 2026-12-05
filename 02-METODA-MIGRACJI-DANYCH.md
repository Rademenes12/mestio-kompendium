# MESTIO — BRIEF DLA PERPLEXITY (CZĘŚĆ 1 z 2): legalna migracja danych po poprzednim operatorze (faktury, rozrachunki, e-BOK)

> Wklej TĘ część do czatu Perplexity. Część 2 (wzory dokumentów) to osobny plik — model ma ją widzieć tylko na żądanie; najpierw zamykamy pytania, potem redagujemy dokumenty.
> Wersja: 2026-12-05 · Zbudowane przez agenta Hermes · Nie publikować, plik do wklejenia.

## 0. Jak masz (Perplexity) odpowiedzieć

- Każde twierdzenie FAKTUALNE z linkiem do źródła (ELI/api.sejm.gov.pl, uodo.gov.pl, orzeczenia, dokumentacja dostawców). Bez linku = oznacz jako OPINIA.
- Rozdzielaj warstwy: FAKT / WNIOSEK / OPINIA.
- Odpowiedz TABELĄ DECYZJI: pytanie nr → odpowiedź w 1-2 zdaniach → podstawa prawna + link → wpływ na nasze dokumenty/kod. Potem rozwinięcie tylko tam, gdzie pytanie tego wymaga.
- Na końcu: lista 5 pierwszych kroków, każdy wykonalny ≤ 4 h.
- NIE streść nam własnych ustaleń z sekcji 5 („Ustalenia ze źródeł") — to punkt wyjścia, nie materiał do powtarzania. Idź dalej: znajdź to, czego NIE wiemy.

## 1. Kontekst projektu (rolę, stack, granice)

**Mestio** to platforma SaaS do zarządzania nieruchomościami dla polskich wspólnot mieszkaniowych i zarządców (3-500 lokali/budynek). Moduły: rozliczenia lokali (naliczenia, wyciągi, salda), dokumenty budynku, zgłoszenia usterek, komunikacja. Następny krok: przejmowanie klientów po konkurencji, czyli **migracja danych z systemów poprzednich operatorów** (aplikacje księgowe zarządcy + portale typu e-BOK: SoftHard, Papirus SQL, ZSI, iMieszkaniec, MyWspolnota).

Role w tym scenariuszu:
- **Wspólnota mieszkaniowa / spółdzielnia** — klient docelowy; **Administrator danych** (ADO) danych lokatorów i właścicieli; dokumentacja wspólnoty jest jej WŁASNOŚCIĄ.
- **Zarządca nieruchomości** — ADO danych przetwarzanych w ramach umowy o zarządzanie; to on dziś trzyma księgi i rozrachunki w swoim systemie.
- **Mestio (my)** — operator portalu i **Podmiot Przetwarzający (procesor)** wobec zarządcy/wspólnoty. Hostujemy dane, nie jesteśmy ich administratorem.
- **Mieszkaniec / właściciel lokalu** — osoba, której dane dotyczą; Użytkownik portalu.
- **Poprzedni operator** — dotychczasowy zarządca (księgi, rozrachunki) i/lub producent portalu e-BOK (baza kont i logowań lokatorów) = poprzedni procesor.

Stack (zamrożony, nie proponuj innego): Supabase (Postgres, Auth, RLS) + Flutter (mobile) + web; hosting UE; polskie prawo. Miesięczny koszt modelu: mikro — wspólnoty płacą 50-500 EUR/budynek/mc.

**Decyzje zamrożone (nie dyskutuj):**
- ZERO AI scoringu windykacji / decyzji automatycznych o ryzyku finansowym (obawa AI Act). AI tylko pomocniczo (OCR, dopasowanie płatności, opis usterki).
- W MVP bez obsługi płatności kartowych i bez trzymania środków: płatności = kody QR/przelewy bezpośrednio na rachunek wspólnoty. Mestio nie jest instytucją płatniczą.
- Referencje/moderator treści: human-in-the-loop.

## 2. Słownik (nasze pojęcia → co znaczą tutaj)

| Termin | Znaczenie w Mestio |
|---|---|
| e-BOK | Portal dla lokatorów (logowanie, e-kartoteka, dokumenty, zgłoszenia) — w branży: produkty SoftHard, Papirus SQL, ZSI, iMieszkaniec, MyWspolnota |
| rozrachunki | Historia naliczeń i wpłat per lokal: saldo, wymagalne zaległości, rozliczenia mediów |
| naliczenie | Miesięczne zestawienie opłat lokatora (czynsz + media) — to RACHUNEK/ROZLICZENIE, nie faktura VAT |
| wyciąg | Miesięczna pozycja na koncie lokatora (naliczenie, wpłata, saldo) |
| protokół zdawczo-odbiorczy | Dokument przekazania dokumentacji/danych elektronicznych między poprzednim operatorem a wspólnotą/nami |
| e-kartoteka | Widok lokatora w portalu: salda, historia wpłat, dokumenty |
| ADO / IOD | Administrator Danych Osobowych / Inspektor Ochrony Danych |
| uśude | Ustawa o świadczeniu usług drogą elektroniczną (art. 8 = obowiązek regulaminu) |
| DoD | Definition of Done — nasze kryterium zamknięcia zadania (m.in. test podwójnego uruchomienia importu = zero duplikatów) |
| RLS | Row Level Security w Supabase — izolacja danych per budynek/klient |
| KSeF | Krajowy System e-Faktur (obowiązkowe fakturowanie w Polsce od 2026) |

## 3. Scenariusz, który musimy zlegalizować

Wspólnota (lub zarządca) kończy umowę z poprzednim operatorem i przechodzi na Mestio. Przekazujemy:
1. **Listę lokali i właścicieli/mieszkańców** (dane identyfikacyjne, udziały, powierzchnie, liczniki),
2. **Rozrachunki** — salda otwarcia, historię naliczeń i wpłat (zwykle kilka lat), wymagalne zaległości wraz z dokumentacją windykacyjną,
3. **Faktury i dokumenty księgowe** (obroty za media, dowody),
4. **Bazę kont e-BOK lokatorów** — loginy/adresy e-mail/telefony + archiwum dokumentów w portalu.

Pytanie fundamentowe: **jak przenieść to legalnie, kto co podpisuje i w jakiej kolejności**, żeby w chwilę „go-live" lokator logował się do Mestio i widział swój saldo, a poprzedni operator tracił dostęp i kasował swoje kopie.

## 4. Status ról RODO (nasze robocze rozumienie — ZWERYFIKUJ, nie powtarzaj bez sprawdzenia)

- Administrator danych lokatorów = **wspólnota/zarządca** (nie producent portalu e-BOK — on jest procesorem). Konsekwencja: baza kont e-BOK należy kategorialnie do wspólnoty; poprzedni operator ma ją z powierzenia (art. 28 RODO) i przekazuje/krasze zgodnie z poleceniem ADO.
- Mestio = procesor; powierzenie na umowie art. 28 z zarządcą/wspólnotą.
- Przenoszenie danych z art. 20 RODO NIE obejmuje danych przetwarzanych na podstawie art. 6 ust. 1 lit. f (rozrachunki/wierzytelności) — ścieżka prawna przenoszenia bazy to przekazanie DOKUMENTACJI wspólnoty + polecenia ADO wobec procesorów, a nie „prawo do przenoszenia" lokatora.
- Wspólnota mieszkaniowa (bez osobowości prawnej) jako ADO — uznane w orzecznictwie NSA; stawiamy wspólnotę jako ADO w dokumentach.

## 5. Ustalenia ze źródeł — PUNKT WYJŚCIA (nie do powtarzania; użyj jako bazy i dokańczaj tam, gdzie zaczęliśmy)

- **Dokumentacja wspólnoty jest jej własnością; dotychczasowy zarządca ma obowiązek BEZZWŁOCZNEGO, PROTOKOLARNEGO przekazania kompletnej dokumentacji zarządowi lub wskazanemu podmiotowi po rozwiązaniu umowy** — obejmującej m.in. księgi rachunkowe, bilans na dzień przekazania, konta indywidualne właścicieli, **zestawienia należności i wpłat za ostatnie 36 miesięcy z dokumentacją windykacyjną**. Zaniedbanie = droga sądowa (powództwo o nakazanie wydania dokumentacji). Źródła: https://wspolnotypodleska.pl/dokumentacja-jest-wlasnoscia-wspolnoty-zmiana-zarzadcy-z-obowiazkiem-przekazania-dokumentacji/ · https://wm.info.pl/gdy-poprzedni-zarzadca-nie-oddaje-dokumentow/ · https://www.administrator24.info/artykul/opinie-i-analizy/193851,obowiazek-zarzadcy-dotyczacy-przekazania-dokumentacji-nastepcy · https://www.pinia.pl/artykul/zmiana-zarzadcy-wspolnoty-od-uchwaly-wlascicieli-po-przekazanie-dokumentow-i-rozliczen-976155/ · https://sgk.gofin.pl/11,5375,244315,zmiana-zarzadcy-a-obowiazek-przekazywania-wspolnocie-ksiag-r.html
- **Terminy przedawnienia (art. 118 KC, t.j. Dz.U.2026.795):** 6 lat ogólnie; **3 lata dla świadczeń okresowych** (czynsze i media = świadczenia okresowe!) i roszczeń związanych z działalnością gospodarczą; koniec terminu przypada na **ostatni dzień roku kalendarzowego** (gdy termin ≥ 2 lata). Źródło: https://sip.lex.pl/akty-prawne/dzu-dziennik-ustaw/kodeks-cywilny-16785996/art-118
- **Okresy przechowywania księgowe (art. 94 ustawy o rachunkowości):** księgi rachunkowe i pozostałe dowody — **5 lat, licząc od początku roku następującego po roku obrotowym**, którego zbiór dotyczy; dowody dotyczące roszczeń dochodzonych w postępowaniach — 5 lat od roku, w którym sprawy ostatecznie zakończone/spłacone/rozliczone/**przedawnione**. Źródło: https://api.sejm.gov.pl/eli/acts/DU/2026/522/text.pdf
- **RODO:** podstawy art. 6 ust. 1 lit. b (wykonanie umowy o zarządzanie/obsługę) i lit. f (prawnie uzasadniony interes — rozrachunki, windykacja); art. 28 powierzenie; **art. 20 obejmuje wyłącznie przetwarzanie automatyczne na podstawie zgody albo umowy z osobą** (wytyczne WP242/UODO) — NIE obejmuje lit. f. Źródło: https://uodo.gov.pl/pl/file/14
- **KRYTYCZNE OSTRZEŻENIE UODO/NSA (sprawozdanie za 2025):** NSA potwierdził stanowisko UODO, że **niedopuszczalne jest przetwarzanie danych „na zapas"** przez okres przedawnienia roszczeń cywilnych (cel „może się przydać" na lit. f = naruszenie). Salda bez aktywnego dochodzenia trzeba usuwać/segregować. Źródło: https://uodo.gov.pl/pl/file/7930
- **uśude art. 8:** regulamin świadczenia usług drogą elektroniczną jest OBOWIĄZKOWY, udostępniony przed zawarciem umowy, akceptowany checkboxem; obligatoryjna treść: charakter usług, warunki, zawieranie/rozwiązywanie umów, **procedura reklamacyjna** (forma zgłoszenia, elementy opisu, termin, odpowiedź — rynkowy standard 14 dni), zakaz treści bezprawnych. Sankcja braku: praktyka naruszająca zbiorowe interesy konsumentów (UOKiK, kary do 10% obrotu). Źródła: https://parp.gov.pl/component/content/article/88430:regulamin-aplikacji-mobilnej-jakie-warunki-musi-spelniac-aby-byl-zgodny-z-prawem · https://blizejprawa.pl/porady-prawne/regulamin-serwisu-internetowego-co-musi-zawierac-zeby-byl-wazny
- **Benchmark regulaminów konkurencji z tej samej branży** (polskie portale dla wspólnot — mamy je jako punkt wyjścia struktury): https://mywspolnota.pl/regulamin · https://rsmbawelna.imieszkaniec.pl/assets/documents/regulamin.pdf (iMieszkaniec: rejestracja = zawarcie umowy o świadczenie usługi drogą elektroniczną bez odrębnej umowy pisemnej; Sub-Operator/Operator model).
- Udostępnienie zbioru między dwoma administratorami/procesorami wymaga, żeby **każda strona legitymowała się własną podstawą przetwarzania** (art. 6.1.f + interes prawny u odbiorcy — analogia z orzecznictwa UODO o przekazaniu rejestrów). Źródło: https://www.poradyodo.pl/administracja-publiczna/na-jakiej-podstawie-udostepnic-dane-osobowe-z-rejestru-mieszkancow-spolce-wodnej-9453.html

## 6. Prawo dosłownie — co MUSI być w kodzie i umowach (cytaty; brzmienie potwierdź na ELI)

**Art. 28 ust. 3 RODO — umowa powierzenia MUSI określać:** a) czas trwania; b) charakter i cel; c) typ danych i kategorie osób; d) obowiązki i prawa administratora; e) podmioty przetwarzające (powierzenie subprzetwarzającemu tylko za zgodą ADO + przepisy obowiązujące procesora w pełni na subprocesora); f) pomoc w wypełnieniu obowiązków z art. 32-36 (bezwładnie: naruszenia, DPIA); g) zwrot lub usunięcie danych po zakończeniu usług; h) udostępnianie dokumentacji i umożliwienie audytu.

**Art. 32 RODO:** środki techniczne i organizacyjne adekwatne do ryzyka (szyfrowanie, poufność personelu, ciągłość, testowanie). RLS + szyfrowanie + log dostępu = nasze minimum.

**Art. 33/34 RODO:** powiadomienie organu (72 h) i osób (gdy wysokie ryzyko) — nasz procesor musi mieć tę procedurę i SLA powiadomienia ADO (rynkowo 24 h).

**Art. 118 KC:** „Jeżeli przepis szczególny nie stanowi inaczej, termin przedawnienia wynosi sześć lat, a dla roszczeń o świadczenia okresowe oraz roszczeń związanych z prowadzeniem działalności gospodarczej — trzy lata. Jednakże koniec terminu przedawnienia przypada na ostatni dzień roku kalendarzowego, chyba że termin przedawnienia jest krótszy niż dwa lata."

**Art. 94 ust. 2 UoR:** księgi rachunkowe — 5 lat; pozostałe dowody księgowe — 5 lat; **okresy liczy się od początku roku następującego po roku obrotowym, którego dane zbiory dotyczą**.

**Art. 8 uśude:** usługodawca określa regulamin, nieodpłatnie udostępnia go przed zawarciem umowy; usługobiorca nie jest związany postanowieniami nieudostępnionymi; treść obowiązkowa wg ust. 3 (charakter usług i warunki, zawieranie i rozwiązywanie umów, zakaz treści bezprawnych, procedura reklamacyjna).

**Art. 13 RODO:** obowiązek informacyjny na starcie przetwarzania (tożsamość ADO, cele i podstawy, odbiorcy, okres, prawa, prawo skargi do PUODO, przenoszenie, dobrowolność zgody, zautomatyzowane decyzje).

## 7. Pytania do Perplexity (numerowane, rozstrzygalne — odpowiadaj w kolejności)

### A. Podstawa prawna przeniesienia zbioru (kto daje komu i na jakiej podstawie)

1. Czy przeniesienie kompletnej bazy (lokale + rozrachunki + baza kont e-BOK) od poprzedniego operatora do Mestio wymaga: (a) uchwały właścicieli zlecającej zarządowi przeniesienie dokumentacji, (b) polecenia ADO do poprzedniego procesora (art. 28 ust. 3 lit. g — zwrot danych), (c) umowy powierzenia Mestio↔ADO, (d) protokołu zdawczo-odbiorczego danych ELEKTRONICZNYCH — i czy ten czterowęzłowy zestaw jest kompletny, czy czegoś brakuje? Podaj źródło za każdym elementem.
2. Czy dotychczasowy ZARZĄDCA (jako ADO własnych przetwarzań) może przekazać wspólnocie bazę elektroniczną zamiast raportów papierowych — czy przekazanie „ksiąg elektronicznych" wymaga spełnienia warunków z art. 73 ustawy o rachunkowości (dostępność, odczytywalność, ewidencja nośników) i czy wspólnota musi prowadzić własną ewidencję nośników?
3. Jak się robi to, gdy poprzedni operator to PRODUCENT portalu e-BOK (SoftHard/Papirus/ZSI), a umowa klienta z nim nie zawiera klauzuli o przekazaniu bazy — czy producent może odmówić eksportu bazy kont, i jakie narzędzia ma wspólnota (rzecznik konsumentów? UODO? K.c. — dostarczenie rzeczy od dłużnika?)? Znajdź praktykę (np. wypowiedzenia umów z iMieszkaniec/MyWspolnota — co realnie dostaje klient w zamian za rezygnację).
4. Czy na poprzednim operatorze ciąży obowiązek certyfikatu zniszczenia kopii danych po przekazaniu (art. 28 ust. 3 lit. g + art. 32), i w jakim terminie (rynkowo 14-30 dni)? Co z backupami historycznymi w ich dyskarniach?
5. Wspólnota bez osobowości prawnej jako ADO w umowie powierzenia i protokole — kto podpisuje (zarząd ad hoc / osoba upoważniona uchwałą) i jak formalizować, by umowa była ważna? Znajdź wzory praktyki dla wspólnot.

### B. Procedura migracji (kolejność operacji i bezpieczeństwo)

6. Kolejność operacji go-live: co jest poprawną sekwencją: (1) uchwała/umowa z Mestio → (2) powierzenie art. 28 → (3) eksport poprzednika → (4) import do środka testowego → (5) walidacja sald przez zarządcę → (6) przełączenie DNS/logowań → (7) reset haseł lokatorów → (8) certyfikat zniszczenia poprzednika? Czy resetowanie haseł lokatorów PRZED certyfikatem zniszczenia stwarza okno ryzyka i jak je domknąć?
7. Hasła i sesje e-BOK: czy jest JAKAKOLWIEK legalna i sensowna droga przenoszenia mechanizmu logowań, czy jedyny standard to: eksport SAMYCH identyfikatorów (e-mail/telefon/lokal) + reset hasła przez SMS/e-mail przy pierwszym logowaniu w Mestio? Podaj praktykę i pułapki (przejęcia kont, duplikaty e-mail w rodzinach, lokator nieodpowiadający).
8. Zgody marketingowe/newsletter lokatorów wyrażone u poprzedniego operatora: czy są przenośne w ogóle, czy wymagają NOWEJ zgody w Mestio (zgoda związana z celem i usługą u poprzednika nie przenosi się do nowego procesora — jaki jest stan prawny i standard rynkowy)?
9. Weryfikacja poprzednika (art. 28 ust. 3 lit. h + art. 32): jakie Minimum Due Diligence Mestio powinno zrobić PRZED przyjęciem zbioru od poprzedniego operatora (audyt eksportu, oświadczenie o kompletności, skan na malware pliku eksportu, lista anomalii: duplikaty, salda negatywne, lokale bez właściciela)?
10. Windykacja: dokumentacja zaległości ostatnich 36 miesięcy (standard listy przekazania) — czy przy przejęciu zbioru wspólnota powinna żądać kopii dokumentów windykacyjnych (wezwania, nakazy, ugody), bo salda liczbowego bez dokumentu nie da się dochodzić? Jak to zwykle wygląda w praktyce rynkowej?

### C. Okresy przechowywania i retencja w NOWYM systemie (to trafia do kodu)

11. Rozrachunki historyczne: biorąc pod uwagę wyrok NSA/UODO o zakazie przetwarzania „na zapas", jakie dokładnie kryteria retencji sald lokatorów przyjmujemy w Mestio? Nasza robocza teza do zweryfikowania: (a) aktywnie dochodzone wierzytelności — przetwarzamy do zakończenia dochodzenia (przedawnienie 3 lata dla świadczeń okresowych, koniec na ostatni dzień roku kalendarzowego, liczone per roszczenie); (b) salda zerowe/historyczne — tylko agregat bez danych osobowych po zamknięciu roku; (c) zestawienia księgowe per lokal — zgodnie z art. 94 UoR 5 lat od roku następnego po roku obrotowym. Czy ta trójwarstwowa retencja jest obronialna? Czego brakuje?
12. Faktury za media i obroty wspólnoty: potwierdź (albo obal), że rozliczenia czynszowe (równania/rachunki) nie są fakturami VAT i KSeF ich nie dotyczy, a KSeF obejmuje faktury wystawiane PRZEZ wspólnotę (np. najem części wspólnej, opłaty za wynajem miejsc) oraz faktury zakupowe od dostawców. Jakie okresy: Ordynacja podatkowa (5 lat od końca roku podatkowego) vs UoR — i który wygrywa gdy kolizja?
13. Po wygaśnięciu umowy Mestio z klientem: protokół zwrotu danych do ADO (eksport) + certyfikat zniszczenia po 30 dniach — czy standard rynkowy dla SaaS daje 30 dni i jakie klauzule wyjątków (backup, logi) akceptuje UODO/praktyka?

### D. Dokumenty — co jest w nich obowiązkowe (sprawdzamy nasze szkice z CZĘŚCI 2)

14. Polityka prywatności portalu lokatora: komplet elementów art. 13 + specyfika: Klient (zarządca/wspólnota) jest ADO, Mestio procesorem; czy polityka musi być PER KLIENT (bo ADO zmienia się między wspólnotami) czy może być JEDNA z imienia klienta w stopce? Standard rynkowy (MyWspolnota: jedna polityka operatora)?
15. Umowa powierzenia art. 28: listy obowiązków — z ustawą (RODO art. 28 ust. 3 lit. a-h + art. 32) vs szablony rynkowe (Supabase DPA, hosting). Czy nasz szkic w CZĘŚCI 2 ma pustki (np. DPIA, ochrona małoletnich, przekazanie poza EOG dla subprocesorów z USA — Supabase/Resend: potrzebne SCC i TIA)?
16. Regulamin portalu (uśude art. 8): pełne checklisty obowiązkowe (charakter usług, warunki, zawieranie/rozwiązywanie, zakaz treści bezprawnych, reklamacje z terminem i kanałem) + czy portal z kontami lokatorów podpada pod DSA (hosting treści użytkowników — zgłoszenia usterek z załącznikami?): moderacja, skargi, KSS (Knowledge Safety Standards)? Odpowiedź rozstrzygnie, czy regulamin musi mieć moduł DSA.
17. Zgody w portalu: rozstrzygnij listę checkboxes przy rejestracji: (1) akceptacja regulaminu (umowa), (2) obowiązkowa klauzula informacyjna, (3) ODDZIELNA zgoda marketingowa (nie pre-checked), (4) zgoda na powiadomienia SMS o zaległościach (czy to marketing czy realizacja umowy?). Który element trzeba przenieść do regulaminu, a który do polityki?

### E. Implementacja w kodzie (Supabase/Postgres — decyzje techniczne)

18. Model danych po migracji: salda otwarcia per lokal per okres jako (a) snapshot w tabeli `opening_balances` (unique key: building_id+unit_id+period) vs (b) pełne odtworzenie z dziennika naliczeń/wpłat. Które podejście jest obronialne rachunkowo-księgowo przy audycie wspólnoty i szybsze w importowaniu z formacji poprzedników (SoftHard SQL, CSV, XML)?
19. Import idempotentny: jak wykryć i nazwać unikalne klucze naturalne (numer mieszkania + nazwisko? e-mail? GUID z systemu poprzednika w kolumnie `legacy_id`) — by ponowne uruchomienie importu nie tworzyło duplikatów, a historia rozrachunków była 1:1? Podaj wzorce (hash zbioru/odcisk eksportu, checksum eksportu w protokole).
20. Retencja w kodzie: job nocny ciszący dane „na zapas" (salda bez dochodzenia, zgłoszenia usterek >X lat, logi): czym sterujemy — flaga `windykowany_till`, tabela `retention_rules` per budynek (bo zarządca decyduje), raport do zatwierdzenia przez człowieka przed usunięciem (AI proponuje, człowiek zatwierdza — nasza zasada). Jakie wzorce rynkowe retencji w SaaS podatkowo-księgowym istnieją?

### F. Ryzyka i pułapki (po 3 na obszar z linkiem)

21. Ryzyka prawne całej operacji: lista top-5 z prawdopodobieństwem i skutkiem (kto ponosi: wspólnota, zarządca, Mestio), z rekomendacją ubezpieczenia/kontraktowania (odpowiedzialność procesora vs ADO; art. 82 RODO odpowiedzialność odszkodowawcza).
22. Ryzyka techniczne migracji formacji poprzedników: co wiadomo o formatach eksportu SoftHard/Papirus SQL/ZSI/iMieszkaniec (czy dają SQL dump, czy tylko raporty PDF/Excel — to decyduje o jakości migracji) — przykłady z praktyki administratorów zmieniających system.
23. Ryzyka reputacyjne/operacyjne: lokator nie dostaje resetu hasła (dead mailbox), salda się nie zgadza o złotówkę, poprzedni operator blokuje dostęp w trakcie migracji — jakie przyjmujemy stopnie awaryjne (fallback: papierowy wyciąg z banku vs salda z systemu)?

## 8. Czego NIE zakładać (pułapki dziedzinowe + nasze zamrożone decyzje)

- **NIE proponuj art. 20 RODO (przenoszenie danych) jako głównej ścieżki migracji rozrachunków** — nie obejmuje przetwarzania na lit. f; ścieżka = dokumentacja wspólnoty + polecenia ADO + umowa art. 28.
- **NIE przetwarzaj sald „na zapas" przez okres przedawnienia** — NSA/UODO 2025 uznało to za naruszenie. Retencja = segregacja aktywnie dochodzonych od historycznych.
- **NIE przenoś haseł ani zgód marketingowych** — hasła resetujemy, zgody zbieramy na nowo.
- **NIE zakładaj, że rozliczenie czynszowe = faktura VAT** — to zwykle rachunek/równanie poza KSeF; KSeF dotyczy faktur właściwych wspólnoty/dostawców.
- **NIE zakładaj, że uchwała wspólnoty zastępuje protokół przekazania** — dokumentacja przechodzi protokolarnie, z listą zbiorów elektronicznych i checksumami.
- **NIE proponuj przejęcia bazy kont e-BOK przez wspólnotę z pominięciem polecenia ADO wobec poprzedniego procesora** — producent portalu nie jest właścicielem bazy lokatorów.
- **NIE proponuj blokady/podrzutku „zostawmy poprzedniemu dostępowi do danych do końca migracji"** — dostęp poprzednika kończy się z umową; nieudokumentowany dostęp = naruszenie.
- **Nasze zamrożone decyzje**: Supabase+Flutter, hosting UE, zero AI scoringu windykacji, bez kart i trzymania środków, human-in-the-loop w moderacji i usunięciach danych. Nie proponuj przenoszenia na inny DBMS ani płatnych usług bez twardego uzasadnienia (model kosztowy: mikro).
- **Prawo jurysdykcji: polskie.** Nie mieszaj brytyjskich/niemieckich standardów retencji bez zaznaczenia, że przepisy PL (Ordynacja, UoR, uśude, uwl) dominują.

## 9. Źródła użyte przy budowie briefu (pełne cytaty w sekcji 5-6)

Ustawa o rachunkowości t.j. (api.sejm.gov.pl/eli/acts/DU/2026/522/text.pdf) · KPC art. 118 (sip.lex.pl) · Wytyczne WP242 o przenoszeniu danych (uodo.gov.pl/pl/file/14) · Sprawozdanie UODO za 2025 (uodo.gov.pl/pl/file/7930) · PARP o regulaminie aplikacji mobilnej · Praktyka przekazania dokumentacji przy zmianie zarządcy (wspolnotypodleska, wm.info, administrator24, pinia, gofin) · Benchmark regulaminów: mywspolnota.pl, iMieszkaniec. Pełne materiały i protokoły leżą w naszym repozytorium wiedzy (vault Mestio).

---

**CIĘCIE, gdy Perplexity narzeka na długość:** sekcja 0-3 = obowiązkowa; 4-6 = skrót do tabeli; pytania 1-23 = pełna robocza treść. Nigdy nie tnij po pytaniu — tnij między grupami A/B/C/D/E/F.
