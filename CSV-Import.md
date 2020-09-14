# CSV-Import


1. Alte Fundplatz- und Befund-, Literaturspalten (z.B. 'Lfd. Nr.', 'Land', 'Fundort', 'Bundesland', 'Datierung allgemein', 'Datierung relativ', 'Datierung absolut', 'Befundart' 'Literatur') löschen!
2. Spalte 'fundplatz_id', 'befund_id' hinzufügen, nachschauen, welche ID der jeweilige Fundplatz hat und als Ganzzahl eintragen
3. Spalte 'Kochentyp' hinzufügen und ausfüllen. Spalten-Reihenfolge ist egal)
4. ggf. Spalte 'erfasser' hinzufügen und ausfüllen
5. Spaltennamen prüfen, ggf. ändern, z.B. Kn.Nr --> KnochenNr;
6. Tabellenzellen auf ungültige Eingaben prüfen, ggf. ersetzten, z.B.: 'n.a.', 'keine Angabe' --> NULL
7. Sonderzeichen entfernen wie '*' oder doppeltes Komma oder Punkt
8. Prüfen ob Umlaute richtig dargestellt werden! Ggf. in UTF-8 Zeichensatz umwandeln.
    Bekannte Bugs: Manchmal gibt es unsichtbare Zeichen am Anfang der Datei vor dem 1. Spaltennamen, dann erscheint die Fehlermeldung Spalte xy unbekannt obwohl diese vorhanden und bekannt ist (Zeichensatz ändern).