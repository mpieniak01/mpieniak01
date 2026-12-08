# Venom i Rider-Pi — suplement inżynierski

[Przegląd architektury](README.md) prowadzi przez platformę, moduły i urządzenie. Suplement opisuje wykonanie poleceń, połączenia, zależności kodu oraz tekstową rozmowę Direct jako studium jednej funkcji.

[Pobierz suplement w PDF](https://github.com/mpieniak01/mpieniak01/releases/download/venom-portfolio-pl-2026-12-08-v3/venom-suplement-inzynierski.pdf)

## Panel i granice systemu

| Obszar panelu | Przykład pracy |
| --- | --- |
| **Akademia** | Konfiguracja pojedynczego treningu, w tym parametrów LoRA. |
| **Inspektor** | Analiza przebiegu żądania i jego śladu. |
| **Przepływy** | Podgląd ustawień domeny decyzji i intencji. |

Rdzeń udostępnia API i orkiestrację, a włączone moduły dostarczają funkcje domenowe. Pi lokalnie obsługuje wykonanie sprzętowe. Sesje, materiały, pamięć i próbki mają właścicieli po stronie hosta lub modułu. Adapter inferencji ustala, które używane dane trafiają do wybranego silnika lub dostawcy. [Granice systemu na planszy](media/granice-systemu.png) · [Granice zaufania](README.md#zaufanie-i-odporność)

## Trzy ścieżki wykonania

![Komenda modułu, Direct i zadanie przez orkiestrator](media/sciezki-wykonania.png)

1. **Komenda do modułu.** Dopasowany dostawca może obsłużyć żądanie przed inferencją. Uprawnienia i wynik sprawdza właściwa ścieżka modułu. Przy sterowaniu fizycznym przyjęcie polecenia i odczyt stanu mają różne znaczenie.
2. **Direct.** FastAPI uruchamia obsługę rozmowy, dobiera lokalną odpowiedź lub model i zwraca strumień SSE. Jeśli tura jest powiązana z sesją, stosuje się kontrakt zapisu historii.
3. **Zadanie.** API przyjmuje zadanie i zwraca identyfikator. Orkiestrator ustala intencję i kontekst, stosuje politykę i może przekazać zadanie agentowi albo dostawcy modułu.

[Router Direct][direct] · [Router zadań][tasks] · [Kontrakt dostawców rozmowy][providers]

## Zależności po refaktoryzacji

Analiza AST po PR #651 obejmuje jawne importy Python w rdzeniu na a37fb76d. Graf pięciu pakietów zawiera 17 kierunkowych relacji i 411 unikalnych par plików. Macierz rozbija API na podgrupy i dodaje inne warstwy. Wiersz importuje kolumnę, a przekątna pomija importy wewnątrz grupy. [Wybrane importy](media/pakiety.png) · [Graf pięciu pakietów](media/graf-ast.png)

![Aktualna macierz DSM jawnych importów rdzenia](media/dsm-ast.png)

| Granica | Przed, bdd579e6 | Po, a37fb76d |
| --- | ---: | ---: |
| memory → api | 1 | 0 |
| utils.llm_runtime → services | 2 | 0 |
| services → api.schemas.llm_simple | 34 | 9 |
| api.schemas.llm_simple → services.verified_web | 1 | 0 |

Porównanie korzysta z tej samej metody AST dla obu rewizji. Pełny graf AST obejmuje również importy odroczone i typowanie. W obu rewizjach pokazuje osiem grup z cyklami, a projekcja importów modułowych pokazuje zero. SonarQube Cloud dostarcza osobny pomiar 414 krawędzi w pięciu pakietach na rewizji bazowej. [Bazowa DSM Sonara](media/dsm-sonar-baza.png) · [Kontrakty architektury][contracts] · [PR #651][pr]

## Transport, integracje i dane

[Mapa połączeń całego Venoma](media/mapa-zaleznosci.png) obejmuje frontend, backend, magazyny danych, kolejki, silniki i Pi. Lokalna kolejka orkiestratora działa w API. Redis/ARQ występuje w osobnej ścieżce Hive.

| Połączenie | Kontrakt |
| --- | --- |
| **Przeglądarka → wejście → Next.js lub FastAPI** | Proxy rozdziela ścieżki panelu, API i WebSocket. Odpowiedź rozmowy wraca jako SSE, a zdarzenia i głos mają własne kanały. |
| **API → inferencja** | Lokalny adapter może korzystać z kompatybilnego API OpenAI lub natywnego Ollama. Zewnętrzni dostawcy mają własne adresy i polityki. Vast.ai służy wybranym przepływom zdalnego GPU. |
| **Studio Normal → pamięć → model** | Przy aktywnej funkcji notatek Studio wyszukuje pasujące fragmenty w LanceDB i rozszerza kontekst przed wywołaniem lokalnego modelu. |
| **Rider i Smart Life → urządzenia i usługi** | Rider korzysta z API Pi, Smart Life z Home Assistanta oraz źródła pogody. Wykonanie i potwierdzony stan należą do właściwego wykonawcy. |

[Diagram transportu](media/transport.png) · [Mapa integracji](media/integracje.png) · [Proxy wejściowe][proxy] · [Przygotowanie Studio Normal][studio]

## Mobilny Venom i synchronizacja aktywności

Mobilny Czat 2.0 i Pilot używają wspólnego Webu Venoma jako PWA działającej online. Prywatne proxy LAN kończy TLS i zachowuje Host oraz Origin. Rdzeń dopasowuje origin do konfiguracji hosta i portu po zweryfikowaniu wejścia proxy. Smart Life korzysta z tego samego kontraktu dla poleceń i odczytu aktywności.

Life Dashboard wysyła dane do osobnego odbiornika HTTPS. Podpis HMAC uwierzytelnia wysyłkę, a aplikacja telefonu osobno ufa certyfikatowi odbiornika. Pilot odczytuje bazę aktywności i pokazuje oddzielnie czas pomiaru, synchronizacji z telefonu i odczytu panelu.

![Dwie ścieżki HTTPS. Panel korzysta z prywatnego proxy i wspólnego Webu. Life Dashboard przekazuje podpisane dane do osobnego odbiornika.](media/venom-mobile-https.svg)

Odbiór wdrożenia potwierdził HTTP 200 dla manifestu, Czatu 2.0, Pilota i odczytu aktywności. Obcy origin zwrócił 403. Odbiornik zwrócił 204 dla podpisanego sygnału testowego i 401 przy braku podpisu.

[Źródło PlantUML](media/venom-mobile-https.puml) · [ADR-005](https://github.com/mpieniak01/Venom/blob/1d7227e1d945fcfe1e14c78e9ff53392b541eddb/docs/PL/adr/ADR-005-mobile-pwa-https.md) · [Smart Life #14](https://github.com/mpieniak01/venom-module-smart-life/pull/14)

## Studium jednej funkcji — Direct

![Logiczne ścieżki rozmowy Direct z lokalną obsługą i inferencją](media/direct-hld.png)

Panel wywołuje tekstowy endpoint Direct, a FastAPI waliduje żądanie. Usługa rozmowy próbuje dopasować dostawcę modułu i obsłużyć znane przypadki lokalnie, zanim użyje modelu. Rejestr sprawdza deklarację obsługi Direct i dopasowanie, a Core przekazuje dostawcy strukturalny kontekst tury wraz z informacją o uprawnieniach. [Widok komponentów](media/direct-komponenty.png) · [Kontrakt typów](media/direct-kontrakt.png)

Dla zwykłej tury tekstowej z sesją i Ollamą obserwator strumienia zbiera odpowiedź. Przed przekazaniem zakończenia SSE zapisuje parę wiadomości przez SessionStore. Identyfikator żądania chroni przed ponownym zapisaniem tej samej tury w historii. Przerwanie i błąd mają osobne ścieżki, w tym prawidłowe zgłoszenie problemu z zapisem. [Sekwencja szczegółowa LLD](media/direct-lld.png) · [Historia Direct][history] · [SessionStore][sessions]

Widoki transportu i HLD/LLD pochodzą z przeglądu bdd579e6 z 5 grudnia 2026. Widoki komponentów i typów Direct oraz bieżąca analiza zależności są oznaczone a37fb76d. Diagramy typów przedstawiają uproszczony kontrakt strukturalny sprawdzany w wykonaniu.

[direct]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/api/routes/llm_simple.py
[tasks]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/api/routes/tasks.py
[providers]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/services/conversation_providers.py
[contracts]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/config/architecture/contracts.yaml
[pr]: https://github.com/mpieniak01/Venom/pull/651
[proxy]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/web-next/scripts/transport-proxy.mjs
[studio]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/services/studio_normal_chat.py
[history]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/services/chat_history.py
[sessions]: https://github.com/mpieniak01/Venom/blob/a37fb76dddd1729de372dedd388128c7cc9f6f5a/venom_core/services/session_store.py
