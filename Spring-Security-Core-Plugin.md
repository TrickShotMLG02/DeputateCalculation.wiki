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
Nun wird der folgende Code in die Domainklasse Role hinzugefügt
```
...

String toString() {
    authority
}
```

Nun erweitern wir die User-Domainklasse mit zwei Attributen für den Vornamen und den Nachnamen. Dafür werden in der User-Domainklasse die folgenden Attribute hinzugefügt:

```
    String surname
    String prename
```
**Wichtig hierbei ist, dass man kein Attribut mit der Bezeichnung `name` verwendet, da dies früher oder später zu grösseren Problemen führt.**

Nun fügen wir noch die beiden Attribute von oben zu den constraints hinzu. Dafür muss man folgende zeilen einfügen:
```
static constraints = {

    ...
    surname nullable: false
    prename nullable: false
}
```
Als nächstes erstellt man die Datei `src/main/groovy/Your/Package/Name/CustomUserDetails.groovy`
Diese sieht dann wie folgt aus:
```
import grails.plugin.springsecurity.userdetails.GrailsUser
import org.springframework.security.core.GrantedAuthority

class CustomUserDetails extends GrailsUser {

    final String surname
    final String prename

    CustomUserDetails(String username, String password, boolean enabled,
                      boolean accountNonExpired, boolean credentialsNonExpired,
                      boolean accountNonLocked,
                      Collection<GrantedAuthority> authorities,
                      long id, String surname, String prename) {
        super(username, password, enabled, accountNonExpired,
                credentialsNonExpired, accountNonLocked, authorities, id)

        this.surname = surname
        this.prename = prename
    }
}
```
