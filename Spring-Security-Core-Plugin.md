# Spring Security Core Plugin
Das Spring Security Plugin vereinfacht die Integration von Spring Security in Grails-Anwendungen. Das Plugin bietet sinnvolle Voreinstellungen mit vielen Konfigurationsmöglichkeiten zur Anpassung. Nahezu alles ist im Plugin und in Spring Security selbst, das ausgiebig von Schnittstellen Gebrauch macht, konfigurierbar oder austauschbar. [Mehr dazu](https://grails-plugins.github.io/grails-spring-security-core/latest/)

## Installation
Um das Plugin benutzen zu können muss man folgenden Eintrag in die `build.gradle` einfügen
```
dependencies {
    ...
    compile 'org.grails.plugins:spring-security-core:4.0.3'
    ...
}
```

## Einrichtung
Um die Domainklassen `User` und `Role` hinzuzufügen, über welche man sich später anmeldet, muss man `s2-quickstart` benutzen. Hier muss man nur noch `PACKAGE-NAME` durch den Namen des eigenen Packages ersetzen.
```
s2-quickstart PACKAGE-NAME User Role
```
Nach dem erfolgreichen Ausführen wurden die Domainklassen `User, Role` sowie deren Zuordnungstabelle `UserRole` erstellt.
