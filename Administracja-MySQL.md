1. Aby urochomic server mySQL wpchodzimy do katalogu `bin` 
po czym wywolujemy komende
`mysqld --console`.    `--console` pozwalazobaczyc dodatkowe informacje o serverze

2.  aby server mySQL zamknąć wpisujemy
`myslqadmin -u root -p shutdown`


3.  Poniższe polecenie uruchamia połączenie z 
bazą danych wykorzystywaną w projekcie:  
`mysql -u root -p pikdb`  
Wymagane jest wprowadzenie hasła:  
`Enter password: 12pik34`
(Jeżeli odpalamy to lokalnie standardowe hasło to `root`)

4.  Jeżeli chcemy ręcznie utworzyć naszą bazę wykomujemy punkt 3. i wpisujemy komende:
`CREATE DATABASE pikdb;`
co utworzy nasza baze, po czym dodajemy:
`USE pikdb` 
co wybierze (select / focus) nam tę bazę do pracy
następnie wpisyjmeny:
`script <ścieżka do skryptu>\pikdb.sql`
co utworzy nam tabele w bazie.

  
Przydatne polecenia:  
`SHOW TABLES;` - _wyświetla zawartość bazy danych_  
`DESCRIBE table;` - _wyświetla informacje o polach tabeli_ **table**  
`source script.sql` - _wykonuje skrypt_ **script.sql**  
`exit` - _kończy połączenie z bazą danych_


###Nowy skrypt: pikdbnew.sql

Narazie widze ze nie da sie tego ladnie zaladowac ze skryptu przez konsole
polecam ladowac przez IntelliJ lub MySQL Workbench, wstawie info jak wybadam co i jak.