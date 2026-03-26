3. Materials and Methods

3.1. Research objects
3.2. Application architecture
3.3. Technologies and tools
3.4. Research scenarios
3.5. Research environment
3.6. Metrics
3.7. Experimental procedure


chce teraz zrobić rozdział "Materials and Methods" (Dobór metod badawczych) [3. Materials and Methods 3.1. Data objects//Co badamy? 3.2. //Czym badamy? 3.3. Research scenarios //Jak badamy? 3.4. Research stand //Na czym badamy? 3.5. Metrics]




3. Materials and Methods
3.1. Research objects (Obiekty badania)

👉 co porównujesz

aplikacja w Laravel
aplikacja w NestJS
opis funkcjonalny (REST API, moduły)
3.2. Application architecture

👉 jak są zbudowane systemy

REST API
warstwa ORM
brak SSR (jeśli tak robisz)
identyczna logika biznesowa
3.3. Technologies and tools

👉 czym badamy

Tu wpisujesz:

Docker
Nginx
PHP-FPM / Node.js
baza danych (np. MySQL/PostgreSQL)
Redis (jeśli używasz)
narzędzie testowe (np. JMeter / k6)
3.4. Research scenarios

👉 jak badamy

Najważniejsza sekcja 🔥

Np.:

scenariusz 1: prosty GET
scenariusz 2: CRUD
scenariusz 3: złożone zapytanie (JOINy)
scenariusz 4: cache vs brak cache
poziomy obciążenia:
10 / 100 / 500 / 1000 użytkowników
3.5. Research environment (Testbed)

👉 na czym badamy

CPU
RAM
OS
Docker config
lokalnie vs chmura

👉 bardzo ważne dla wiarygodności

3.6. Metrics

👉 co mierzysz

response time (avg, p95)
throughput (RPS)
CPU usage
RAM usage
error rate
3.7. Experimental procedure

👉 jak dokładnie wykonujesz testy

Np.:

czas trwania testu (np. 10 min)
warm-up
liczba powtórzeń
sposób zbierania danych

👉 to jest coś, czego CI BRAKUJE w Twoim szkicu

❌ 3. Co usunąć z Twojej wersji

Usuń:

❌ Participants
❌ Dataset (chyba że masz sztuczne dane → wtedy przenieść do scenariuszy)
⚠️ 4. Co było dobre u Ciebie (i zostaje)

Twoje:

Data objects → ✔ (to będzie 3.1)
Czym badamy → ✔ (3.3)
Jak badamy → ✔ (3.4)
Na czym badamy → ✔ (3.5)
Metrics → ✔ (3.6)

👉 czyli:
miałeś dobrą intuicję, tylko zły szablon

🧠 5. Bardzo ważna rada (często pomijana)

👉 ten rozdział NIE jest opisowy — on ma być:

precyzyjny
odtwarzalny
„inżynierski”

Czyli ktoś powinien móc:
👉 odtworzyć Twój eksperyment 1:1


3. Materials and Methods
3.1. Research objects

Przedmiotem badań są dwie funkcjonalnie równoważne aplikacje backendowe zaimplementowane w frameworkach Laravel (PHP) oraz NestJS (Node.js). Obie aplikacje realizują identyczną logikę biznesową w architekturze REST API i odpowiadają na te same żądania HTTP.

Aplikacje zostały zaprojektowane w taki sposób, aby:

zapewnić równoważność funkcjonalną,
wyeliminować wpływ różnic implementacyjnych na wyniki,
umożliwić bezpośrednie porównanie wydajności i skalowalności.

Zakres funkcjonalny obejmuje operacje typowe dla systemów biznesowych, w szczególności:

operacje CRUD na zasobach,
zapytania z relacjami (JOIN),
przetwarzanie danych wejściowych i serializację odpowiedzi JSON.
3.2. Application architecture

Obie aplikacje zostały zaimplementowane w architekturze REST API, bez warstwy renderowania po stronie serwera (SSR), w celu eliminacji wpływu frontendowej logiki prezentacji na wyniki pomiarów.

Architektura aplikacji obejmuje:

warstwę kontrolerów obsługujących żądania HTTP,
warstwę serwisów zawierających logikę biznesową,
warstwę dostępu do danych opartą na ORM,
komunikację z relacyjną bazą danych.

W przypadku Laravel wykorzystano ORM Eloquent, natomiast w NestJS zastosowano TypeORM.

Obie implementacje zostały zaprojektowane zgodnie z dobrymi praktykami danego ekosystemu, przy zachowaniu maksymalnej równoważności strukturalnej.

3.3. Technologies and tools

W badaniu wykorzystano następujące technologie i narzędzia:

Środowisko uruchomieniowe:
Laravel: PHP + PHP-FPM
NestJS: Node.js
Serwer HTTP:
Nginx (w obu przypadkach, w celu zapewnienia symetrycznego środowiska)
Konteneryzacja:
Docker (izolacja środowiska i powtarzalność eksperymentów)
Baza danych:
relacyjna baza danych (MySQL)
Warstwa cache (opcjonalnie, jeśli używasz):
Redis
Narzędzie do testów wydajnościowych:
Apache JMeter

Zastosowanie konteneryzacji umożliwia odtworzenie środowiska badawczego oraz minimalizuje wpływ czynników zewnętrznych.

3.4. Research scenarios

W celu kompleksowej oceny wydajności opracowano zestaw scenariuszy testowych odzwierciedlających typowe przypadki użycia aplikacji webowych:

Prosty odczyt danych (GET)
pobranie pojedynczego zasobu
brak relacji
Operacje CRUD
tworzenie, odczyt, aktualizacja i usuwanie danych
Złożone zapytania bazodanowe
operacje z wieloma relacjami (JOIN)
większe zestawy danych
Scenariusz obciążeniowy z cache (opcjonalnie)
porównanie wydajności z wykorzystaniem mechanizmu cache i bez niego

Dla każdego scenariusza przeprowadzono testy przy różnych poziomach obciążenia:

niskie obciążenie (np. 10–50 użytkowników),
średnie obciążenie (np. 100–500 użytkowników),
wysokie obciążenie (np. 1000+ użytkowników).
3.5. Research environment

Eksperymenty przeprowadzono w kontrolowanym środowisku sprzętowo-programowym.

Środowisko obejmuje:

system operacyjny: (uzupełnij, np. Linux Ubuntu XX.XX),
procesor: (np. 4 vCPU),
pamięć RAM: (np. 8–16 GB),
środowisko Docker (jednakowe dla obu aplikacji).

Wszystkie testy wykonywano na tej samej infrastrukturze, co zapewnia porównywalność wyników i eliminuje wpływ różnic sprzętowych.

3.6. Metrics

W celu oceny wydajności i skalowalności zastosowano następujące metryki:

Czas odpowiedzi (Response Time):
średni czas odpowiedzi (avg),
percentyle (np. p95, p99),
Przepustowość (Throughput):
liczba obsłużonych żądań na sekundę (RPS),
Zużycie zasobów:
wykorzystanie CPU,
wykorzystanie pamięci RAM,
Wskaźnik błędów:
procent nieudanych żądań (error rate).

Dobór metryk opiera się na standardowych praktykach testowania wydajności systemów webowych.

3.7. Experimental procedure

Każdy eksperyment przeprowadzono zgodnie z ustandaryzowaną procedurą:

Uruchomienie środowiska testowego w Dockerze.
Faza rozgrzewki (warm-up) w celu stabilizacji aplikacji.
Właściwy test obciążeniowy trwający określony czas (np. 5–10 minut).
Rejestracja metryk wydajnościowych.
Powtórzenie testu kilkukrotnie w celu eliminacji anomalii.
Obliczenie średnich wartości wyników.

Zastosowanie powtarzalnych scenariuszy oraz identycznych warunków testowych umożliwia uzyskanie wiarygodnych i porównywalnych wyników.


//

W obu konfiguracjach zastosowano serwer Nginx jako warstwę pośrednią (reverse proxy). W przypadku Laravel jest to wymóg architektoniczny – PHP-FPM nie obsługuje bezpośrednio protokołu HTTP i wymaga serwera WWW jako frontendu. Dla zachowania symetrii środowiska testowego tę samą konfigurację zastosowano po stronie NestJS. Ponieważ narzut Nginx jest identyczny w obu przypadkach, nie wpływa on na względne wyniki porównania frameworków.


Do implementacji warstwy dostępu do danych w aplikacji NestJS wybrano TypeORM – ORM najbliższy wzorcowi Active Record, jakim jest Eloquent w Laravelze. Dzięki temu porównanie obu frameworków na poziomie ORM jest najbardziej sprawiedliwe. TypeORM został skonfigurowany w trybie Active Record, co pozwala na bezpośrednie mapowanie encji na tabele analogicznie do Eloquent.