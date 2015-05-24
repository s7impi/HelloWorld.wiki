Aby urochomic server mySQL wpchodzimy do katalogu `bin` po czym wywolujemy komende
`mysqld --console`

`--console` pozwalazobaczyc dodatkowe informacje o serverze

aby server mySQL zamknąć wpisujemy
`myslqadmin -u root -p shutdown`


Poniższe polecenie uruchamia połączenie z bazą danych wykorzystywaną w projekcie:  
`mysql -u root -p pikdb`  
  
Wymagane jest wprowadzenie hasła:  
`Enter password: 12pik34`  
  
Przydatne polecenia:  
`SHOW TABLES;` - _wyświetla zawartość bazy danych_  
`DESCRIBE table;` - _wyświetla informacje o polach tabeli_ **table**  
`source script.sql` - _wykonuje skrypt_ **script.sql**  
`exit` - _kończy połączenie z bazą danych_