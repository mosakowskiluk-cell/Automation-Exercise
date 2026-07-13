1\. Opis produktu

Automation Exercise to publiczna aplikacja umożliwiająca praktyczne testowanie aplikacji internetowej. Aplikacja pozwala użytkownikom:

* &#x20;wyszukiwanie produktów,
* &#x20;wyszukiwanie produktów po filtrach,
* &#x20;rejestracje nowych użytkowników,
* &#x20;logowanie istniejących użytkowników,
* &#x20;zarządzanie produktami i komplementowanie zamówień



Aplikacja dostarcza również możliwość przetestowania REST API.



2\. Cel produktu



Głównym celem produktu jest umożliwienie kupującemu:



1. Znalezienie produktu
2. Wyświetlenie szczegółowych informacji o produkcie
3. Dodanie produktu do koszyka
4. Utworzenie albo dostęp do swojego konta
5. Dostarczenie informacji o szczegółach przesyłki
6. Komplementowanie zamówienia i proces płatności
7. Otrzymanie potwierdzenia o przesyłce





3\. Role użytkowników

Testowane role:

* Gość
* Zarejestrowany użytkownik
* API client



3.1 

Gość może:

* Przeglądać stronę i produkty
* Znajdować produkty
* Przeglądać detale o produkcie
* Dodawać i usuwać produkty z koszyka
* Rozpocząć rozliczenie
* Stworzyć nowego użytkownika
* Zalogować się na istniejącego użytkownika
* Zasubskrybować Newsletter



3.2

Zarejestrowany użytkownik posiada możliwości Gościa +:

* Podczas swojej sesji jest uwierzytelniony
* może złożyć zamówienie
* Jego dane które podał podczas rejestracji są zapamiętane przy rozliczeniu koszyka
* może się wylogować
* może usunąć swoje konto



3.3 

API client

* pobieranie produktów
* wyszukiwanie produktów
* tworzenie konta
* weryfikacja danych logowania
* pobieranie szczegółów konta
* aktualizacja konta
* usuwanie konta



4\. Mapa funkcjonalna



4.1 Strona główna 

* Pasek nawigacyjny
* Główne produkty
* Rekomendowane produkty
* Opcja filtrowana po "Kategoriach"
* Opcja filtrowania po "Brands"
* Pasek do Subskrypcji



4.2 Konto użytkownika

* Rejestracja
* Logowanie
* Status autentyfikacji 
* Wylogowanie
* usunięcie konta



4.3 Katalog produktu

* Wyszukanie produktu po nazwie
* Wszystkie produkty
* Filtrowanie po "Kategorii"
* Filtrowanie po "Brands"
* Możliwość zobaczenia szczegółów produktu
* Możliwość dodania do koszyka



4.4 Koszyk

* Podgląd wszystkich dodanych produktów wraz ze szczegółami
* Możliwość dodania wielu produktów
* Ustawienie ilości zamówionych produktów
* Możliwość usunięcia produktu
* Obliczenie sumy do zapłaty za każdy produkt
* Zachowanie zawartości koszyka



4.5 Kontakt

* Formularz kontaktowy
* Możliwość załączenia załącznika
* Możliwość Zasubskrybowania 
* Przycisk potwierdzenia wysłania wiadomości



4.6 REST API

* Produkty
* Brands
* Szukanie produktu
* weryfikacja logowania
* Zarządzanie kontem



5\. Szczegółowa funkcjonalność



5.1 Pasek nawigacyjny i strona główna



Funkcje:

* otworzenie strony głównej
* Wyświetlenie loga i paska nawigacji
* Pasek nawigacji składa się z:

&#x20;  - Home

&#x20;  - Products

&#x20;  - Card

&#x20;  - Siqnup / Login

&#x20;  - Test cases 

&#x20;  - API Testing

&#x20;  - Video Tutorials

&#x20;  - Contact us

* Wyświetlenie "Features products"
* Wyświetlenie "Recommendet products"
* Dodanie produktu do koszyka
* Możliwość otworzenia szczegółów produktu
* Opcja filtracji po "Kategoriach"
* Opcja filtracji po "Brands"
* Opcja zasubskrybowania 



Punkty do weryfikacji:

