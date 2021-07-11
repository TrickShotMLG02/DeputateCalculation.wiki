# Daten speichern
Um Daten fest in der Datenbank zu speichern, muss die Datenbank in der ````Development-Umgebung```` angepasst werden. Dazu wird der Eintrag ````dbCreate: update```` und die ````url: ...```` in der Datei ````application.yml```` angepasst. Unsere Datenbank heisst nun ````devDB````. Durch den Eintrag ````dbCreate: update```` wird eine neue Datenbankdatei erstellt, falls noch keine vorhanden ist. Ansonsten wird sie nur mit den neuen Datensätzen aktualisiert.

## Erstellen der persistenten Datenbank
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

## Einfügen von Daten
Die Webapp kann nun mit ````grails run-app```` gestartet werden.
Die Daten die nun eingetragen werden, bleiben in der Datenbank gespeichert.

## Umstellen der DB auf update
Damit die DB beim nächsten Start nicht neu erstellt wird, wird der Eintrag ````dbCreate: update```` erneut angepasst.
Die bestehende DB wird nun upgedatet. Falls die DB anpasst werden muss, müssen diese Schritte von Beginn an wiederholt werden.