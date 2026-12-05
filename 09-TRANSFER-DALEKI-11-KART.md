# TRANSFER-DALEKI 2026-12-05 — karty i pełny rejestr

Źródło: GitHub Search API (krotka-lista-2026-12-05.json, skrypt v26 na VPS, 12 nowych dziedzin).
Przebieg: **63 repo**, 0 błędów zapytań, **7 powtórek odrzuconych** (znotowane niżej), **11 kart** z mechanizmem.

Dziedziny dziś: tool library, rebar corrosion, concrete spalling, culvert inspection, silo aeration, vending machine, tire retreading, cheese cave, olive press, grease trap, rock bolts, vinyl pressing.

Skrót wniosków (szczegóły w kartach):
- **Najsilniejszy biznesowo:** RatSignal — silnik leadów z danych publicznych (kary, protokoły) sprzedawany fachowcom codziennie, abonament. Dopasowanie do SkanerCen/Operator24.
- **Najsilniejszy mechanizmowo:** DCAL (spalling-confiabilidade) — punktowa ocena wiarygodności predykcji, bezpośrednio pod naszą kolejkę AI→człowiek w Mestio i SkanerCen.
- **Najtańszy start:** rebar-rust-section-loss (CC0) — gotowy kalkulator do landinga Mestio Remonty jako lead magnet.

## 1. RatSignal — codzienne leady z open data dla fachowców

**Repo:** https://github.com/aahangan/RatSignal · brak pliku LICENSE (API 404) · 1★ · grease trap · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Daily lead service for local service businesses. It reads city restaurant-inspection open data (NYC and Chicago), finds establishments cited for problems a given trade can fix, scores them by urgency, and delivers them through a dashboard and a 7am email."
> "On a held-out period (Apr–Aug 2026) 30% of its top 100 restaurants were cited within 60 days, vs 16% for a hand-written rule, 8% for the existing heat score and 4% overall."

Twarde liczby: 2 wertykale na jednym silniku (vermin → dezynsekcja, grease → odprowadzenie tłuszczu), prognoza ML codziennie przez GitHub Actions, model oceniany na próbie po czasie (Apr–Aug 2026), dopłata Stripe, Vercel Cron 11:00 UTC.

**NASZA PROPOZYCJA.** Bierzemy mechanizm, nie kod (brak LICENSE = żaden kod nie wchodzi do naszych repo):
- Wertykal = jeden plik konfiguracji (źródło danych + filtr kodów naruszeń + klucz dedup + wagi scoringu) — dokładnie tak ma działać SkanerCen i Operator24.
- Idempotentny daily run: konto+data zarezerwowane raz w Redis, dostarczone leady pamiętane — re-run nigdy nie wysyła duplikatu.
- Prognoza "kto będzie mieć problem w 60 dni" zamiast listy dzisiejszych kar — przewaga sprzedażowa.
- Polski odpowiednik źródła: protekt.gov.pl (GUNB) — publiczna lista budynków z zaległymi przeglądami; kary i protokoły OBI; stan techniczny elewacji/dachów. Do tego rejestry kar URE dla Strażnika Mocy.

**Jak zarobić.** Abonament od fachowca: 99–299 zł/mies za codzienną paczkę leadów (kominowi, dachowcy, izolatorzy z listy zaległych przeglądów; energetycy z kar URE). Leadów nie sprzedajemy na ekskluzywność — płaci za dostęp, nie za wyłączność. W Remonty ten silnik zasila 1% od umowy: lead z karty staje się zgłoszeniem w marketplace.

**Pierwszy krok (pomiar, tydzień).** Wyciągnij 7 dni próbki z protekt.gov.pl dla woj. mazowieckiego (budynki z zaległym przeglądem), przygotuj 1 e-mail z 10 pozycjami i wyślij do 5 wykonawców z obrotu. Mierzymy: ilu odpowiedziało w 48 h i czy żądają więcej. Próg decyzyjny: **odpowiedź 2/5 wykonawców z pytaniem o cenę pakietu → budujemy pilot SkanerCen-Leady; poniżej — źródło nie sprzedaje, weryfikujemy inne (kary URE).**

**Ryzyko / pytanie.** Brak LICENSE — replikujemy mechanizm od zera. Jakość leadów: listy przeglądów dotyczą też prywatnych domów (nie każdy lead jest wart abonamentu) — filtr wspólnot/SUM zamiast pojedynczych adresów. Nie wierzyć wzorcowi NYC 30% — mierzyć nasze.

## 2. Grease Trap Manifest Reconciler — rozliczenie dwóch stron z terminem ustawowym

**Repo:** https://github.com/shihaowei49-cloud/grease-trap-manifest-reconciler · MIT (plik przeczytany) · 0★ · grease trap · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "A zero-dependency ES module that compares grease waste pickup and disposal volumes by route, tracks Florida's 30-day manifest delivery deadline, and flags records that need review."
> "`orphanDisposals` | Tickets with no pickup on the same route. Their volumes are excluded from route totals."
> "Florida Statutes § 403.0741(3)(c) requires the disposal facility operator and hauler to sign the service manifest upon completion of disposal. Under § 403.0741(3)(d), the hauler must provide the signed, completed manifest ... within 30 days after disposal."

Twarde liczby: rozliczenie w 1/10 galona (liczby całkowite, poza float), 5 flag: missing-disposal, discrepancy, missing-manifest, late-manifest, orphan-disposal; termin = 30 dni kalendarzowych; demo na GitHub Pages; zero zależności.

**NASZA PROPOZYCJA.** Mechanizm "dwa rejestry + jedna kwota + ustawowy termin + flagi" to dokładnie fundament rozliczeń 1% od umowy płaconego z OBU stron w Remonty: wspólnota płaci za dokumentację i nadzór, wykonawca za dostęp do zlecenia — oba strumienie muszą się spinać co do grosza i mieć termin. Bierzemy: porównanie po identyfikatorze trasy/etapu, ścisłe liczby (tenths → grosze), statusy terminów (pending/overdue/on-time/late), zasady idempotencji (unikalne ID, orfany wyłączone z sum).

**Jak zarobić.** Wzmacnia model 1%: bez czytelnego rozliczenia wspólnota nie uwierzy w 1%. Dodatkowo moduł rozliczeń jako narzędzie dla wykonawców w Operator24: abonament 49 zł/mies za automatyczne pilnowanie terminów płatności i protokołów (każdy wykonawca dziś ręcznie w Excelu).

**Pierwszy krok (pomiar, tydzień).** Weź 1 realną umowę wspólnoty z wykonawcą i 3 wywiady z wykonawcami w Operator24: jak dziś pilnują dat płatności i protokołów odbioru. Próg: **3/3 pilnuje ręcznie lub w Excelu → moduł rozliczeń wchodzi do backlogu Remonty jako priorytet; inaczej odkładamy.**

