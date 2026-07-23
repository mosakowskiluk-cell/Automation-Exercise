1. ##### Opis projektu:



Projekt przedstawia proces testowania aplikacji internetowej Automation Exercise.



W ramach projektu:

* przeprowadzono analizę produktu
* skonstruowano plan testów
* określono wymagania funkcjonalne
* zdefiniowano techniki testowania
* stworzono przypadki testowe
* przeprowadzono testy API
* opisano znalezione defekty
* wykonano raport podsumowujący



Testowana aplikacja: https://automationexercise.com/

##### 

##### 2\. Cel projektu



Weryfikacja, czy aplikacja Automation Exercise działa poprawnie z perspektywy użytkownika końcowego



##### 3\. Zakres testów



* Rejestracja użytkownika
* proces logowania
* wyszukiwanie produktów
* wyszukiwanie szczegółów produktu
* filtracja produktów
* zarządzanie koszykiem
* proces składania zamówienia
* walidacja danych użytkownika
* działanie wybranych endpointów API

&#x20;

##### 4\. Wykorzystane techniki do testowania aplikacji

##### 

a) Czarnoskrzynkowe

* podział na klasy równoważności
* analiza warunków brzegowych
* tablica reguł



b) oparte na doświadczeniu

* zgadywania błędów
* testowanie eksploracyjne



##### 5\. Rodzaje przeprowadzonych testów



* testy funkcjonalne
* testy pozytywne
* testy negatywne
* testy dymne
* testy eksploracyjne
* testy API



##### 5\. Struktura repozytorium



Automation-Exercise/

|

|---API-testing/

|    |--- API\_Test\_Cases

|    |--- API\_Test\_Report

|---Bug-reports

|    |--- BUG-001

|    |--- BUG-002

|    |---...

|---Checklists

|    |--- Smoke-Test

|---Documentation

|    |--- plan-testow

|    |--- product-analysis-and-functional-map

|    |--- Wymagania\_Funkcjonalne

|---REPORT

|    |--- Sumaryczny\_Raport

|---Test-cases

|    |--- Cart

|    |--- AUTH

|    |--- Search

|    |--- Checkout

|---Test-data

|    |--- Test\_data

|---Test-design

|    |--- AUTH-Test-design

|    |--- Search-Test-design

|---Traceability

|    |--- Requirement\_Traceability\_Matrix





##### 6\. Narzędzia

* Postman
* GitHub
* Microsoft Excel
* Google Chrome DevTools





##### 7\. Uruchamianie testów API za pomocą Newmana



Testy API mogą zostać uruchomione z poziomu terminala przy użyciu narzędzia Newman.



Wymagania:

* Node.js,
* npm.



Po sklonowaniu repozytorium należy przejść do jego głównego katalogu i wykonać:



1. npm install

2\. npm run test:api   

3\. npm run test:api:report



Raport zostanie zapisany w lokalizacji:



API-testing/newman-reports/Newman\_Report.html



Newman uruchamia wyeksportowaną kolekcję Postmana, wykonuje request'y które zostały zapisane w Postmanie oraz przygotowuje raport widoczny w folderze "API-testing/newman-reports"





##### 7\. Autor

Łukasz Mosakowski



Projekt został przygotowany jako część portfolio na stanowisko Junior Manual QA Tester

