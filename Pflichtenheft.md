Pflichtenheft

Aufgabe: Der Bau einer Client-Server-Anwendung zur Autovermietung.

    1. Datenbank
Was soll die Datenbank abbilden?

    • Tabelle „Autos“ —> Primary Key (autoincrement ID)
        ◦ Attribute (Modell, Marke, Kraftstoffart, Leistung, Typ, Sitzplätze, Anzahl Türen)

    • Tabelle „Vermietung“ —> Primary Key (autoincrement ID)
        ◦ Anfangsdatum
        ◦ Enddatum
        ◦ Autos: PK Autos
        ◦ Kunde

    • Tabelle „Kunden“ —> Primary Key (autoincrement ID)
        ◦ Username und PW (Anmeldedaten)
        ◦ Inhalt: Welcher Kunde/User hat welches Auto für welchen Zeitraum geliehen?

    2. Server:
Web Protocoll —> Hausaufgabe für René (TPA)

    • Klassenstruktur
        ◦ Delivery Handler?
        ◦ Request Handler 
        ◦ SQL Socket

Asynchronität —> Hausaufgabe für Robin (TPA)

    3. Client
Grafische Oberfläche entwerfen —> Hausaufgabe Louis und Kilian
    • Pattern ModelViewController (MVC-Pattern)
    • Beispiel:
        ◦ Control Klasse – Zentrale Datenverwaltung
        ◦ Helferklasse unterstützt beim Malen des Bildschirms