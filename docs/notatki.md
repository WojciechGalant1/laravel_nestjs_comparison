H1 – Wydajność przy niskim obciążeniu

NestJS i Laravel osiągają porównywalne czasy odpowiedzi przy niskim obciążeniu (do 50 równoległych użytkowników) dla prostych operacji odczytu z bazy danych.

Uzasadnienie: Przy niskim obciążeniu narzut modelu procesowego PHP-FPM jest pomijalny, a różnice architektoniczne między frameworkami nie wpływają istotnie na czas obsługi pojedynczego żądania. Potwierdza to badanie Zima i Barszcz (2024), gdzie różnice między Express.js i NestJS przy pojedynczym użytkowniku były rzędu milisekund.

H2 – Wydajność przy wysokim obciążeniu

NestJS osiąga wyższą przepustowość i niższe czasy odpowiedzi niż Laravel przy wysokim obciążeniu (powyżej 200 równoległych użytkowników) dla endpointów intensywnie korzystających z operacji I/O.

Uzasadnienie: Model zdarzeniowy Node.js z nieblokującym I/O powinien przewyższać synchroniczny model PHP-FPM przy dużej liczbie równoległych połączeń, co potwierdzają badania Lei et al. (2014), Odeniran et al. (2023) oraz Krishna. Jednocześnie wyniki Siahaan i Wijaya (2024) wskazują na przeciwną tendencję przy operacjach GET na dużym zbiorze danych, co czyni tę hipotezę empirycznie weryfikowalną.

H3 – Skalowalność pozioma

NestJS wykazuje lepszą skalowalność poziomą niż Laravel, mierzoną przyrostem przepustowości przy zwiększaniu liczby instancji z jednej do trzech.

Uzasadnienie: Bezstanowa architektura NestJS i natywna obsługa klastrowania Node.js sprzyja skalowaniu poziomemu. Laravel wymaga dodatkowej konfiguracji (Redis, współdzielone sesje) do efektywnego skalowania, co może wprowadzać dodatkowy narzut.

H4 – Komunikacja czasu rzeczywistego

NestJS z Socket.io obsługuje większą liczbę równoległych połączeń WebSocket przy niższym zużyciu zasobów niż Laravel z Reverb.

Uzasadnienie: Model zdarzeniowy Node.js jest z natury lepiej przystosowany do utrzymywania długotrwałych połączeń WebSocket niż model procesowy PHP-FPM. Potwierdza to architektura opisana przez Lundar i Grønli, gdzie Node.js zużywał ponad dwukrotnie mniej CPU przy obsłudze połączeń WebSocket niż serwer wątkowy.

H5 – Narzut ORM

Narzut warstwy ORM (Eloquent w Laravel, TypeORM w NestJS) jest porównywalny dla prostych operacji CRUD, natomiast przy złożonych zapytaniach z wieloma JOIN-ami Eloquent wykazuje wyższy narzut niż TypeORM.

Uzasadnienie: Halimi wykazał, że Eloquent jest nawet 10× wolniejszy od Raw SQL przy zapytaniach z 3-4 JOIN-ami. Zhadko-Bazilevych (2025) wskazał, że TypeORM generuje bardziej złożone zapytania dla JOIN-ów, ale utrzymuje stabilny profil wydajnościowy. Bezpośrednie porównanie obu ORM w jednakowych warunkach nie zostało dotychczas przeprowadzone.

/////
scenariusz 1: prosty GET
scenariusz 2: CRUD
scenariusz 3: złożone zapytanie (JOINy)
scenariusz 4: cache vs brak cache
poziomy obciążenia:
10 / 100 / 500 / 1000 użytkowników