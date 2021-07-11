# Domainklassen
Eine Domainklasse repräsentiert das Kernmodell der Grails-Anwendung und wird in Datenbanktabellen wiedergespiegelt. Die Tabellen heissen gleich, wie die Domainklassen und enthalten die selben Attribute.

Eine Domainklasse sieht wie folgt aus
```
class TabellenName{


    //Attribute

    String name


    //Constraints

    static constraints = {
        name blank: false, unique: true
    }


    //Methoden

    String toString()
    {
        return "${id} ${name}"
    }

}
```