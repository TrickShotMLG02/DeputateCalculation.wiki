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
Als nächstes erstellt man die Datei `src/main/groovy/YourPackageName/CustomUserDetails.groovy`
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
Hat man dies erledigt, so erstellt man mit Hilfe des Befehls `create-service YourPackageName.CustomUserDetails` den dazugehörigen Service.
Der Inhalt wird durch die folgenden Zeilen ersetzt:
```
import grails.plugin.springsecurity.SpringSecurityUtils
import grails.plugin.springsecurity.userdetails.GrailsUserDetailsService
import grails.plugin.springsecurity.userdetails.NoStackUsernameNotFoundException
import grails.gorm.transactions.Transactional
import org.springframework.security.core.authority.SimpleGrantedAuthority
import org.springframework.security.core.userdetails.UserDetails
import org.springframework.security.core.userdetails.UsernameNotFoundException

class CustomUserDetailsService implements GrailsUserDetailsService {

    static final List NO_ROLES = [new SimpleGrantedAuthority(SpringSecurityUtils.NO_ROLE)]

    UserDetails loadUserByUsername(String username, boolean loadRoles)
            throws UsernameNotFoundException {
        return loadUserByUsername(username)
    }

    @Transactional(readOnly=true, noRollbackFor=[IllegalArgumentException, UsernameNotFoundException])
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {

        User user = User.findByUsername(username)
        if (!user) throw new NoStackUsernameNotFoundException()
        def roles = user.authorities

        def authorities = roles.collect {
            new SimpleGrantedAuthority(it.authority)
        }

        return new CustomUserDetails(user.username, user.password, user.enabled,
                !user.accountExpired, !user.passwordExpired,
                !user.accountLocked, authorities ?: NO_ROLES, user.id,
                user.surname, user.prename)
    }
}
```
Damit man den neu erstellten Service benutzen kann, muss dieser noch in der Datei `grails-app/conf/spring/resources.groovy` hinzugefügt werden.
```
beans = {
    ...
    userDetailsService(CustomUserDetailsService)
}
```

Damit man in der NavBar einen Reiter Account hat, unter dem man sich anmelden bzw. abmelden kann muss man die Datei `grails-app/views/layout/main.gsp` verändern. Dafür sucht man die folgende Stelle im Code
```
<nav class="navbar navbar-expand-lg navbar-dark navbar-static-top" role="navigation">
    
    ...

    <div class="collapse navbar-collapse" aria-expanded="false" style="height: 0.8px;" id="navbarContent">
        
    ...

    </div>
</nav>
```
und ersetzt den Teil
```
    <div class="collapse navbar-collapse" aria-expanded="false" style="height: 0.8px;" id="navbarContent">
        
    ...

    </div>
```
durch
```
    <div class="collapse navbar-collapse" aria-expanded="false" style="height: 0.8px;" id="navbarContent">
        <ul class="nav navbar-nav ml-auto">
            <g:pageProperty name="page.nav"/>
            <li class="nav-item dropdown">
                <a class="nav-link dropdown-toggle" href="#" id="navbardropAccount" data-toggle="dropdown">
                    Account
                </a>
                <div class="dropdown-menu navbar-dark">
                    <sec:ifLoggedIn>
                        <a><sec:loggedInUserInfo field='prename'/> <sec:loggedInUserInfo field='surname'/></a>
                        <a href="/logoff">Logout</a>
                    </sec:ifLoggedIn>

                    <sec:ifNotLoggedIn>
                        <g:link controller='login' action='auth'>Login</g:link>
                    </sec:ifNotLoggedIn>
                </div>
            </li>
        </ul>
    </div>
```