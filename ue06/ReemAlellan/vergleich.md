# Von Hand und mit dem Agenten — Terminplaner für die THM

<!-- Aufgaben 1 bis 4 des Übungsblatts und „Vor der nächsten Vorlesung“.
     Ersetzen Sie jedes „…“ durch Ihre Angabe und fügen Sie so viele
     Zeilen hinzu, wie Sie benötigen. Löschen Sie die Kommentare, sobald
     Sie fertig sind. -->

## Aufgabe 1 — Use-Case-Diagramm

- Im Diagramm des Agenten fehlt der Use-Case "Benachrichtigungen". In der Beschreibung  steht dass beim Absagen alle Gebuchten und beim Stornieren die Lerhperson benachrichtigt werden.in meiner Skizze ist er mit <<include>> von "Sprechstunden absagen" und "Buchung stornieren" aus drin. 

**Meine Korrektur in `usecase.puml`:** Ich habe "Benachrichtigungen" in usecase.puml ergänzt, weil sie eine wichtige Funktion im Terminplaner sind  und nicht fehlen dürfen. 



## Aufgabe 2 — Aktivitätsdiagramm
- Der Agent hat die Fragen direkt in die Raute geschreiben. Diese sollten aber außerhalb der Rauten durch Bedingungen in eckigen Klammern stehen.
- Der Agent hat die Verzweigung grundsätzlich richtig eingefügt. Die Fragen in den Rauten habe ich entfernt und die Bedingung stattdessen in eckige Klammern an die Pfeile geschrieben.

**Die Änderung um die Warteliste:** Der Agent hat sich genau an den Auftrag gehalten und keine unnötige Dinge am restlichen Ablauf verändert. Die neue Verzweigung für die Warteliste ist korrekt eingefügt: Sobald ein Zeitfenster vergeben ist, wird gefragt ob man die Warteliste möhte. Nimmt man an, wird man eingetragen und der weg endet in einem Endknoten.

## Aufgabe 3 — Klassendiagramm

<!-- Schritte 4 und 7: Zahl der Verstöße je Art, ohne und mit Ihren
     Regeln. -->

| Verstoß | ohne Regeln | mit Regeln |
|---|---|---|
| künstliche Schlüssel | 0 verstöße | bleibt gleich |
| technische statt fachlicher Datentypen | 14 verstöße (kein Datentypen) | … |
| Erfundenes (Attribute, Klassen, Operationen) | 0 verstöße | bleibt  gleich |
| fehlende oder abweichende Multiplizitäten | 10 verstöße (an alle 5 Assoziationen)| … |
| Assoziation statt Komposition | 1 verstoß (zwischen Sprechstunde und Zeitfenster)  | … |

**Was die Regeln behoben haben und was nicht:** …

### Meine Regeln für Datenmodelle

- **Nur das abbilden, was im Text steht:** Nimm ausschließlich Klassen, Attribute und Beziehungen, die auch wirklich in der Beschreibung vorkommen. Erfinde keine eigenen `id`-Schlüssel oder Extra-Funktionen.
- **Echte Datentypen nutzen:** Verwende fachliche Datentypen (wie `Kennung`, `Uhrzeit`, `Datum`, `Raum`). Ergänze zusäzlich die passenden technischer Datentypen ( wie`string`, `int`) – und lass die Datentypen nicht komplett weg.
- **Saubere Vererbung:** Nutze den Generalisierungspfeil für Eltern- und Kindklassen und schreibe geerbte Attribute (wie Kennung oder Name) nicht noch einmal doppelt in die Unterklassen.
- **Multiplizitäten lückenlos eintragen:** Schreibe an beide Enden jeder Linie die genauen Zahlen und Sterne aus dem Text (z. B. `1`, `0..1`, `1..*`, `*`).
- **Komposition richtig setzen:** Verwende eine Komposition (ausgefüllte Raute), wenn ein Teil fest zu einem Ganzen gehört und beim Löschen des Ganzen ebenfalls gelöscht wird.

## Aufgabe 4 — Zustandsdiagramm

<!-- Schritt 5: jede Abweichung, welche der Agent gemeldet hat, mit Ihrem
     Urteil (berechtigt / nicht berechtigt) und einem Satz Begründung. -->

| Abweichung laut Agent | Urteil | Begründung |
|---|---|---|
| … | … | … |

## Ein System, vier Sichten

<!-- Vor der nächsten Vorlesung. -->

### Was kommt mehrfach vor?

| Element | Use-Case | Aktivität | Klassen | Zustand |
|---|---|---|---|---|
| … | … | … | … | … |

<!-- Je Zelle: unter welchem Namen und in welcher Form das Element dort
     vorkommt (Akteur, Use-Case, Aktion, Klasse, Zustand …), oder „—“. -->

### Wo passt es nicht zusammen?

- …

### Aus „Zeitfenster“ wird „Termin“

**Stellen:** … in … Dateien
