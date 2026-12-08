# Venom i Rider-Pi — portfolio techniczne

Venom to otwarta platforma AI projektowana z myślą o pracy lokalnej. Łączy rozmowę, analizę materiałów i automatyzację zadań. Operator może wybrać model, uruchomić zadanie i prześledzić w Inspektorze, co wykonał system. Studio udostępnia rozmowę, materiały i głos, a Venom Full daje dostęp także do agentów, narzędzi, konfiguracji i diagnostyki.

Projekt bada, jak połączyć modele i narzędzia w system, którego działanie można sprawdzić. Przykładowo moduł Rider pozwala analizować obraz z robota na hoście Venoma, podczas gdy ruch i zatrzymanie pozostają pod kontrolą Rider-Pi. [Kod Venoma][venom] · [Kod Rider-Pi][rider]

## Dokumenty

| Dokument | Zakres | PDF |
| --- | --- | --- |
| [Przegląd techniczny](#przegląd-architektury) | Czym jest Venom, jak współpracuje z Rider-Pi i jak dzielą odpowiedzialność. | [Pobierz PDF (12 stron)](https://github.com/mpieniak01/mpieniak01/releases/download/venom-portfolio-pl-2026-12-08-v4/venom-rider-pi-przeglad.pdf) |
| [Suplement inżynierski](suplement.md) | Ścieżki wykonania, integracje, zależności rdzenia i studium Direct. | [Pobierz PDF (19 stron)](https://github.com/mpieniak01/mpieniak01/releases/download/venom-portfolio-pl-2026-12-08-v4/venom-suplement-inzynierski.pdf) |
| [Jak Venom kontroluje jakość zmian](ci.md) | Testy lokalne, kontrole na GitHubie i studium PR #648. | [Pobierz PDF (7 stron)](https://github.com/mpieniak01/mpieniak01/releases/download/venom-portfolio-pl-2026-12-08-v4/venom-ci.pdf) |

Wydanie z 8 grudnia 2026 uzupełnia [cykl zamykania backendu](suplement.md#kontrolowane-zamykanie-backendu), [podgląd i inwentarz kamer](suplement.md#kamery-i-podgląd-w-smart-life) oraz [izolację konfiguracji bramki](ci.md#izolacja-konfiguracji-bramki).

## Trzy przykłady z projektu

| Przykład | Co można prześledzić |
| --- | --- |
| [Obsługa rozmowy Direct](suplement.md#studium-jednej-funkcji--direct) | Drogę od żądania w panelu przez wybór ścieżki obsługi po strumień odpowiedzi i zapis historii. |
| [Współpraca z Rider-Pi](#współpraca-i-wdrożenie) | Podział pracy między platformę AI a urządzenie na przykładzie odczytu stanu, analizy obrazu i zapisu próbki. |
| [Refaktoryzacja rdzenia](suplement.md#zależności-po-refaktoryzacji) | Jak audyt zależności wskazał granice do poprawy i jak sprawdzono efekt zmian. Bezpośrednie zależności pamięci od API spadły z 1 do 0, a importy schematów rozmowy z warstwy usług z 34 do 9. [PR #651][portfolio-refactor] |

## Przegląd architektury

| Zacznij od | Zakres |
| --- | --- |
| [Platforma i sposób wykonania](#platforma-i-sposób-wykonania) | Panel, rdzeń API i trzy ścieżki obsługi poleceń. |
| [Moduły i Rider-Pi](#moduły-i-rider-pi) | Rozszerzenia, własność danych i odpowiedzialność urządzenia. |
| [Współpraca i wdrożenie](#współpraca-i-wdrożenie) | Wymiana danych, scenariusz próbki i zakres odbioru. |
| [Zaufanie i odporność](#zaufanie-i-odporność) | Dostęp operatora, granice danych i reakcje na błędy. |
| [Suplement inżynierski](suplement.md) | Kontrakty, integracje, DSM i studium Direct. |

## Platforma i sposób wykonania

![Kontekst Venoma z operatorem, Rider-Pi i dostawcą modeli](media/kontekst.png)

Panel Next.js i API FastAPI mają wspólne wejście. API udostępnia rozmowę, zadania, zdarzenia i włączone rozszerzenia. W Akademii operator może przygotować trening, w Inspektorze prześledzić wykonanie żądania, a w Przepływach zobaczyć ustawienia decyzji i intencji.

Znana komenda może zostać obsłużona przez dopasowanego dostawcę modułu bez inferencji. Direct może odpowiedzieć lokalnie albo użyć wybranego modelu. Zadanie z identyfikatorem i śladem trafia do orkiestratora, który ustala intencję, przygotowuje kontekst oraz dobiera wykonawcę i narzędzia. [Rdzeń API L3](media/rdzen-api.png) · [Szczegóły ścieżek](suplement.md#trzy-ścieżki-wykonania)

![L2 z granicami panelu, API, runtime’u, magazynów i Pi](media/architektura-l2.png)

W Full panel korzysta z React i Next.js, backend z FastAPI i Uvicorna, a wykonanie agentów z Microsoft Agent Framework. Host wykorzystuje m.in. JSON, LanceDB i lokalny graf. Silniki LLM oraz usługi dodatkowe zależą od profilu. Mapa dojrzałości rozróżnia technologie używane, eksperymentalne i zastąpione. [Warstwowy stos](media/stos.png) · [Mapa dojrzałości](media/dojrzalosc.png)

## Moduły i Rider-Pi

Manifest określa, jak moduł udostępnia router backendu oraz opcjonalny ekran panelu. Obie ścieżki mają osobne warunki dostępności. Rdzeń dostarcza wspólne API, panel i politykę danych. Moduł odpowiada za własną logikę oraz zapis. [Diagram dołączania](media/dolaczanie-modulu.png) · [Kontrakt modułów w kodzie][modules]

| Rozszerzenie | Odpowiedzialność i granica danych |
| --- | --- |
| **Rider** | Wymienia dane z Pi, obsługuje percepcję na hoście i przechowuje próbki z manifestem. Stan sprzętu i konfigurację urządzenia utrzymuje Pi. |
| **Smart Life** | Steruje wybranymi urządzeniami przez Home Assistant. Stan urządzeń należy do HA, a dane aktywności i pogody mają odrębne lokalne magazyny modułu. |
| **Cooperation Lab** | Konfiguruje eksperymenty współpracy modeli i utrwala ich przebieg oraz wyniki. |
| **Brand Studio** | Prowadzi materiały, szkice, kolejkę i audyt. O publikacji do usługi docelowej decyduje operator. |
| **Module Example** | Pokazuje kontrakt routera, ekranu i danych na przykładzie symulowanego przepływu. |

Rider-Pi obsługuje lokalny panel, kamerę, czujniki, konfigurację i ruch. Lokalny wykonawca rozstrzyga o ruchu. STOP i reguły bezpieczeństwa pozostają na Pi. [Architektura urządzenia](media/rider-pi.png)

## Współpraca i wdrożenie

W scenariuszu demonstracyjnym operator odczytuje stan Pi. Klatka lub jej referencja może trafić do percepcji na hoście. Wynik może wrócić na Pi z zachowaniem korelacji żądania. Przy aktywnej kolekcji moduł zapisuje wybraną próbkę w archiwum hosta.

![Sekwencja odczytu urządzenia, zapisu próbki i obliczeń zlecanych przez Pi](media/wspolpraca.png)

Przykładowe stanowisko używało Windows i WSL 2 dla Venoma oraz fizycznego Raspberry Pi. **Migawka z 5 grudnia 2026** potwierdziła dostępność panelu, API Venoma i API Pi przez tunel SSH. Podgląd, inferencja na klatce i zapis próbki stanowią osobny scenariusz odbioru. Profile DEV i PROD mogą korzystać z tego samego hosta przy różnych konfiguracjach i danych. [Profile stanowiska][profiles]

Mobilny Czat 2.0 i Pilot oraz odbiornik Health Connect opisuje [widok dwóch ścieżek HTTPS](suplement.md#mobilny-venom-i-synchronizacja-aktywności).

## Zaufanie i odporność

![Granice operatora, hosta, urządzeń i zewnętrznej inferencji](media/granice-zaufania.png)

Dostęp operatora zależy od wejścia i warunków trasy. Zmiana konfiguracji runtime wymaga lokalnego wejścia. Backend maskuje sekrety w odpowiedzi z konfiguracją. Uprawnienia narzędzi są egzekwowane przez politykę autonomii. Historia i materiały rozmowy mają odrębne magazyny. Przy wybranym dostawcy zewnętrznym adapter może przekazać używaną wiadomość, historię żądania oraz zakres wykorzystanego kontekstu. [Ścieżka dostępu][access] · [Przygotowanie żądania OpenRouter][openrouter]

| Awaria | Zachowanie |
| --- | --- |
| **Silnik nie osiąga gotowości** | Przełączenie zatrzymuje się przed zatwierdzeniem wyboru. Przy niepewnym stanie pracy admission może zablokować operacje. Odzyskanie ma osobną akcję operatora. |
| **Brak połączenia z Pi lub odpowiedzi** | Status końcowy operacji pozostaje niepotwierdzony. Pi zachowuje lokalną kontrolę stanu i STOP. |
| **Brak oczekiwanego stanu w Home Assistancie** | Wspierane akcje Smart Life rozróżniają przyjęcie polecenia i późniejsze potwierdzenie stanu. |

Lokalna bramka kodu ma limit 15 minut, 4 GiB RAM i dwa rdzenie w WSL. To budżet procesu walidacji. Osobna próba DEV/Full zmierzyła przełączenia Ollama → multi_runtime w 52,28 s i powrót w 31,83 s. Zakres podanych czasów obejmuje przełączenie silnika na tym stanowisku. [Reguły zajętości i odzyskiwania runtime’u][admission]

## Decyzje i metryka

L1–L3 stosują projektowy podział inspirowany C4. Strzałki sekwencji przedstawiają komunikaty w kolejności wykonania. Diagramy odróżniają granice procesów, hostów i odpowiedzialności. [ADR-002 o narzędziach][adr2] · [ADR-003 o Chat 2.0][adr3] · [ADR-004 o Venomie i Studio][adr4]

Widoki struktury i stosu obejmują Venom bdd579e6. Sekwencja i granice zaufania były sprawdzone przy a37fb76d, Rider 41efc31 i Rider-Pi 435def7. Aktualne zależności pakietów oraz metoda pomiaru są w [suplemencie](suplement.md#zależności-po-refaktoryzacji).

[venom]: https://github.com/mpieniak01/Venom
[rider]: https://github.com/mpieniak01/Rider-Pi
[portfolio-refactor]: https://github.com/mpieniak01/Venom/pull/651
[modules]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/PL/MODULES_OPTIONAL_REGISTRY.md
[profiles]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/PL/STACK_PROFILES.md
[access]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/api/transport_access.py
[openrouter]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/services/openrouter_chat.py
[admission]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/RUNTIME_ADMISSION.md
[adr2]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/adr/ADR-002-skills-mcp-convergence.md
[adr3]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/PL/adr/ADR-003-chat-2-shell.md
[adr4]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/docs/PL/adr/ADR-004-studio-runtime-composition.md
