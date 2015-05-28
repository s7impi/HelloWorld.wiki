### Ustawienie glassfisha w intellij - tworzenie nowej konfiguracji.
1. Run->Edit Configurations...
2. Add new configuration (+ -> glassfish -> local).
3. W zakładce Server ustawiamy tylko lokalizację folderu glassfisha.
4. W zakładce Deployment dodajemy pik.war (+ -> artifact).

### Ustawienie bazy

Zgodne z wiki opisujace jak obsługiwać bazę

### Ustawienie bazy danych w glassfishu (mysql)
1. Można użyć domyślnej bazy danych, wtedy musimy ją uruchomić. W glassfish4/bin uruchamiamy asadmin i w nim podajemy komendę start-database.
2. Mysql: http://dev.mysql.com/doc/connector-j/en/connector-j-usagenotes-glassfish-config.html
W persistence.xml trzeba dodać jta-data-source (jeżeli nadawaliście te same nazwy co w przykładzie, będzie to:
<jta-data-source>jdbc/MySQLDataSource</jta-data-source>).

### Ustawienie logowania
Aby działało logowanie należy ustawić jdbcRealm w panelu administracyjnym glassfisha. //do dokończenia