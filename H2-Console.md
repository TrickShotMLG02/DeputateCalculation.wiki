## Zugriff auf die DB mit der H2-Console
Innerhalb Grails gibt es für H2 Datenbanken die vorinstallierte H2-Console, um die DB zu prüfen, oder um Daten einzutragen.
Damit die Console verwendet werden kann, müssen die Development Tools geladen sein. In der Datei ````build.gradle````  muss folgender Eintrag stehen.

````groovy
grails
    developmentOnly("org.springframework.
    boot:spring-boot-devtools")
    //...
````

### Starten 
Aufgerufen wird die Console im Browser mit 

````url: http://localhost:8080/h2-console/````

### Anmelden
Die Anmeldedaten und die URL sind in der Datei ````Application.yml```` definiert.

````groovy
dataSource:
    pooled: true
    jmxExport: true
    driverClassName: org.h2.Driver
    username: sa
    password: ''

environments:
    development:
        dataSource:
            dbCreate: update
            url: jdbc:h2:./devDb;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
````