* Weryfikacja poprawności otwierania stron z paska nawigacji
* Karty produktów wyświetlają odpowiednie informacje
* Stopka jest widoczna na każdej podstronie
* Linki nie przekierowują do stron z błędem



5.2 Rejestracja



Funkcje:



Formularz tworzenia nowego konta

* Wprowadź nazwę
* Wprowadź email adress
* Wybierz płeć
* Ustaw hasło
* Wybierz datę urodzin
* Opcja zasubskrybowania newslettera
* Opcja dostawania specjalnych ofert od partnerów
* Wprowadź pierwsze imię
* Wprowadź nazwisko
* Możliwość wpisania firmy
* Wprowadź adress
* Wybierz kraj
* wybierz rejon
* wpisz miasto
* Wpisz kod pocztowy
* Wpisz numer telefonu
* Przycisk "Stwórz konto"



Punkty do weryfikacji:



* Sprawdzenie wymaganych pól 
* sprawdzenie formatu Email
* Sprawdzenie czy email istnieje
* Sprawdzenie zasad hasła
* Sprawdzenie znaków pustych i specjalnych
* Sprawdzenie wprowadzonych danych po zarejestrowaniu użytkownika
* Sprawdzenie danych przy tworzeniu zamówienia



5.3 Logowanie i sesja zalogowana



Funkcje:



* Funkcja logowania: 

&#x20;- Podanie email adress

&#x20;- Podanie hasła

* Wyświetlenie informacji o zalogowanym użytkowniku
* Wylogowanie 
* Odrzucenie błędnych danych logowania



Punkty do weryfikacji:

* Poprawne logowanie - dostęp do konta
* Odrzucenie niepoprawnych danych logowania
* Poprawna obsługa pustych pól
* Aktywna sesja podczas przechodzenia między stronami
* Wylogowanie kończy sesje
* Nie można zalogować się na konto usunięte



5.4 Usuwanie konta



Funkcje: 

* &#x20;Usunięcie zalogowanego użytkownika
* Wyświetlenie potwierdzenia 
* Powrót do aplikacji po potwierdzeniu 



Punkty do weryfikacji:

* Tylko zalogowany użytkownik jest usuwany
* Próba zalogowania do usuniętego użytkownika
* Komunikat potwierdzający jest wyświetlony
* Sesja użytkownika jest usunięta 



5.5 Products



Funkcje:

* Wyświetlenie wszystkich produktów
* Wyświetlenie nazw
* Wyświetlenie zdjęć produktów
* Wyświetlenie ceny
* Przycisk do wyświetlenia detalu o produkcie 
* Możliwość wyszukania produktu po nazwie
* Filtrowanie po kategoriach
* Filtrowanie po "Brands"



Punkty do weryfikacji:

* Listy produktów wyświetlają się poprawnie
* Szczegóły produktów pasują do produktu
* Filtracja po kategorii działa poprawnie
* Filtracja po "Brands" działa poprawnie
* Znajdowanie po nazwie działa poprawnie
* Sprawdzenie pustego wyszukiwania - czy obsługa jest poprawna?
* Sprawdzenie znaków pustych i specjalnych w wyszukiwarce



5.6 Detale produktu



Funkcje:

* Wyświetl nazwe produktu
* Wyświetl kategorie
* Wyświetl cene
* wyświetl dostępność
* Wyświetl stan produktu
* Wyświetl Brand
* Wybór ilości produktu
* Możliwość dodania do koszyka
* Możliwość dodania opinii o produkcie



Punkty do weryfikacji:

* Informacje o produkcie są kompletne
* Ilość przyjmuje poprawne dane ( zero, nienumeryczne, ujemne wartości są odrzucane)
* Wybrana ilość jest poprawnie wysyłana do koszyka



5.7 Szukanie produktu



Funkcje:



* Podanie frazy do szukania
* Potwierdzenie prośby o szukanie
* Wyświetlenie produktów pasujących do frazy
* Dodanie produktu do koszyka



Punkty do weryfikacji:

* Wyszukanie dokładniej nazwy
* Wyszukanie poprawnej części nazwy
* Wybranie kategorii i próba wyszukania po nazwie
* Wybranie "Brands" i próba wyszukania po nazwie
* Sprawdzenie znaczenia dużych i małych liter
* Sprawdzenie ze spacją na początku i na końcu
* Puste sprawdzenie 
* Sprawdzenie znaków specjalnych 
* Sprawdzenie nieistniejącego produktu



