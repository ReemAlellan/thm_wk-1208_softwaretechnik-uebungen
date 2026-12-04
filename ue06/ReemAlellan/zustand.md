```mermaid
stateDiagram-v2
[*] --> Angeboten
state Angeboten{
    [*] --> frei
    frei --> Gebucht : buchen
    Gebucht --> frei : Stornieren [\>= 2 Stunden vor Beginn]
    frei --> Gesperrt : Sperren
    Gesperrt --> frei : freigeben

}

Angeboten --> Abgesagt : Sprechstunde absagen
Abgesagt --> [*]
Angeboten --> Verfallen : Beginn erreicht (frei/ gesperrt)
Gebucht --> Wahrgenommen : Beginn erreicht
Verfallen --> [*]
Wahrgenommen --> [*]