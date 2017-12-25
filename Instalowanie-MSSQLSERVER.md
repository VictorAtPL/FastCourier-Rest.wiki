# Instalowanie SQL Server i tworzenie bd
1. https://www.microsoft.com/pl-pl/sql-server/sql-server-editions-express
2. W SQL Server Installation Center wybrać _New SQL Server Standalone..._
3. Zapamiętać jak nazwaliśmy instancję podczas instalacji (domyślnie: SQLEXPRESS)
4. Ustawić hasło dla sa jako: Mocnehaslo123 (Mixed Mode w Authentication Mode w Database Engine Configuration)
5. Podczas instalacji metoda prawie że popielniczka na enter
6. Po zainstalowaniu wejść w Powershell. Wydać polecenie `sqlcmd -S localhost\SQLExpress`
7. Wpisać `SELECT name from sys.databases` i `go`. Jak wyświetli się tabela z bazami, tzn. że baza została poprawnie zainstalowana
8. Utworzyć bazę wydając polecenia `CREATE DATABASE FastCourier` i `go`. Sprawdzic poprawnosc utworzenia bd wykonując polecenia z kroku 7.
9. Włączyć obsługę TCP/IP w SQL Server w/g instrukcji [tej](https://docs.microsoft.com/en-us/sql/database-engine/configure-windows/configure-a-server-to-listen-on-a-specific-tcp-port#SSMSProcedure). W zakładce IP Addresses w IPAll w port wpisać 1433
10. Zrestartować usługę SQL Server

# Uruchamianie FastCourier-Rest
1. Odpal IntelliJ i projekt
2. Zrób GIT Fetch i przejdź na gałąź dev
3. Zrób pull
4. Odpal okno Maven (View -> Tool windows)
5. W plugins -> spring-boot odpal spring-boot:run

# Testowanie czy FastCourier-Rest działa poprawnie
1. Jezeli spring odpalił się bez błędów odpal WebStorm
2. Odpal aplikacje w narzędzi NPM (npm start)
3. Wejdz na strone apliakcji
4. Sprobuj sie zalogowac uzytkownikiem admin / pass. Sukces? Dziala! Brak sukcesu? Wal do Piotra P.