**Ryzyko / pytanie.** MIT pokrywa kod; prawo jest amerykańskie — terminy i wymogi przepisujemy pod polskie umowy (np. 14 dni na protokół odbioru, terminy zadowolenia). Kod jest prosty (1 moduł), więc licencja pozwala też na użytek bezpośredni.

## 3. steel-rebar-corrosion-strength — gdzie wzór normowy się myli (1 349 testów)

**Repo:** https://github.com/daniswaramp/steel-rebar-corrosion-strength · MIT (plik przeczytany; dane CC-BY-4.0) · 0★ · rebar corrosion · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Predicting the residual yield force of corroded steel bars from 1,349 tensile tests across 26 published campaigns, with the pitting notch effect separated from uniform thinning three ways."
> "A properly fitted code law reaches R2 0.892 with a degradation factor of 1.602, where a pure area-loss reading implies 1.0. The formula is absorbing damage it has no term for."
> "Its error grows with pit depth, from a mean residual of -0.127 in the shallowest bin to +0.389 in the deepest, so it overstates sound bars and understates the most pitted ones."
> "Holding whole campaigns out drops R2 from 0.981 to 0.820 and multiplies MAPE by five, so 0.820 is the number to quote outside this file."

Twarde liczby: 1 349 testów rozciągania, 26 kampanii, dane z Zenodo (DOI 10.5281/zenodo.8035720); wzór normowy Fy = Fy0(1 - beta·eta), beta dopasowane 1.60; XGBoost monotoniczny R² 0.981 / MAPE 7.5%; GPR przedziały 95% pokrywają 95.9%.

**NASZA PROPOZYCJA.** Bierzemy TWIERDZENIE z liczbami, nie kod: "ubytek masy nie opisuje korozyjnego zbrojenia — zagłębienia (pitting) przebijają pod linię wzoru normowego". To argument sprzedający nadzór techniczny w Remonty: wspólnocie płacącej za przegląd i wycenę używamy tego jako checklisty pytania do oceny zbrojenia (caliper w 3 punktach + szukanie zagłębień, nie tylko masa). Czego NIE bierzemy: kodu pipeline'u (Python/Colab) — replikujemy 3 linijki arytmetyki sami.

**Jak zarobić.** W nadzorze w ramach 1%: rzetelna ocena zbrojenia = mniejsza pewność wykonawcy przy wysokich kwotach korozyjnych remontów, a dokument z liczbami z publikacji (DOI) broni w rozliczeniu. Doraźnie: treść do maila/oferty nadzoru.

**Pierwszy krok (pomiar, tydzień).** Zrób 1-stronicowy PDF: wzór, beta 1.602, rozjazd rezyduów −0.127→+0.389, R² 0.820 na nowych kampaniach. Pokaż 2 inżynierom oceniającym zbrojenie (30 min), pytanie jedno: "czy to zmienia sposób, w jaki oglądasz pręt?" Próg: **2/2 odpowie "tak" → PDF wchodzi do standardu oferty nadzoru Remonty; 0/2 — przechowujemy jako perełkę.**

**Ryzyko / pytanie.** Dane CC-BY-4.0 — każdy użycie z przypisaniem do Matthews/Palermo/Scott. Liczby z projektu studenckiego potwierdzone w oryginalnej publikacji (Construction and Building Materials 438, 2024) — cytat z DOI, nie z README.

## 4. rebar-rust-section-loss — kalkulator ubytku przekroju w domenie publicznej (CC0)

**Repo:** https://github.com/rebarcount/rebar-rust-section-loss · CC0 1.0 (plik przeczytany) · 0★ · rebar corrosion · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Rust on rebar is not a rejection, and the code says how to test it rather than how it looks. **ACI 318-19 [adres-IP-usunięty](b)** accepts rust, mill scale or both provided a hand-wire-brushed representative test specimen still complies with the ASTM specification for the minimum dimensions"
> "For small losses this is close to `2 x diameter_loss / d`, which is why a 1% diameter loss is about a 2% area loss. Tensile capacity is area times yield, so at a given grade the area share is also the capacity share"
> "0.010 in is 5.3% of a #3 and 2.0% of a #8."
> "1/16 in deep is 12.5% of a #4's diameter at that point."

Twarde liczby: 24 wiersze CSV (6 rozmiarów pręta × 4 kroki ubytku), przykład #4 Grade 60: ubytek 0.010 in = 4.0% przekroju = 480 lb; `verify.py` przelicza każdy wiersz i kończy błędem przy rozjeździe.

**NASZA PROPOZYCJA.** CC0 = kopiujemy SWOBODNIE, bez atrybucji — jedyna pozycja dziś, gdzie mechanizm przenosimy wraz z danymi. Bierzemy: formułę 1 - (1 - d/d)² i tabelę jako kalkulator "ile zbrojenia naprawdę ubyło" na landing Mestio Remonty (lead magnet: wykonawca/wspólnota wpisuje średnicę i pomiar, dostaje % i przypomnienie o zagłębieniach). Czego NIE bierzemy: oceny zbrojenia już wbudowanego w konstrukcję (README wprost: to wymaga geodety/nadzoru — tam dopiero nasz płatny nadzór z karty 3).

**Jak zarobić.** Lead magnet: kalkulator na stronie → kontakt → wycena → 1% od umowy remontu z obu stron. Zero kosztu licencyjnego.

**Pierwszy krok (pomiar, tydzień).** Postaw kalkulator (formuła + 6 rozmiarów przeliczonych na pręty PL: fi 8–25) na landing Remonty i podłącz licznik sesji z użyciem. Próg: **10 sesji z kalkulatorem/tydzień → dodajemy CTA "wyślij wycenę"; poniżej — przenosimy kalkulator do maili wykonawców.**

