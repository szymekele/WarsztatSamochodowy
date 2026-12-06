# Warsztat Samochodowy (WarsztatDB)

Desktopowy system wspomagający ewidencję i zarządzanie procesem serwisowym warsztatu samochodowego, zrealizowany w technologii C# .NET Framework (Windows Forms) z lokalną bazą Microsoft SQL Server Express LocalDB (`WarsztatDB.mdf`).

## Spis treści

* [Informacje ogólne](#informacje-ogólne)

* [Cel i zakres funkcjonalny](#cel-i-zakres-funkcjonalny)

* [Architektura i baza danych](#architektura-i-baza-danych)

* [Mechanizmy bezpieczeństwa](#mechanizmy-bezpieczeństwa)

* [Struktura repozytorium](#struktura-repozytorium)

* [Kompilacja i uruchomienie](#kompilacja-i-uruchomienie)

* [Instrukcja obsługi](#instrukcja-obsługi)

* [Diagnostyka i rozwiązywanie problemów](#diagnostyka-i-rozwiązywanie-problemów)

## Informacje ogólne

* **Nazwa projektu**: Warsztat Samochodowy (WarsztatDB)

* **Autor**: Szymon Elendt

* **Platforma docelowa**: .NET Framework 4.8 / Windows Forms (Windows 10 / Windows 11 64-bit)

* **Język programowania**: C# 7.3

* **Baza danych**: Microsoft SQL Server Express LocalDB (`(LocalDB)\MSSQLLocalDB`)

* **Licencja**: MIT

## Cel i zakres funkcjonalny

Celem aplikacji jest zastąpienie tradycyjnej dokumentacji papierowej i arkuszy kalkulacyjnych scentralizowanym narzędziem desktopowym, zapewniającym ewidencję pojazdów, kalkulację kosztów napraw oraz kontrolę uprawnień pracowników.

### Główne moduły

* **Panel nawigacyjny (`mainForm`)**: Podsumowanie kluczowych wskaźników warsztatu (liczba aut w bazie, auta w trakcie naprawy, auta gotowe do odbioru, łączna wartość zleceń) oraz lista ostatnich wpisów.

* **Moduł warsztatowy (`repairsManagementForm`)**: Obsługa cyklu naprawy, przypisywanie mechaników, automatyczna kalkulacja kosztów (robocizna + części) oraz notatki techniczne.

* **Rejestr pojazdów (`carForm`, `addCarForm`, `editStatusForm`)**: Wyszukiwanie na bieżąco (live search), filtrowanie według etapu prac, zmiana statusu oraz eksport listy do pliku CSV (UTF-8 z BOM).

* **Panel administratora (`adminUsersForm`)**: Zarządzanie kontami użytkowników, nadawanie ról (`Klient`, `Pracownik`, `Administrator`), resetowanie haseł oraz zabezpieczenie przed usunięciem własnego konta.

* **Profil użytkownika (`userDataForm`, `loginForm`, `registerForm`)**: Rejestracja, logowanie oraz edycja danych kontaktowych (e-mail, telefon, adres).

## Architektura i baza danych

System opiera się na architekturze warstwowej Windows Forms z bezpośrednią komunikacją ADO.NET:

* **Warstwa prezentacji (UI)**: Formularze okienkowe z optymalizacją płynności renderowania (`ControlHelper.EnableDoubleBuffering`) oraz dynamicznym układem nawigacji (`AppBranding`).

* **Warstwa logiki i bezpieczeństwa**: Klasy pomocnicze `SecurityHelper` (rate limiting, RBAC), `PasswordHelper` (sól kryptograficzna, SHA-256, `SlowEquals`) oraz singleton sesji `UserSession`.

* **Warstwa dostępu do danych (DAL)**: Klasa `DbHelper` zarządzająca połączeniami `SqlConnection` do pliku `WarsztatDB.mdf` oraz weryfikacją indeksów.

### Struktura tabel (`WarsztatDB.mdf`)

* **`Uzytkownicy`** (`Id`, `Login`, `PasswordHash`, `Imie`, `Nazwisko`, `Rola`, `Email`, `Telefon`, `Adres`, `DataRejestracji`) — konta klientów, mechaników i administratorów.

* **`Samochody`** (`Id`, `KlientId`, `PracownikId`, `Marka`, `Model`, `RokProdukcji`, `NrRejestracyjny`, `VIN`, `OpisUszkodzen`, `Uwagi`, `DataPrzyjecia`, `DataWydania`, `Status`, `KosztRobocizny`, `KosztCzesci`, `KosztNaprawy`) — ewidencja pojazdów i zleceń serwisowych powiązana relacjami z klientem oraz mechanikiem.

## Mechanizmy bezpieczeństwa

* **Ochrona przed atakami Brute-Force**: Po 5 nieudanych próbach logowania na ten sam login konto jest blokowane na 180 sekund przez `SecurityHelper`.

* **Kryptograficzne haszowanie haseł**: Hasła zapisywane są w formacie `SALT:HASH` z losową solą (`RNGCryptoServiceProvider`) i skrótem SHA-256, weryfikowanym w stałym czasie (`SlowEquals`).

* **Ochrona przed SQL Injection**: Wszystkie zapytania do bazy danych wykorzystują parametryzowane obiekty `SqlCommand.Parameters`.

* **Kontrola dostępu (RBAC)**: Dostęp do widoków administracyjnych i warsztatowych jest weryfikowany na podstawie roli w aktywnej sesji (`UserSession.Rola`).

## Struktura repozytorium

```
WarsztatSamochodowy/
├── WarsztatSamochodowy.sln         # Plik rozwiązania Visual Studio
├── WarsztatSamochodowy.csproj      # Plik projektu C# Windows Forms
├── App.config                      # Konfiguracja połączenia z bazą danych
├── Program.cs                      # Punkt wejścia aplikacji
├── DbHelper.cs                     # Obsługa połączeń SQL i optymalizacja bazy
├── PasswordHelper.cs               # Generowanie soli i weryfikacja hashy SHA-256
├── SecurityHelper.cs               # Limitowanie prób logowania i kontrola ról (RBAC)
├── UserSession.cs                  # Kontekst zalogowanego użytkownika
├── ControlHelper.cs                # Optymalizacja podwójnego buforowania kontrolek
├── AppBranding.cs                  # Konfiguracja wizualna i zasoby interfejsu
├── loginForm.cs / registerForm.cs  # Logowanie i rejestracja konta
├── mainForm.cs                     # Główny dashboard i nawigacja
├── carForm.cs / addCarForm.cs      # Rejestr pojazdów i dodawanie nowych aut
├── editStatusForm.cs               # Edycja statusu zlecenia
├── repairsManagementForm.cs        # Zarządzanie naprawami i kalkulacja kosztów
├── adminUsersForm.cs               # Panel administracyjny użytkowników
├── userDataForm.cs                 # Edycja danych profilu użytkownika
├── WarsztatDB.mdf                  # Lokalna baza danych MS SQL Server LocalDB
├── WarsztatDB_log.ldf              # Dziennik transakcji bazy danych
├── WarsztatDB_schema.sql           # Skrypt inicjalizujący strukturę i dane bazy
├── WarsztatDBDS.xsd                # Schemat typowanego zestawu danych
└── Resources/                      # Zasoby graficzne aplikacji

```

## Kompilacja i uruchomienie

### Wymagania wstępne

* System **Windows 10** lub **Windows 11** (64-bit, ok. 50 MB wolnego miejsca)

* **Visual Studio 2019 / 2022** z pakietem *.NET desktop development*

* **Microsoft SQL Server Express LocalDB** (`(LocalDB)\MSSQLLocalDB`)

### Kroki uruchomienia

1. Sklonuj repozytorium:

   ```
   git clone https://github.com/szymekele/WarsztatSamochodowy.git
   
   ```

2. Otwórz plik rozwiązania `WarsztatSamochodowy.sln` w programie **Visual Studio**.

3. W razie potrzeby uruchom instancję LocalDB w terminalu:

   ```
   sqllocaldb start MSSQLLocalDB
   
   ```

4. Zbuduj projekt skrótem `Ctrl + Shift + B` i uruchom aplikację klawiszem `F5`.

## Instrukcja obsługi

### Domyślne konta demonstracyjne

| Rola | Login | Hasło | Zakres dostępu | 
| ----- | ----- | ----- | ----- | 
| **Administrator** | `admin` | `admin123` | Pełny dostęp: Panel Admina, Naprawy, Pojazdy, Eksport CSV | 
| **Pracownik** | `mechanik` | `mechanik123` | Obsługa zleceń w module Naprawy, kalkulacja kosztów, Pojazdy | 
| **Klient** | *Konto własne* | *Hasło własne* | Podgląd własnych pojazdów, zgłaszanie nowego auta, edycja profilu | 

### Podstawowe operacje

1. **Zgłoszenie pojazdu**: Po zalogowaniu kliknij **+ Nowe auto**, uzupełnij dane pojazdu (marka, model, rocznik, nr rejestracyjny, VIN, opis usterki) i zapisz formularz.

2. **Obsługa naprawy (Pracownik / Admin)**: W module **Naprawy** wybierz zlecenie, zmień jego status, przypisz mechanika oraz wpisz koszt robocizny i części — koszt całkowity przeliczy się automatycznie.

3. **Zarządzanie użytkownikami (Admin)**: W module **Panel Admina** zaznacz wybranego użytkownika, aby zmienić jego rolę lub wygenerować nowe hasło (kopiowane automatycznie do schowka).

4. **Eksport raportu**: W widoku **Pojazdy** kliknij **Eksportuj CSV**, aby zapisać aktualną listę pojazdów do pliku arkusza kalkulacyjnego.

## Diagnostyka i rozwiązywanie problemów

| Objaw / Komunikat | Możliwa przyczyna | Rozwiązanie | 
| ----- | ----- | ----- | 
| Błąd połączenia z bazą danych przy starcie | Zatrzymana usługa `MSSQLLocalDB` | Uruchom w wierszu poleceń: `sqllocaldb start MSSQLLocalDB`. | 
| Blokada logowania na 180 sekund | Przekroczono limit 5 nieudanych prób logowania | Odczekaj 3 minuty lub zresetuj hasło z poziomu konta administratora. | 
| Błąd kompilacji MSB3821 dla plików `.resx` | Pliki zablokowane po pobraniu archiwum ZIP | W folderze projektu wykonaj w PowerShell: `dir -Recurse | Unblock-File`. | 
| Konieczność przywrócenia domyślnych danych bazy | Zmodyfikowane lub uszkodzone dane testowe | Uruchom skrypt `WarsztatDB_schema.sql` w *SQL Server Object Explorer*. | 