5.8 Kategorie i Brands



Funkcje: 



* Wybranie podkategorii
* Wyświetlenie produktów z podkategorii
* Wybranie brandu
* Wyświetlenie produktów z danego brandu



Punkty do weryfikacji:



* Poprawne wyświetlenie produktów do wybranej podkategorii lub brandu
* Poprawne przejście z filtru kategoria na filtr Brand





5.9 Koszyk



Funkcje:



* Dodane produktu ze strony głównej
* dodanie produkty z listy produktów
* Dodanie wielu produktów
* Wyświetlenie nazwy, ilości sztuk, zdjęcia i ceny
* usunięcie produktu z koszyka
* kontynuowanie zakupów
* dokonanie płatności



Punkty do weryfikacji:



* Poprawnie dodany produkt 
* Opcja "ilość" jest poprawnie obsługiwana
* Cena jest zależna od ceny produktu i ilości produktu
* Usunięcie jednego produktu nie ma wpływu na inne 
* Zachowanie koszyka jest analizowane przed i po zalogowaniu



5.10 Rozliczenie



Funkcje: 



* Funkcja dostępna z koszyka
* Gość jest przekierowany do stworzenia konta
* Rejestracja podczas rozliczenia
* Logowanie podczas rozliczenia
* Wyświetl adres dostawy
* Wyświetl adres rozliczenowy 
* Wyświetl podsumowanie
* dodaj komentarz do zamównia
* Przejdź do płatności



Punkty do weryfikacji:



* Pusty koszyk nie da się kupić
* Gość musi utworzyć konto
* Dane z rejestracji są przepisywane do formularza dostawy
* Koszt i ilość odpowiada koszykowi
* użytkownik nie może ominąć ustalonych kroków 



5.11 Płatność



Funkcjonalność:

* Wprowadź numer karty
* Wprowadź CVC
* Wprowadź właściciela karty
* Wprowadź miesiąc i rok końca karty
* Potwierdź płatność
* Wyśwetl komunikat o sukcesie uwierzytelnienia katy
* Pobranie faktury 



Punkty weryfikacji:



* Wymagane pola są poprawne
* Czy informacje o danych z karty są poprawnie obsługiwane
* Walidacja pola numer karty
* Walidacja CVC
* Walidacja daty
* Brak duplikowania zamówienia
* Potwierdzenie po podaniu wszystkich potrzebnych danych
* Poprawność danych na fakturze





5.12 Wysłanie wiadomości



Funkcje:

* Podanie nazwy
* Podanie emailu
* Podanie tematu
* Wpisanie wiadomości
* Załączenie pliku
* zaakceptowanie formularza
* Wyświetlenie informacji o pomyślnym wysłaniu wiadomości



Punkty weryfikacji: 

* Walidacja wymaganych punktów
* Poprawny format email
* Sprawdzenie długości inputów
* Sprawdzenie specjalnych znaków
* Sprawdzenie jakie formaty plików można załączyć
* Sprawdzenie wielkości załączonych plików
* Potwierdzenie powodzenia jest wyświetlone po przesłaniu



5.13 Newsletter



Funkcje:

* Wprowadź email
* Wyślij formularz subskrypcji
* Wyświetl potwierdzenie subskrypcji 



Punkty weryfikacji:

* Walidacja email
* Sprawdzenie niepoprawnych formatów email
* Sprawdzenie czy użytkownik już nie subskrybuje 
* Sprawdzenie spacji na początku i na końcu
* Sprawdzenie feedback dla użytkownika



5.14 Opinia produktu



Funkcje:



* Wprowadź nazwę osoby która pisze komentarz
* Wprowadź email osoby która pisze komentarz
* Dodanie komentarza
* Potwierdzenia wisłania
* wyświetlenie potwierdzenia dopiero po wysłaniu



Punkty do weryfikacji:



* Sprawdzenie czy istnieje taka osoba
* Sprawdzenie formatu email 
* Co się stanie jak wysłany zostanie pusty komentarz
* Sprawdzenie białych znaków
* Maksymalna ilość znaków w komentarzu
* Sprawdzenie wiadomości potwierdzenia 



5.16 REST API



Funkcje:



Operacje na produkcie 



* Pobranie wszystkich produktów
* Wyszukanie produktu