**Ryzyko / pytanie.** ACI to norma amerykańska (rozmiary #3–#8) — przeliczamy na fi i PN-EN, same wzory licencja nie ogranicza. Ryzyko małe, koszt ~1 h.

## 5. IAAC damage segmentation — ranking zdjęć uszkodzeń pod inżyniera (YOLO26n-seg)

**Repo:** https://github.com/iaac-maai/2627-t1-aim1-g04-neural-networks · MIT (plik LICENSE w repo) · 0★ · concrete spalling · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "A facility manager or structural inspector has hundreds of photos of a building, parking garage or bridge and must decide which elements an engineer should look at first. The model outlines five types of damage on every photo (crack, spalling, rebar exposure, rebar corrosion, crushing), and the notebook turns the result into a **ranked inspection list**. **A missed exposed or corroded rebar, or crushed concrete, is the expensive mistake**"
> "the lowest confidence with at least 70 % precision on validation: **0.30**"
> "77 % of the images belong to such a group, and only 736 independent groups remain out of 2,119 images."

Twarde liczby: dataset 2 119 zdjęć / 3 124 poligonów (crack 1 833, spalling 282, rebar exposure 89, corrosion 832, crushing 88), CC BY 4.0 (Mendeley DOI 10.17632/2vkm6k4cfg.1); model YOLO26n-seg 3.1 M parametrów, trening 90 min na laptopie (Apple M4), wagi na Hugging Face; split po grupach duplikatów, nie losowo.

**NASZA PROPOZYCJA.** Bierzemy trzy rzeczy: (1) ranking zdjęć do inspekcji — kolejka AI→człowiek w Mestio Remonty dokładnie tak działa; (2) ZASADĘ DESIGNU: recall ważniejszy niż precision (pominięte zbrojenie = drogi błąd, fałszywy alarm kosztuje sekundę), ale przy progu 0.30 pilnujemy minimum 70% trafności; (3) split po grupach duplikatów przy każdej ocenie jakości modelu (77% zdjęć to kopie — losowy split mierzy pamięć, nie umiejętność). Czego NIE bierzemy: produktu "as is" — to projekt ćwiczebny (Day 4), nie field-validated.

**Jak zarobić.** Remonty: wspólnota wysyła zdjęcia z przeglądu, system robi ranking "co pokazać inżynierowi najpierw" — usługa nadzoru w ramach 1%, wykonawca dostaje listę problemów jako dostępowe zlecenie (jego 1%).

**Pierwszy krok (pomiar, tydzień).** 20 zdjęć z realnych wspólnot (dachy, klatki, piwnice) przez model z Hugging Face; ręczne oce­nienie flag. Próg: **na zdjęciach zaległości co najmniej 70% flag trafnych → prototyp kolejki AI→człowiek; poniżej — model tylko do generowania listy "do sprawdzenia", nie do wyceny.**

**Ryzyko / pytanie.** Klasy rzadkie (89 zdjęć z odsłoniętym zbrojeniem) — słabe strony oceniane osobno; zdjęcia mają bardzo różną rozdzielczość (227–4 032 px).

## 6. spalling-confiabilidade — DCAL: wiarygodność pojedynczej predykcji (bramka AI→człowiek)

**Repo:** https://github.com/MarceloAmaral28/spalling-confiabilidade · MIT na KOD (model i dane poza MIT — README wprost) · 0★ · concrete spalling · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Aplicativo web para predição da ocorrência de spalling do concreto, avaliação da confiabilidade pontual pelo método DCAL e explicação local por valores SHAP."
> "O modelo XGBoost utiliza oito atributos e foi treinado com 904 amostras de 47 referências bibliográficas."
> "Neste aplicativo, uma predição é classificada como confiável quando CL ≥ 0,80 e AL ≥ 0,75. Esses limiares são escolhas operacionais para a base analisada. Os indicadores não representam probabilidades de acerto"

Twarde liczby: XGBoost, 8 atrybutów, 904 próbek z 47 referencji; DCAL = filtr gęstości + Concordância Local (zgodność klasy sąsiadów) + Ajuste Local (skuteczność klasyfikatora na sąsiadach, LOROCV); próg wiarygodności CL 0.80 i AL 0.75; live app na streamlit.app; 10 najbliższych sąsiadów pokazanych użytkownikowi.

**NASZA PROPOZYCJA.** To najdalej przenoszący się mechanizm dzisiejszego przebiegu — DCAL jest niezależny od betonu: KLUCZ to "opisz wiarygodność JEDNEJ predykcji przez sąsiadów z odpowiedziami poza treningiem". Bierzemy bramkę do kolejki AI→człowiek w Mestio (odczyty, uchwały) i SkanerCen (kwalifikacja leadów): predykcja z CL≥0.8 i AL≥0.75 idzie automatycznie, poniżej — do człowieka, a użytkownik widzi sąsiadów, których model oparł się na ocenie. Czego NIE bierzemy: modelu spalling (poza MIT) i domeny (próbki bez obciążenia mechanicznego — nie przełożone 1:1 na elementy).

**Jak zarobić.** Pośrednio ale mocno: odciąża człowieka w kolejce AI→człowiek bez zwiększania błędów → pozwala skalować SkanerCen bez proporcjonalnego rozbudowywania ręcznej pracy → marża na abonamencie zamiast kosztu obsługi. Ewentualnie osobna nisza w Remonty: ocena ryzyka odspojenia po pożarze (usługa doradcza) — zostawiamy w rezerwie.

**Pierwszy krok (pomiar, tydzień).** Weź istniejącą kolejkę (odczyty Mestio): policz, jaki % predykcji miałby "sąsiadów z zgodną klasą" ≥80% i lokalną skuteczność ≥75% na danych z odpowiedzi. Próg: **jeśli 60% predykcji spełnia próg → DCAL wchodzi do workera kolejki jako flaga automat/human; poniżej — najpierw jakość etykiet, nie mechanizm.**

**Ryzyko / pytanie.** Liczby (0.80/0.75) są "wyborami operacyjnymi" dla tej bazy — nasze progi musimy policzyć na własnych danych. Artykuł naukowy pod DOI 10.1590/s1678-86212026000101027 opisuje wcześniejszą wersję (855 próbek).

## 7. RDK X5 Culvert Inspection — kamera + INT8 na karty $, potwierdzanie 2-z-3

**Repo:** https://github.com/Magnolia-vosk/RDK-X5-Culvert-Inspection-System · MIT · 2★ · culvert inspection · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "IMX219 / BGR / NV12 → CulvertDetector（hb_dnn，X5 BPU，INT8，640×640 NV12）→ six-output YOLO11 ... → class-aware NMS（conf 0.22，IoU 0.70，max 300）→ 2-of-3 temporal confirmation（IoU 0.30，window 3）→ JSONL 事件 / annotated 输出"
> "四类缺陷：`0 crack`、`1 spalling`、`2 exposed_rebar`、`3 water_seepage`。"
> "纯 BPU 推理约 35 ms；decoded-frame 管线约 18 FPS；实时相机（1080p）整体约 12–16 FPS"
> "当前为 `DEMO_READY`，**不是** `FIELD_VALIDATED` 或 `PRODUCTION_READY`。"

Twarde liczby: cztery klasy (pęknięcie, odspojenie, odsłonięte zbrojenie, przeciek), inferencja INT8 ~35 ms, 12–16 FPS live, potwierdzenie 2-z-3 klatek (IoU 0.30, okno 3); status DEMO_READY; wagi i dataset NIE w repo; 60 s live kamery = 94–96 °C (problem termiczny).

**NASZA PROPOZYCJA.** Bierzemy dwie rzeczy: (1) **2-of-3 temporal confirmation jako standard naszej inspekcji** (drony nasłuch i kamery: zdarzenie wliczamy tylko gdy wystąpiło w 2 z 3 kolejnych klatek/nagrani — tani filtr fałszywych alarmów, przepis gotowy: próg IoU 0.30, okno 3); (2) pomysł taniej usługi przeglądu kanałów opadowych i przepustów kamerą na karcie wstawkowej zamiast drogiego inspektora CCTV. Czego NIE bierzemy: kodu pipeline (specyficzny dla RDK X5/hb_dnn) i modelu (brak w repo).

**Jak zarobić.** Drony/usługa: "przegląd przepustu i kanału opadowego z zapisem zdarzeń (JSONL) + zdjęcia" dla wspólnot — pack 300–500 zł/przegląd; znaleziony przeciek/odspojenie = wycena remontu = 1% od umowy z obu stron. Abonament przeglądowy: 1×/rok dla wspólnot z kanałami >10 lat.

**Pierwszy krok (pomiar, tydzień).** Pytanie do 3 wspólnot (swoje kanały/kontakty z zarządców): ile razy w 5 latach kanał był przeglądany i ile kosztował ostatni przegląd CCTV. Próg: **kanały >10 lat i ostatni przegląd >1 500 zł → jest rynek, robimy ofertę; poniżej — koszt za niski, zostaje w backlogu dronów.**

**Ryzyko / pytanie.** Termika (94–96 °C w 60 s) — dłuższa praca wymaga chłodzenia; model nieopublikowany; weryfikacja "in field" nie zrobiona — też nasz pomiar to pierwszy.

## 8. Arduino silo moisture — steruj wentylacją pomiarem warstw, nie zegarem

**Repo:** https://github.com/muhammadfikri-dev/arduino-uno-grain-silo-moisture · MIT · 0★ · silo aeration · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Grain preservation system reading multi-tier capacitive moisture cables and temperature arrays inside silos, preventing hot-spots and mold with smart aeration fans."
> "**Deterministic Non-Blocking State Machine:** Memisahkan pemrosesan sinyal presisi tinggi dari task telemetri untuk mencegah *latency jitter*."
> "**Hardware Failsafe & Emergency Interlock:** Perlindungan otomatis jika terjadi anomali tegangan, kelebihan beban arus, atau pemicuan tombol *Emergency Stop*."

Twarde liczby: Arduino Uno ATmega328P 16 MHz; czujniki BME280/SHT31 na I2C; przekaźnik wielokanałowy na wentylator; EEPROM na setpointy (przetrwanie przerwy); alarm akustyczny; telemetry LoRa; E-stop na przerwaniu INT0.

**NASZA PROPOZYCJA.** Mechanizm "wielowarstwowy pomiar → sterowanie obciążeniem wg pomiaru, nie wg harmonogramu" przenosimy do Strażnika Mocy: wentylatory, klimatyzatory i nagrzewnice w magazynach, komorach i farmach często grzeją/wietrzą po zegarze, nie po pomiarze. Bierzemy: hierarchię warstw pomiarowych, state machine bez blokowania, failsafe + E-stop, EEPROM z setpointami (konfiguracja przeżywa restart). Czego NIE bierzemy: części o nawadnianiu/irigacji z README (mieszana dokumentacja) — nasza domena to wentylacja i energia.

**Jak zarobić.** SkanerCen-rozszerzenie: audyt rachunku obiektu z wentylacją → oferta sterowania wg pomiaru: % od udokumentowanej oszczędności albo abonament za monitoring zużycia (analiza obciążenia z danych taryfy B/C). Pasuje do taryfy C (piki) — przenieś pracę wentylatora poza pik.

**Pierwszy krok (pomiar, tydzień).** Zbierz 1 rachunek/analizę obciążenia obiektu z wentylacją (magazyn, suszarnia, wytwórnia) — policz szacowany czas pracy wentylatora z profilu obciążenia. Próg: **wentylator ≥50 h/mies i praca w godzinach szczytu taryfy → obiekt kandydatem na pilota sterowania; poniżej — zapisujemy jako procedurę audytu.**

**Ryzyko / pytanie.** README marketingowy (nie podaje zmierzonych oszczędności); oszczędność do udowodnienia pomiarem u nas — dlatego pierwszy krok to pomiar, nie montaż.

## 9. Grafana Cloud vending machine — zlecenie zasobu jako plik w Git (katalog inercyjny)

**Repo:** https://github.com/rknightion/grafana-cloud-vending-machine · Apache-2.0 · 1★ · vending machine (GitOps) · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "This repository is a portable reference architecture for vending Grafana Cloud stacks through a small, declarative Kubernetes API. Argo CD owns the objects in Git, Crossplane renders and reconciles Grafana Cloud resources, and External Secrets Operator (ESO) moves credentials between Kubernetes and an external secret store."
> "The top-level `enabled/` directory starts empty, so copying or installing this repository cannot create a stack until a user copies an inert catalog example, edits it, reviews the render, and commits the request."

Twarde liczby: jeden plik żądania = jeden stack (organizacja, region, profil); 20+ stron dokumentacji (concepts, secrets, governance, migration); bezpieczeństwo: katalog inercyjny domyślnie pusty, sekrety przez ESO, Rotacja credentials w baseline; upgrade z checklistą migracji.

**NASZA PROPOZYCJA.** Wzorzec "żądanie = plik w git + review przed wdrożeniem, default-off" przenosimy do kilde/herdr: dodanie skilki, agenta lub nowego zadania harmonogramu = KARTA ŻĄDANIA w repo (katalog wzorców inercyjnych: skopiuj, uzupełnij, review, commit), nie ręczna zmiana configów. Dla Operator24 ten sam wzorzec obsługuje "instalacje": definicja zlecenia jako plik, który wspólnota i wykonawca zatwierdzają przed wdrożeniem (dowód w historii git). Czego NIE bierzemy: Kubernetes/Crossplane — za ciężko na naszą skalę; bierzemy SPOSOB ORGANIZACJI.

**Jak zarobić.** Bez bezpośredniego przychodu dziś: oszczędność czasu i mniej awarii we flocie (herdr/A0), a w Operator24 = formalny przebieg "żądanie → review → wykonanie" jako dokument sprzedażowy dla klientów (widać, że nic nie dzieje się "poza procesem").

**Pierwszy krok (pomiar, tydzień).** Utwórz katalog wzorców inercyjnych (1 szablon: "dodaj skilkę do herdr") i przez tydzień trzymaj wszystkie nowe skille/fleety wyłącznie przez kartę żądania + ręczny review. Próg: **jeśli w tym tygodniu i tak coś wdrożono obok procesu → wzorzec nie trzyma procesu, upraszczamy; jeśli wytrzymał — zostaje standard.**

**Ryzyko / pytanie.** Apache-2.0 pozwala i na kod, ale nie kopiujemy (inna domena); dokumentacja 20 stron świadczy, że wzorzec ma koszty utrzymania — przyjmujemy minimalną wersję (katalog + review).

## 10. 2ndPressing — naprawiaj tylko wykryte, resztę zostaw bit-po-bicie (GPL-3.0)

**Repo:** https://github.com/micki-b/2ndPressing · GPL-3.0-or-later (plik w repo) · 1★ · vinyl pressing · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "A compact neural network finds clicks and pops; each flagged passage is rebuilt from the music on either side; every other sample passes through untouched, bit for bit. It runs in near real time on modest hardware."
> "1. **Detect**: a small causal neural network flags damaged samples. 2. **Repair**: flagged spans only are filled by autoregressive (LSAR) interpolation. 3. **Pass through**: every other sample is untouched (bit-exact)."

Twarde liczby (baseline klasyczny, split test 24 albumy, 2026-11-14): recall napraw VinylStudio 59.9%, fałszywe alarmy 49.7/min, czystego dźwięku dotknięte 0.13%, SNR na sztucznych lukach LSAR 10.9 dB vs interpolacja liniowa 7.0 dB, ~105× real time (Python, 1 rdzeń, stereo); font IBM Plex OFL.

**NASZA PROPOZYCJA.** Mechanizm przenosimy do dronów nasłuch: nagrania akustyczne (nieszczelności, hałas maszyn) najczęściej są "naprawiane" całościowo, co niszczy dowód. Zasada "wykryj → napraw TYLKO flagged fragment → resztę archiwizuj bit-exact" daje raport z nagrań bez zafałszowania materiału (dowód nadaje się do rozliczenia szkody). Ewentualnie: czyszczenie nagrań z pól (wiatr, deszcz) przed analizą. Czego NIE bierzemy: kodu — GPL-3.0 = wyklucza zamknięty produkt; domeny winyl do szuflady rezerwy.

**Jak zarobić.** Pakiet nasłuchowy: "nagranie + raport wykryć" z gwarancją bit-exact dla oryginału (argument zaufania). Płatność per nagranie lub w pakiecie usługi dronów.

**Pierwszy krok (pomiar, tydzień).** 5 nagrań testowych (np. szum wentylatora + wstrzyknięte znane artefakty lub fragmenty z pól); policz recall i fałszywe alarmy. Próg: **fałszywe alarmy <1/min na czystym materiale i recall >50% → mechanizm wchodzi do specyfikacji nasłuchu; inaczej odłóż (nasze nagrania są krótkie, FA bije użyteczność).**

**Ryzyko / pytanie.** GPL-3.0: jedyna droga komercyjna = osobny proces/licencjonowany komponent albo pełna reimplementacja od zera. Trening na prywatnej bibliotece autora — dane nie do wzięcia.

## 11. Rockbolt 6-DoF pose — geometryczna metoda bije uczenie dla cienkiego obiektu

**Repo:** https://github.com/harshitjain-robo/abb-rockbolt-pose · MIT · 0★ · rock bolts · sprawdzone 2026-12-05

**ORYGINAŁ** (dosłownie z README):
> "Finding discarded rock bolts in a cluttered rock bed and estimating where they are in 3D, so a robot arm can pick them off a mine conveyor. Position lands within 0.055 m of hand-measured ground truth."
> "| Learned quaternion, bolt axis only | 9.7 deg | 22.8 deg |" ... "| PCA on the cloud, no learning at all | **0.62 deg** | 5.9 deg |"

Twarde liczby: Mask R-CNN (ResNet-50 FPN, fine-tune 1000+ klatek RGB-D); błąd centroidu 0.055 m średnio / 0.041 m medianę / 0.153 m worst (10 klatek, ground truth w CSV w repo); segmentacja 95.5–98.9% confidence; długość odzyskana 0.14–0.65 m; orientacja: learned quaternion 28.4° vs PCA bez uczenia 0.62° na osi.

**NASZA PROPOZYCJA.** Najcenniejsza jest LEKCJA, nie kod: dla długich cienkich elementów (rury, przepusty, pręty, profile elewacji) orientację licz z GEOMETRII (chmura punktów + PCA), nie z sieci — w tym projekcie PCA dał 0.62°, sieć 28.4°. Bierzemy: pipeline "maska → back-projection przez intrinsics → PCA oś + końce" jako standard pomiaru pozycji elementów w raportach z dronów. Czego NIE bierzemy: regresji quaternionów i trenowania na sztucznych śrubach (dowód już jest, że nie warto).

**Jak zarobić.** Drony: raport z inspekcji z geolokalizacją i wymiarami elementów (nie tylko zdjęcia) — "gdzie i o ile metrów" jest tym, co wykonawca kupuje do wyceny remontu = wejście do 1% od umowy.

**Pierwszy krok (pomiar, tydzień).** Telefon/tablet z LiDAR (iPhone/iPad Pro): 10 klatek rury lub przepustu, ręcznie zmierz błąd punktu środkowego względem taśmy. Próg: **błąd <10 cm → wrzuć do specyfikacji raportu dronowego; 10–30 cm → służy tylko do klasyfikacji, nie pomiaru; >30 cm → pomiar odpada, zostaje lekcja o PCA.**

**Ryzyko / pytanie.** Skala głębi i intrinsics zależne od kamery — w repo wprost napisane, że to najkruchejsze ogniwo; mało gwiazdek, dowody liczbowe jednak kompletne (CSV + skrypt reprodukcji).

## Powtórki odrzucone (7)

Kolejne przebiegi zwracają część repo z poprzednich dni — poniższe pominięto jako powtórki (już opisane we wcześniejszych notatkach, regex po katalogu Transfer-Daleki):

- nagalakshmiarumugam/AGRIGAURD
- uthrarajkm2025eee-a11y/grain-silo-aeration-hub
- pierrebrunelle/pixeltable-cheese-cave-aging
- ncreighton/premium-aging-cave-001-cheese-aging-cave-humidity-con
- ncreighton/premium-cheese-culture-001-cheese-culture-management-affi
- ncreighton/premium-cheese-making-001-the-ultimate-cheese-making-tra
- jedchang0308-jenfu/Grease-Trap-Design-System

## Materiał odrzucony i dlaczego (z 56 kandydatów po dedup)

- **Zadania szkolne/symulatory akademickie bez mechanizmu:** olive press w 6 wariantach (Aya-Hamayel, Eng-Aya-Hamayel, ghazaldaraghmeh-lang, besanmaaly, sadeel23, saifsaleh05 — symulacje procesów Linux pipes/signals), Tubes_AKA_coin_change (DP na maszynie z kawą), export-liczby bez opisu.
- **Gry i koncepty:** fkhsq/cavecontrol (modyfikacja Minecrafta), xApriCatex/cellar (idle game), ncreighton/premium-cheese-cave-001 (szablon Notion), 0ph3li/DEAD-WAX (koncepcja prasowni, 100 kopii), maggiezrs/the-olive-press (newsletter marketingowy).
- **Boty/klony i projekty portfolio:** DullVentura/make-fun-planet-earth (żart "patch notes"), jaewebb/vending-machine-company (portfolio), midnight-vending-machine, super-garbanzo, 24xpressmart-crypto, Tech-Demo-BOT (monorepo demo codziennie z X).
- **Kod firmware bez oceny zawartości (README puste/lukrowe):** Nirvana110230/culvert-inspection-robot i culvert-simulation (brak opisu — za mało mechanizmu dziś, ale ROS2/Gazebo dla przepustów jest ciekawe; zostaje w rejestrze), DavidAlvarIS/Max3D_Firmware, Wobin/MTB-Mk1 (mod gry Darktide).
- **Narzędzia działające, ale poza portfelem:** olliemaller/aioescea (sterowanie kominkami gazowymi; NOASSERTION), chendengji/windows-gui-automation (automation w GUI; brak licencji), Crestily/studio-toolbox (proceduralne studio 3D), andrew-myers-collab/training-impact-tool-go (retrejning po zmianie dokumentu — ciekawy mechanizm, brak powiązania z portfelem dziś), soksak-app/core, techeazyhq-cpu/techeazy-commons (wewnętrzne biblioteki firmowe).
- **Wyszukiwarki winyli (trzy warianty jednego mechanizmu photo→Discogs):** lucaswalsh90-ctrl/cratecheck, pavelbah96/magic-vision-vinyl, banjonay1992/crate — ładny mechanizm "zdjęcie → dokładny wariant + cena", ale poza portfelem; mechanizm do zapamiętania dla dedup ofert zdjęciami.
- **SvenJaeger84/vinyl-limited-editions-germany:** agregacja cen i nakładów, NOASSERTION — mechanizm scrapera notowany, domena odpada.
- **Defekty betonu: drugi rzut (licencje lub dublowanie kart):** dlwnsqja04/Concrete-Defect-Segmentation (YOLOv8s-seg, brak licencji — nie kopiujemy), Kshizo/bridge-defect-annotator (brak licencji), Sushanth290 (brak licencji), Fire-Induced-Concrete-Spalling-Dataset (dataset użyty przez kartę 6), vidit0123 (MIT, ale pokrywa się tematycznie z kartą 5 — zostawiamy jako uzupełnienie).
- **Rock bolts: drugi rzut:** talent-lang/recruiting-rocket (rekrutacja do Bolt Farm — homonim), FreshNar/django-rocket (Django), micobulacsao61995-lab/UnimaxIndustrialGalvanizing (strona firmy).
- **Silo aeration drugi rzut:** logavinayagam-p (Java Spring Boot projekt zaliczeniowy, brak licencji).

## KTO TO OPRACOWAŁ

- Materiał: GitHub Search API przez skrypt `krotka_lista_transfer.py` v26 na VPS ([adres-IP-usunięty]), 12 nowych dziedzin, 63 repo, 0 błędów.
- Selekcja i synteza: Hermes (wyłącznie; lokalny model 3B nie uczestniczył — 0 kart z 3B).
- Weryfikacja: README przez API (11 z 11 kart), pliki LICENSE przeczytane z treści dla pozycji NOASSERTION/brak etykiety (daniswaramp → MIT, rebarcount → CC0, RatSignal → brak pliku).


## Pełny rejestr przebiegu (63 pozycje)

Karty: pozycje opisane w notatce. Reszta: materiał odrzucony (uzasadnienia w sekcji "Materiał odrzucony").

| repo | licencja | ★ | dziedzina | opis (1 linijka) |
|---|---|---|---|---|
| KARTA [Magnolia-vosk/RDK-X5-Culvert-Inspection-System](https://github.com/Magnolia-vosk/RDK-X5-Culvert-Inspection-System) | MIT | 2 | culvert inspection | 基于 RDK X5、IMX219、OpenCV DNN、ONNX 与 PySide6 的涵洞裂缝候选检测和远程巡检展示系统。 |
| - [Nirvana110230/culvert-inspection-robot](https://github.com/Nirvana110230/culvert-inspection-robot) | unknown | 1 | culvert inspection |  |
| - [DavidAlvarIS/Max3D_Firmware](https://github.com/DavidAlvarIS/Max3D_Firmware) | unknown | 1 | vending machine | Latest Firmware for machine Celular Charger Vending |
| KARTA [rknightion/grafana-cloud-vending-machine](https://github.com/rknightion/grafana-cloud-vending-machine) | Apache-2.0 | 1 | vending machine | Provision Grafana Cloud stacks at scale, with style. Declarative request API, Argo CD owns Git, Crossplane reconciles the cloud. |
| - [fkhsq/cavecontrol](https://github.com/fkhsq/cavecontrol) | unknown | 1 | cheese cave | 极简洞穴：稀疏保留原版形态大奶酪洞 / Minimal caves: sparse vanilla-style cheese caves for Minecraft 1.20.1 (Fabric) |
| - [Wobin/MTB-Mk1](https://github.com/Wobin/MTB-Mk1) | unknown | 1 | rock bolts | Darktide mod: a random gun sight bolted to the Ogryn's Big Friendly Rock, with zoom while aiming. |
| KARTA [micki-b/2ndPressing](https://github.com/micki-b/2ndPressing) | GPL-3.0 | 1 | vinyl pressing | Near-real-time click and pop removal for vinyl transfers: plugin (CLAP/VST3/AU), desktop app and CLI. GPL-3.0. |
| - [andrew-myers-collab/training-impact-tool-go](https://github.com/andrew-myers-collab/training-impact-tool-go) | MIT | 0 | tool library | Go port of training-impact-tool: List the roles and people who must retrain when a document revision changes, from a role-to-document matrix |
| - [olliemaller/aioescea](https://github.com/olliemaller/aioescea) | NOASSERTION | 0 | tool library | Async Python library for Escea gas fireplaces on the local network: Gen2 Ethernet (UDP) and Gen3 Wi-Fi (NCAPI). Discovery, control, timers a |
| - [soksak-app/core](https://github.com/soksak-app/core) | MIT | 0 | tool library | soksak core: layout library, workbench, hosts and tools |
| - [Crestily/studio-toolbox](https://github.com/Crestily/studio-toolbox) | unknown | 0 | tool library | Procedural 3D studio: tool library, scenes (M4, GLS, Naruto figure), viewers. Automated backups. |
| - [chendengji/windows-gui-automation](https://github.com/chendengji/windows-gui-automation) | unknown | 0 | tool library | Windows GUI automation decision-layer skill: tool selection / workflow decisions + pure-coordinate record-to-script pipeline (click-recorder |
| - [techeazyhq-cpu/techeazy-commons](https://github.com/techeazyhq-cpu/techeazy-commons) | Apache-2.0 | 0 | tool library | Shared Java libraries, Gradle build conventions, tooling and quality standards used across TechEazyHQ products (Apache-2.0) |
| - [computedocean/Tech-Demo-BOT](https://github.com/computedocean/Tech-Demo-BOT) | unknown | 0 | tool library | Monorepo of small tech demos — one new library or tool scouted from X bookmarks each weekday, built as a single-user MVP. |
| KARTA [iaac-maai/2627-t1-aim1-g04-neural-networks](https://github.com/iaac-maai/2627-t1-aim1-g04-neural-networks) | MIT | 0 | rebar corrosion | Day 4 (AI Methods I, IAAC MaAI): YOLO26n-seg fine-tuned to segment cracks, spalling, rebar exposure, rebar corrosion and crushing on photos  |
| KARTA [rebarcount/rebar-rust-section-loss](https://github.com/rebarcount/rebar-rust-section-loss) | NOASSERTION | 0 | rebar corrosion | Cross-section a reinforcing bar loses for a measured diameter loss, by bar size. The caliper side of the ACI 318-19 [adres-IP-usunięty](b) rust accepta |
| KARTA [daniswaramp/steel-rebar-corrosion-strength](https://github.com/daniswaramp/steel-rebar-corrosion-strength) | NOASSERTION | 0 | rebar corrosion | 1,349 tensile tests on corroded reinforcing bars, asking whether the mass-loss design formula an assessor reaches for describes the damage o |
| KARTA [MarceloAmaral28/spalling-confiabilidade](https://github.com/MarceloAmaral28/spalling-confiabilidade) | MIT | 0 | concrete spalling | Fire-induced concrete spalling prediction and pointwise prediction reliability assessment using XGBoost, DCAL and SHAP. |
| - [Sushanth290/Structural-health-monitoring-using-digital-image-processing](https://github.com/Sushanth290/Structural-health-monitoring-using-digital-image-processing) | unknown | 0 | concrete spalling | Developed a Digital Image Processing (DIP)-based framework for automated structural damage detection and assessment, focusing on crack detec |
| - [dlwnsqja04/Concrete-Defect-Segmentation](https://github.com/dlwnsqja04/Concrete-Defect-Segmentation) | unknown | 0 | concrete spalling | YOLOv8s-Seg project for segmenting cracks, efflorescence, and spalling in concrete surface images. |
| - [MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset](https://github.com/MarceloAmaral28/Fire-Induced-Concrete-Spalling-Dataset) | unknown | 0 | concrete spalling | Dataset for machine-learning classification of fire-induced concrete spalling. |
| - [Kshizo/bridge-defect-annotator](https://github.com/Kshizo/bridge-defect-annotator) | unknown | 0 | concrete spalling | Segment concrete bridge-inspection photos into crack, spalling and exposed-rebar masks. OpenCV detectors plus an optional trained YOLOv8-seg |
| - [vidit0123/An-AI-Enabled-Framework-for-Structural-Integrity-Analysis-and-Ri[REDACTED]](https://github.com/vidit0123/An-AI-Enabled-Framework-for-Structural-Integrity-Analysis-and-Ri[REDACTED]) | MIT | 0 | concrete spalling | AI-powered framework for structural defect detection and risk assessment using YOLOv8, image processing, VQA, and LLMs. Detects cracks, reba |
| - [Nirvana110230/culvert-simulation](https://github.com/Nirvana110230/culvert-simulation) | MIT | 0 | culvert inspection | Physical Gazebo and ROS 2 simulation for the culvert inspection robot |
| - [nagalakshmiarumugam/AGRIGAURD](https://github.com/nagalakshmiarumugam/AGRIGAURD) | unknown | 0 | silo aeration | IoT-Based Smart Grain Silo Monitoring and Automatic Aeration System |
| - [logavinayagam-p/Autonomous-Agricultural-Grain-Silo-Aeration-Quality-Optimization-Hub-](https://github.com/logavinayagam-p/Autonomous-Agricultural-Grain-Silo-Aeration-Quality-Optimization-Hub-) | unknown | 0 | silo aeration | Java Spring Boot Project(End-Sem) |
| - [uthrarajkm2025eee-a11y/grain-silo-aeration-hub](https://github.com/uthrarajkm2025eee-a11y/grain-silo-aeration-hub) | unknown | 0 | silo aeration | Spring Boot + MySQL platform for automated grain silo climate monitoring, aeration control, and cooperative billing — role-based accounting  |
| KARTA [muhammadfikri-dev/arduino-uno-grain-silo-moisture](https://github.com/muhammadfikri-dev/arduino-uno-grain-silo-moisture) | MIT | 0 | silo aeration | Firmware Produksi Arduino Uno - Arduino Uno Multi-Depth Grain Silo Moisture & Aeration Fan Controller - Dibuat dengan ❤️ oleh Muhammad Fikri |
| - [nurakhadiaramadhani-netizen/Tubes_AKA_coin_change_rekursif_vs_iteratif](https://github.com/nurakhadiaramadhani-netizen/Tubes_AKA_coin_change_rekursif_vs_iteratif) | unknown | 0 | vending machine | Perbandingan kompleksitas algoritma rekursif vs iteratif (Dynamic Programming) pada masalah Coin Change: menghitung jumlah cara kembalian ve |
| - [DullVentura/make-fun-planet-earth-v2-patch-notes](https://github.com/DullVentura/make-fun-planet-earth-v2-patch-notes) | NOASSERTION | 0 | vending machine | Planet Earth v2.0 Patch Notes entry for make.fun — known issue: the vending machine keeps your money and the snack. |
| - [24xpressmart-crypto/super-garbanzo](https://github.com/24xpressmart-crypto/super-garbanzo) | unknown | 0 | vending machine | vending machines  |
| - [airplane0726/midnight-vending-machine](https://github.com/airplane0726/midnight-vending-machine) | unknown | 0 | vending machine |  |
| - [jaewebb/vending-machine-company](https://github.com/jaewebb/vending-machine-company) | unknown | 0 | vending machine | A sample portfolio project showcasing end-to-end coding |
| - [pierrebrunelle/pixeltable-cheese-cave-aging](https://github.com/pierrebrunelle/pixeltable-cheese-cave-aging) | Apache-2.0 | 0 | cheese cave | Scheduled Excel intake pipeline for cheese cave batches and climate loggers, with a local proxy roll-up · built with Pixeltable |
| - [ncreighton/premium-aging-cave-001-cheese-aging-cave-humidity-con](https://github.com/ncreighton/premium-aging-cave-001-cheese-aging-cave-humidity-con) | unknown | 0 | cheese cave | Your aging cheese is suffering from humidity swings you can't track—and you're guessing at adjustments instead of optimizing them. The Chees |
| - [ncreighton/premium-cheese-culture-001-cheese-culture-management-affi](https://github.com/ncreighton/premium-cheese-culture-001-cheese-culture-management-affi) | unknown | 0 | cheese cave | Tired of losing track of which wheel needs turning, when it was last flipped, or whether that cave humidity spiked overnight? The Cheese Cul |
| - [ncreighton/premium-cheese-making-001-the-ultimate-cheese-making-tra](https://github.com/ncreighton/premium-cheese-making-001-the-ultimate-cheese-making-tra) | unknown | 0 | cheese cave | Tired of scribbling aging cave temperatures on sticky notes and forgetting which culture you used in that Gouda from three months ago?  The  |
| - [xApriCatex/cellar](https://github.com/xApriCatex/cellar) | unknown | 0 | cheese cave | Cellar, an idle cheese-cave game: the built game for galaxy.click |
| - [ncreighton/premium-cheese-cave-001-cheese-cave-aging-condition-mo](https://github.com/ncreighton/premium-cheese-cave-001-cheese-cave-aging-condition-mo) | unknown | 0 | cheese cave | Stop guessing if your cheese cave conditions are perfect—your affineur instincts deserve data, not doubt.  This Notion template turns your c |
| - [maggiezrs/the-olive-press](https://github.com/maggiezrs/the-olive-press) | unknown | 0 | olive press | Freshly pressed marketing insights. A daily digital marketing publication exploring AI, paid media, creative inspiration and business growth |
| - [saifsaleh05/olive-press-simulation](https://github.com/saifsaleh05/olive-press-simulation) | unknown | 0 | olive press |  |
| - [Aya-Hamayel/olive-press](https://github.com/Aya-Hamayel/olive-press) | unknown | 0 | olive press | Olive Press Simulation using Linux Processes, Pipes and Signals |
| - [besanmaaly/Olive-press-machine-olive-oil-extraction-simulation](https://github.com/besanmaaly/Olive-press-machine-olive-oil-extraction-simulation) | unknown | 0 | olive press |  |
| - [sadeel23/Olive-Press](https://github.com/sadeel23/Olive-Press) | unknown | 0 | olive press |  |
| - [Eng-Aya-Hamayel/olive-press](https://github.com/Eng-Aya-Hamayel/olive-press) | unknown | 0 | olive press |  |
| - [ghazaldaraghmeh-lang/Signals-Pipes-Fifos-under-Linux](https://github.com/ghazaldaraghmeh-lang/Signals-Pipes-Fifos-under-Linux) | unknown | 0 | olive press | Olive press machine (olive-oil extraction) simulation using signals and/or pipes and/or fifos |
| - [slizzlewizzle/greaselog](https://github.com/slizzlewizzle/greaselog) | unknown | 0 | grease trap | GreaseLog - grease trap (FOG) record-keeping rules by city, plus a free printable grease trap service log for restaurants. |
| - [jedchang0308-jenfu/Grease-Trap-Design-System](https://github.com/jedchang0308-jenfu/Grease-Trap-Design-System) | unknown | 0 | grease trap |  |
| KARTA [aahangan/RatSignal](https://github.com/aahangan/RatSignal) | unknown | 0 | grease trap | Daily sales leads for pest control and grease-trap companies, built from NYC and Chicago restaurant-inspection open data. |
| - [SeaWork-Labs/septic-tank-grease-trap-engineering-tender](https://github.com/SeaWork-Labs/septic-tank-grease-trap-engineering-tender) | unknown | 0 | grease trap | 由世舶招投标数据 API 提供全国公告、中标、采购意向、企业监控数据等能力支持；本包只直接实现Agent列表与正文详情，其他能力不表示均已接入。实际数据覆盖、历史范围、权限、费用及开通权益以服务商为准。面向化粪池、隔油池和相关成品设备，两类默认按或关系查询并分别标注，不要求一条公 |
| KARTA [shihaowei49-cloud/grease-trap-manifest-reconciler](https://github.com/shihaowei49-cloud/grease-trap-manifest-reconciler) | MIT | 0 | grease trap | Zero-dependency ES module for fixed-point tenth-gallon grease trap manifest reconciliation and Florida 30-day deadline tracking |
| - [honda1994/grease-trap-shimao](https://github.com/honda1994/grease-trap-shimao) | unknown | 0 | grease trap |  |
| - [honda1994/grease-trap](https://github.com/honda1994/grease-trap) | unknown | 0 | grease trap |  |
| - [talent-lang/recruiting-rocket](https://github.com/talent-lang/recruiting-rocket) | unknown | 0 | rock bolts | Automatic Scoring of applicants applying to work at Bolt Farm Treehouse. |
| KARTA [harshitjain-robo/abb-rockbolt-pose](https://github.com/harshitjain-robo/abb-rockbolt-pose) | MIT | 0 | rock bolts | 6-DoF pose estimation of rock bolts from RGB-D. Mask R-CNN segmentation, point-cloud reconstruction and PCA geometry. ABB-sponsored, Umea Un |
| - [FreshNar/django-rocket](https://github.com/FreshNar/django-rocket) | unknown | 0 | rock bolts | Nuts and bolts for configuring what I use for django apps. Includes Tailwind and enviornment variables config by default. |
| - [micobulacsao61995-lab/UnimaxIndustrialGalvanizing](https://github.com/micobulacsao61995-lab/UnimaxIndustrialGalvanizing) | unknown | 0 | rock bolts | Unimax Industrial Galvanizing Inc., part of the Unimax Group of Companies, is located at New Mexico Business Park, Province of Pampanga. We  |
| - [pnicol66-sketch/vinyl-archive](https://github.com/pnicol66-sketch/vinyl-archive) | unknown | 0 | vinyl pressing | vinylcurator.net - a documented vinyl archive: pressings photographed, transcribed, and researched |
| - [lucaswalsh90-ctrl/cratecheck](https://github.com/lucaswalsh90-ctrl/cratecheck) | unknown | 0 | vinyl pressing | Photograph a vinyl record and get its exact pressing and value |
| - [0ph3li/DEAD-WAX](https://github.com/0ph3li/DEAD-WAX) | unknown | 0 | vinyl pressing | DEAD WAX is a concept vinyl pressing plant in Kelham Island, Sheffield, in the old cutlery mills by the river Don. It presses a record exact |
| - [SvenJaeger84/vinyl-limited-editions-germany](https://github.com/SvenJaeger84/vinyl-limited-editions-germany) | NOASSERTION | 0 | vinyl pressing | Prices, run sizes and pressing colours of limited vinyl editions in German shops. Aggregated open data by VinylWelten, CC BY 4.0. |
| - [pavelbah96/magic-vision-vinyl](https://github.com/pavelbah96/magic-vision-vinyl) | unknown | 0 | vinyl pressing | Vinyl record lookup from a phone photo: album, pressing and Discogs price |
| - [banjonay1992/crate](https://github.com/banjonay1992/crate) | MIT | 0 | vinyl pressing | A vinyl-digging companion for iPhone: scan a record, find the exact pressing on Discogs, check your wantlist and prices, even offline. |

Koniec notatki: 2026-12-05. Repo w tabeli: 63.
