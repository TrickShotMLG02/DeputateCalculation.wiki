# 1:1-Beziehung

Um eine 1:1-Beziehung realisieren zu können benötigt man `belongsTo` und `hasOne`.

Das folgende Beispiel soll dies veranschaulichen:
```
Einem Studenten ist genau ein Datensatz mit seinen Kontaktdaten zugeordnet. 
```
```
class Kontaktdaten {

    static belongsTo = [student: Student]

    ...
}
```
```
class Student {

    static hasOne = [kontaktdaten: Kontaktdaten]

    ...
}
```
Der Aufbau von den Beziehungen ist immer gleich. Zuerst kommt das Schlüsselwort `static`. Daraufhin folgt die eigentliche Beziehung (belongsTo/hasMany/hasOne) und in den eckigen Klammern steht zuerst der Name des "Attributs" und hinter dem Doppelpunkt der Name der Domainclass.



# 1:n-Beziehung

Um eine 1:n-Beziehung realisieren zu können benötigt man `belongsTo` und `hasMany`.
Man muss immer darauf achten, dass in der Klasse, der eine andere beliebig oft zugeordnet werden kann, `hasMany` und in der anderen `belongsTo` steht.

Das folgende Beispiel soll dies noch einmal veranschaulichen:
```
Ein Kind kann nur eine leibliche Mutter haben, eine Mutter kann aber mehrere leibliche Kinder haben.
```
```
class Kind {

    static belongsTo = [mutter: Mutter]

    ...
}
```
```
class Mutter {

    static hasMany = [kinder: Kind]

    ...
}
```



# n:m-Beziehung

Um eine m:n-Beziehung realisieren zu können benötigt man `hasMany`.

Auch hier soll das unten stehende Beispiel zur Veranschaulichung dienen:

```
Ein Kunde kann mehrere Produkte bestellen, und ein Produkt kann von mehreren Kunden bestellt worden sein.
```
```
class Kunde {

    static hasMany = [produkte: Produkt]

    ...
}
```
```
class Produkt {

    static hasMany = [kunden: Kunde]

    ...
}
```
