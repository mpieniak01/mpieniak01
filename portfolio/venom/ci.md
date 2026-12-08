# Jak Venom kontroluje jakość zmian

**Venom · proces wytwarzania**<br>
Przegląd konfiguracji i wyników · 6 grudnia 2026 · rewizja kodu `a37fb76d`

[Spis dokumentów portfolio](README.md#dokumenty) · [Pobierz dokument w PDF](https://github.com/mpieniak01/mpieniak01/releases/download/venom-portfolio-pl-2026-12-08-v4/venom-ci.pdf)

## Droga zmiany do main

Autor, również agent programistyczny, zaczyna od testu zmienionego obszaru. Lokalna bramka sprawdza zmianę przed wysłaniem. GitHub powtarza część kontroli na osobnym runnerze i dodaje weryfikację integracyjną. Po scaleniu dochodzą przebiegi dla `main`.

![Trzy etapy kontroli jakości. Błąd lokalny lub uwaga z PR prowadzi z powrotem do diagnozy, poprawki i ponownej próby.](media/venom-ci-przeplyw.png)

Wynik przebiegu jest dowodem dla konkretnej rewizji. Gdy pojawia się błąd lub uwaga, autor odczytuje log albo raport, odtwarza przypadek, wprowadza poprawkę i ponawia właściwą bramkę. W opisie PR zapisuje wykonane polecenia, wyniki, pokrycie zmienionych linii oraz przyczyny pominięć. [Instrukcja dla autorów][agents] · [Szablon PR][template]

**Jak czytać strzałkę do scalenia.** Autor lub opiekun repozytorium podejmuje decyzję po odczytaniu wyników. Reguły gałęzi określają, które warunki GitHub egzekwuje automatycznie. [Zielony wynik i ochrona main](#zielony-wynik-i-ochrona-main)

**Przykład w tym dokumencie.** PR #648 pokazuje poprawki po recenzji CodeRabbit, pominięcie recenzji końcowej rewizji przez limit i osobny przebieg na `main`. [Studium PR #648](#studium-pr-648)

## Lokalna bramka jakości

Podczas commita skonfigurowane hooki sprawdzają format i lint oraz zgodność katalogu testów ze zmienianym zakresem. Hook pre-push uruchamia `make pr-fast` przy zmianie wykrytej w objętych obszarach. Samo polecenie porównuje zmianę z bazą Git i wybiera potrzebne ścieżki backendu, frontendu i kontraktu OpenAPI. [Konfiguracja hooków][hooks] · [Selektor `pr-fast`][prfast]

| Mechanizm | Wartość i zakres |
| --- | --- |
| **Limit wykonania w WSL** | **15 min, 4 GiB RAM bez swapu, CPU 200%**, czyli zasoby odpowiadające dwóm rdzeniom. Jeden zakres systemd obejmuje workery, kompilatory i ich potomków. Blokada zapobiega równoległym uruchomieniom przez tego samego użytkownika. |
| **Budżet doboru testów** | **90 s szacowanego kosztu**. Ogranicza dobór opcjonalnych testów. Baseline, testy zmienione i powiązane oraz kotwice progów pokrycia mogą przekroczyć tę wartość. |
| **Wynik pokrycia** | **80% zmienionych linii** podlegających pomiarowi i osobne minima dla wskazanych plików. Przy brakującym pokryciu selektor może dołączyć dodatkowe testy. |
| **Dowody i pominięcia** | Dobór i wynik trafiają do logu, a testy i pokrycie do raportów. Ścieżka szybkiego pokrycia wyłącza m.in. live model, ręczny LLM, Docker i performance. Przy wyniku bez mierzalnych linii obowiązuje osobna analiza zakresu zmiany. |

**Przykład z PR #648.** Opis odbioru odnotowuje zaliczony `make pr-fast`, **3 777 zaliczonych testów backendu**, 9 pominiętych i **91,38% pokrycia zmienionych linii**. Próby celowane objęły osobno 396 przypadków. Te liczby pochodzą z opisu lokalnego odbioru. Wyniki końcowej rewizji GitHub są w sekcji [GitHub przed scaleniem](#github-przed-scaleniem). [Opis PR][pr] · [Dobór testów][selector] · [Progi pokrycia][coverage] · [Interpretacja wyniku bez pomiaru][falsegreen]

## Izolacja konfiguracji bramki

Cele `pr-fast`, `agent-pr-fast` i `pr-fast-local` domyślnie używają `ENV_FILE=/dev/null`, więc symulowane kontrole korzystają z ustawień domyślnych aplikacji. Jeśli test ma sprawdzić konkretny profil, można jawnie podać plik z powłoki albo w wywołaniu `make`.

![Lokalna bramka używa jawnego ENV_FILE albo /dev/null, a następnie uruchamia wybrane kontrole.](media/venom-pr-fast-dotenv.svg)

W próbie A/B tej samej selekcji **1098 przypadków** konfiguracja działającego profilu dała **45 niezaliczonych testów**. Z `ENV_FILE=/dev/null` przeszło **1098 testów**. Bramka pre-push zaliczyła **1139 testów**. Pokrycie zmienionych linii aplikacji oznaczono jako **N/A**, ponieważ zmiany objęły Make, test i dokumentację.

[Źródło PlantUML](media/venom-pr-fast-dotenv.puml) · [Venom #656 i raport](https://github.com/mpieniak01/Venom/pull/656) · [Ponowione CI](https://github.com/mpieniak01/Venom/actions/runs/48162646470)

## GitHub przed scaleniem

Na końcowej rewizji PR #648 przeszło **13 zadań GitHub Actions** oraz **3 kontrole integracji** (SonarCloud Code Analysis, GitGuardian i Snyk). CodeRabbit zgłosił status neutralny po pominięciu recenzji tej rewizji. Osobne workflowy mają własne filtry ścieżek. [Wyniki PR][prchecks] · [Status CodeRabbit][bot-final]

![Zależności dziesięciu zadań workflow CI, z SonarCloud po czterech kontrolach, oraz trzy niezależne workflowy PR.](media/venom-ci-github.png)

| Zadania | Co sprawdzają |
| --- | --- |
| **CI · wejście i granice** | **Forbidden Paths Guard** chroni ograniczone ścieżki. **Architecture drift guard** sprawdza kontrakty importów. |
| **CI · backend, frontend i kontrakt** | **Backend lite (pytest)** sprawdza testy i pokrycie zmienionych linii. **Frontend lite (lint)** uruchamia lint, testy jednostkowe frontendu i walidację samodzielnego Studio. **OpenAPI Contract (export + TS codegen)** sprawdza eksport kontraktu i generowane typy. |
| **CI · dokumentacja i rejestr** | **Operator docs drift guard**, **Operator manual drift guard**, **THE_CHAT drift guard** i **Agent state registry guard** pilnują zgodności artefaktów ze źródłami. |
| **CI · SonarCloud Scan** | Czeka na architekturę, backend, frontend i OpenAPI. Manifest wiąże raporty JUnit i coverage z SHA oraz skrótami plików. Skan na PR korzysta z sekretu repozytorium i działa dla gałęzi z tego repozytorium. |
| **Trzy osobne workflowy** | **Quick Validate** sprawdza składnię i zależności CI-lite. **Real API E2E** prowadzi z przeglądarki przez proxy i FastAPI do atrapy modelu. **Web Next Playwright E2E (smoke)** sprawdza frontend z symulowanym serwerem. |

[Konfiguracja CI][ci] · [Quick Validate][quick] · [Real API E2E][e2e] · [Playwright][playwright] · [Manifest raportów][manifest]

## GitHub po scaleniu do main

Push sprawdza commit integracyjny. Dla merge’a #648, `f86df826`, GitHub Actions wykazał **14 zaliczonych zadań, 1 błąd i 1 pominięcie** w przebiegach bezpośrednio po pushu. [CI po scaleniu][main648]

| Workflow | Co sprawdza po pushu na main | Wynik po #648 |
| --- | --- | --- |
| **CI** | Zachowuje zestaw 10 zadań. **Backend lite (pytest)** generuje pełny raport backendu dla Sonara. Na PR ten sam job uruchamia bramkę pokrycia zmienionych linii. | **8 zaliczonych.** [Frontend lite (lint) zakończył się błędem][failed648]. Zależny SonarCloud Scan pominięto. |
| **Simulated regression** | Dwa zadania. Backend uruchamia grupy regresyjne w izolowanej sieci. Frontend buduje aplikację i uruchamia testy jednostkowe oraz przeglądarkowe z symulowanym zapleczem. | [2 zaliczone][mainsim648]. |
| **Quick Validate i Real API E2E** | Ponownie sprawdzają podstawy CI-lite oraz ścieżkę przeglądarka → proxy → API na commicie integracyjnym. | [Quick Validate][mainquick648] i [Real API E2E][maine2e648] zaliczone. |
| **Web Next Playwright E2E i Turbopack Smoke** | Playwright ponawia smoke frontendu. Turbopack sprawdza uruchomienie aplikacji Next.js po zmianach objętych filtrem frontendu. | [Playwright][mainpw648] i [Turbopack][mainturbo648] zaliczone. |

Zestaw zależy od zmienionych ścieżek. Dla porównania po #650 commit `bdd579e6` miał **15 zielonych kontroli**. Ten wynik objął 14 zadań GitHub Actions i status SonarCloud Code Analysis. [Kontrole commita po #650][main650]

Harmonogram i uruchomienia ręczne dają osobne dowody. Na `f86df826` zaliczono później planową regresję symulowaną, Turbopack i nocną kontrolę bezpieczeństwa. `Full CI` ma wyzwalanie ręczne. [Regresja planowa][simschedule] · [Turbopack planowy][turboschedule] · [Security Delta Nightly][securityschedule] · [Full CI][full]

## Studium PR #648

Zmiana objęła 22 pliki. Łączyła aktualności w panelu modeli z obsługą języka rozmowy Direct. Dwie recenzje CodeRabbit dały cztery konkretne uwagi do kodu. [Opis i historia PR][pr]

| Sygnał w PR | Poprawka i sprawdzenie |
| --- | --- |
| **Panel aktualności.** Pierwsza recenzja wskazała trzy przypadki. Błąd lub pusta odpowiedź mogły wyczyścić poprzednią listę. Błąd zapisu lokalnej pamięci mógł odrzucić poprawną odpowiedź. Ponowne otwarcie zakładki wymagało świeżego odczytu z zachowaniem wyświetlanych danych. [Recenzja][bot-review-news] | Commit `56826a1d` zachował poprzednią listę podczas ponawiania, rozdzielił aktualizację widoku od zapisu pamięci i przywrócił odświeżanie przy wejściu. Testy objęły m.in. błędy odświeżania, ponowne otwarcie i przekroczenie limitu pamięci przeglądarki. [Poprawka i testy][fix-news] |
| **Język Direct.** Kolejna recenzja wskazała, że kontekst wykonania mógł użyć domyślnego `pl` mimo innego języka żądania. [Recenzja][bot-review-language] | Commit `4d6670e8` przekazał rozpoznany język do kontekstu Direct. Test sprawdził wybór `en` i `de`. [Poprawka i test][fix-language] |

**Końcowa rewizja.** Na `4d6670e8` CodeRabbit zwrócił `neutral` z komunikatem o limicie częstotliwości. [Wynik CodeRabbit][bot-final] CI, Quick Validate, Real API E2E i Playwright smoke dały niezależne wyniki dla tej rewizji. [CI][ci648] · [Quick Validate][quick648] · [Real API E2E][e2e648] · [Playwright][pw648]

**Commit po scaleniu.** Na `f86df826` GitHub Actions zgłosił błąd w zadaniu Frontend lite (lint). SonarCloud Scan w tym workflow został pominięty. Szersze próby symulowane i oba workflowy z przeglądarką przeszły w swoich przebiegach. [CI][main648] · [Regresja symulowana][mainsim648] · [Real API E2E][maine2e648] · [Playwright][mainpw648]

## Zakres recenzji i zasady integracji

Pięć kolejnych PR-ów pokazuje trzy wyniki CodeRabbit. Kontrola opisu może przejść, bot może zgłosić uwagi do kodu, a limit może zatrzymać kolejną recenzję. Zakres widać po komentarzach i poprawkach.

| PR | Pliki | Co widać w historii CodeRabbit |
| --- | ---: | --- |
| [#647][bot647] | 16 | Zielony status. Zapisana kontrola opisu zakończyła się powodzeniem. |
| [#648][pr] | 22 | Dwie recenzje z uwagami do kodu. Końcowa rewizja pominięta przez limit częstotliwości. |
| [#649][bot649] i [#651][bot651] | 164 i 111 | Recenzje pominięte. Bot wskazał przekroczenie limitu 100 plików oraz brak dostępnych kredytów lub pojemności rozliczanej według użycia. |
| [#650][bot650] | 5 | Zielony status. W recenzjach widać ostrzeżenia o kompletności opisu PR, bez uwag liniowych do kodu. |

### Zielony wynik i ochrona main

**Zielony wynik** zapisuje powodzenie wykonanych kontroli dla danej rewizji. **Ochrona gałęzi** określa, które statusy i akceptacje GitHub automatycznie egzekwuje przed scaleniem. Runbook Venoma opisuje oczekiwane kontrole oraz co najmniej jedną akceptację. Odczyt konfiguracji z 6 grudnia 2026 wykazał wyłączoną klasyczną ochronę `main` i pustą listę aktywnych reguł dla tej gałęzi. [Runbook ochrony][protection]

Tu E2E potwierdza drogę żądania przez przeglądarkę, proxy i API z kontrolowaną odpowiedzią. Jakość modelu, GPU, sprzęt Pi i faktyczne usługi zewnętrzne wymagają własnych prób. [Konfiguracja Real API E2E][e2e]

[agents]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/AGENTS.md
[template]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/pull_request_template.md
[hooks]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.pre-commit-config.yaml
[prfast]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/scripts/pr_fast_check.sh
[selector]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/scripts/resolve_sonar_new_code_tests.py
[coverage]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/make/tests.mk
[falsegreen]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/QUALITY_FALSE_GREEN_TRIAGE.md
[ci]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/workflows/ci.yml
[quick]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/workflows/quick-validate.yml
[e2e]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/workflows/github-real-api-e2e.yml
[full]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/workflows/full-ci.yml
[manifest]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/scripts/sonar_report_manifest.py
[protection]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/BRANCH_PROTECTION.md
[playwright]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/.github/workflows/web-next-playwright-e2e.yml
[pr]: https://github.com/mpieniak01/Venom/pull/648
[prchecks]: https://github.com/mpieniak01/Venom/pull/648/checks
[bot-final]: https://github.com/mpieniak01/Venom/runs/145267774451
[bot-review-news]: https://github.com/mpieniak01/Venom/pull/648#pullrequestreview-6194086134
[bot-review-language]: https://github.com/mpieniak01/Venom/pull/648#pullrequestreview-6194368469
[fix-news]: https://github.com/mpieniak01/Venom/commit/56826a1dd15dee0fc17544124eee1c17bac0e350
[fix-language]: https://github.com/mpieniak01/Venom/commit/4d6670e80a873c2903ab5abf2b446e12b899763f
[ci648]: https://github.com/mpieniak01/Venom/actions/runs/47397745082
[quick648]: https://github.com/mpieniak01/Venom/actions/runs/47397745197
[e2e648]: https://github.com/mpieniak01/Venom/actions/runs/47397745306
[pw648]: https://github.com/mpieniak01/Venom/actions/runs/47397745327
[main648]: https://github.com/mpieniak01/Venom/actions/runs/47399791482
[failed648]: https://github.com/mpieniak01/Venom/actions/runs/47399791482/job/145274900890
[mainsim648]: https://github.com/mpieniak01/Venom/actions/runs/47399791245
[mainquick648]: https://github.com/mpieniak01/Venom/actions/runs/47399791464
[maine2e648]: https://github.com/mpieniak01/Venom/actions/runs/47399791430
[mainpw648]: https://github.com/mpieniak01/Venom/actions/runs/47399791467
[mainturbo648]: https://github.com/mpieniak01/Venom/actions/runs/47399791303
[main650]: https://github.com/mpieniak01/Venom/commit/bdd579e6c5156fa6dd1c7a578cbced2d4ad823cc/checks
[simschedule]: https://github.com/mpieniak01/Venom/actions/runs/47497204369
[turboschedule]: https://github.com/mpieniak01/Venom/actions/runs/47510817869
[securityschedule]: https://github.com/mpieniak01/Venom/actions/runs/47517586130
[bot647]: https://github.com/mpieniak01/Venom/pull/647#issuecomment-7409848266
[bot649]: https://github.com/mpieniak01/Venom/pull/649#issuecomment-7435736483
[bot650]: https://github.com/mpieniak01/Venom/pull/650#issuecomment-7439856127
[bot651]: https://github.com/mpieniak01/Venom/pull/651#issuecomment-7446582312