Operacje na Brand

* pobranie wszystkich Brands



Operacje Identyfikacji



* Weryfikacja logowania prawidłowych danych
* Odrzucenie niepoprawnych danych



Operacje na koncie użytkownika

* Utworzenie konta
* Aktualizacja konta
* usunięcie konta 



Punkty weryfikacji:

* Kody stanu HTTP
* Kody odpowiedzi
* Parametry wymagane
* Brakujące parametry
* Puste wartości parametrów
* Nieobsługiwane metody HTTP
* Zduplikowana rejestracja konta
* Operacje na nieistniejących kontach
* Spójność danych między API a interfejsem użytkownika 
* Czas odpowiedzi





7.Główne ścieżki użytkownika



Journey 1: Nowy klient komplementuje zamówienie



1. Przeglądanie albo szukanie produktu
2. Otworzenie detalu produktu
3. Dodanie produktu do koszyka
4. Otworzenie koszyka
5. Proces zakupu
6. Utworzenie nowego konta
7. Powrót do koszyka
8. Proces zakupu
9. Weryfikacja adresu
10. Podsumowanie zakupu
11. Wprowadzenie danych do płatności
12. Potwierdzenie płatności
13. Wyświetlenie potwierdzenia zamówienia



Journey 2: Użytkownik który posiada konto

1. Logowanie

2\. Przeglądanie produktów

3\. Dodanie produktu do koszyka

4\. Otworzenie koszyka

5\. Proces zakupu 

6\. Weryfikacja adresu i zamówienia

7\. Wprowadzenie danych do płatności

8\. Wyświetlenie potwierdzenia zamówienia



Journey 3: Weryfikacja zapisu koszyka przed logowaniem

1. Dodanie produktu do koszyka
2. Otworzenie koszyka
3. Proces zakupowy
4. Zalogowanie się do aplikacji
5. Powrót do koszyka
6. Zweryfikowanie zamówienia
7. Wprowadzenie danych płatności
8. Wyświetlenie potwierdzenia zamówienia



Journey 4: Sprawdzenie wyszukiwania



1. Wyszukanie produktu
2. Otworzenie opisu detalu produktu 
3. Dodanie do koszyka 



Journey 5: Zalogowanie się i usunięcie konta



1. Zalogowanie się 
2. Sprawdzenie statusu zalogowania
3. Usunięcie konta
4. Weryfikacja usunięcia konta



Journey 6: Weryfikacja zarządzania konta przez API



1. Weryfikacja loginu
2. Otrzymanie szczegółów o użytkowniku
3. Update użytkownika
4. Otrzymanie updatu o zmianach
5. Usunięcie konta
6. Sprawdzenie czy konto istnieje





8\. Założenia produktu



* Email identyfikuje użytkownika
* Tylko poprawny email i hasło tworzy uwierzytelniającą sesje
* Niepoprawne dane powinny być odrzucane
* Cena w koszyku jest równa cenie produktu pomnożonej przez ilość produktów
* Nie da się złożyć zamówienia pustego
* Niezalogowany użytkownik tworzący zamówienie, po zalogowaniu powinien widzieć swój koszyk który został utworzony bez logowania
* Dane dotyczące dostawy i rozliczenia powinny być takie same jak użytkownik podał podczas rejestracji, chyba że chce inaczej
* Pole płatności powinny być wypełnione przed potwierdzeniem zamówienia
* Usunięcie konta uniemożliwia przyszłe logowania
* Nieosługiwane metody API powinny zwracać odpowiedni błąd
* Operacje API nie powinny ujawniać haseł ani danych wrażliwych
* Niepoprawne wprowadzone dane powinny generować błędy i stosowne komunikaty





9\. Sugestia podzielenia modułów

&#x09;        

AUTH - rejestracja, login, logout, usunięcie konta

NAV - Pasek nawigacyjny 

CAT - Kategorie, Brands

SEARCH - Wyszukiwarka produktu

CART - Koszyk

CHECKOUT - Podsumowanie zamówienia

PAYMENT - Zapłata i potwierdzenie zapłaty

CONTACT - Kontakt

SUB - Newsletter subskrybcja 

PI-PRODUCT - Produkt, Brands API

API-ACCOUNT -Rejestracja, login, logout, usunięcie konta  API 















