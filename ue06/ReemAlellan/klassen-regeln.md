# Klassendiagramm nach meinen Regeln (Beschreibung 3)

Die fachlichen Datentypen stehen vor dem Attributnamen, der passende
technische Datentyp folgt in eckigen Klammern. Geerbte Attribute stehen nur
in der Oberklasse `Person`.

```mermaid
classDiagram
    class Person {
        +kennung: Kennung [string]
        +name: Name [string]
    }

    class Lehrende {
        +titel: Titel [string]
    }

    class Studierende {
        +studiengang: Studiengang [string]
    }

    class Sekretariat {
        +bezeichnung: Bezeichnung [string]
        +raum: Raum [string]
    }

    class Sprechstunde {
        +datum: Datum [date]
        +beginn: Uhrzeit [time]
        +ende: Uhrzeit [time]
        +ort: Raum [string]
    }

    class Zeitfenster {
    }

    class Buchung {
        +zeitpunkt: Zeitpunkt [datetime]
        +anliegen: Anliegen [string]
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Sekretariat "0..1" -- "1..*" Lehrende : betreut
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
```
