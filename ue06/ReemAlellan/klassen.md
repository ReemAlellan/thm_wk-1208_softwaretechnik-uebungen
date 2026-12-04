# Klassendiagramm (Beschreibung 3)

```mermaid
classDiagram
    class Person {
        +kennung
        +name
    }

    class Lehrende {
        +titel
    }

    class Studierende {
        +studiengang
    }

    class Sekretariat {
        +bezeichnung
        +raum
    }

    class Sprechstunde {
        +datum
        +beginn
        +ende
        +ort
    }

    class Zeitfenster {
    }

    class Buchung {
        +zeitpunkt
        +anliegen
    }

    Person <|-- Lehrende
    Person <|-- Studierende

    Sekretariat "0..1" -- "0..*" Lehrende : betreut
    Lehrende "1" -- "0..*" Sprechstunde : bietet an
    Sprechstunde "1" *-- "1..*" Zeitfenster : besteht aus
    Zeitfenster "1" -- "0..1" Buchung : hat
    Studierende "1" -- "0..*" Buchung : bucht
```
