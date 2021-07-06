# Daten speichern
Um Daten fest in der Datenbank zu speichern, muss die Datenbank in der ````Development-Umgebung```` angepasst werden. Dazu wird der Eintrag ````dbCreate: create```` und die ````url: ...```` in der Datei ````application.yml```` angepasst. Unsere Datenbank heisst nun ````devDB````.

## Erstellen der persistenten Datenbank
````groovy
environments:
    development:
        dataSource:
            dbCreate: create
            url: jdbc:h2:./devDb;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
    test:
        dataSource:
            dbCreate: update
            url: jdbc:h2:mem:testDb;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
````

## Einfügen von Daten
Die Webapp kann nun mit ````grails run-app```` gestartet werden.
Die Daten die nun eingetragen werden, bleiben in der Datenbank gespeichert.

## Umstellen der DB auf update
Damit die DB beim nächsten Start nicht neu erstellt wird, wird der Eintrag ````dbCreate: update```` erneut angepasst.
Die bestehende DB wird nun upgedatet. Falls die DB anpasst werden muss, müssen diese Schritte von Beginn an wiederholt werden.
````groovy
environments:
    development:
        dataSource:
            dbCreate: update
            url: jdbc:h2:./devDb;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
    test:
        dataSource:
            dbCreate: update
            url: jdbc:h2:mem:testDb;MVCC=TRUE;LOCK_TIMEOUT=10000;DB_CLOSE_ON_EXIT=FALSE
````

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