Bei den Aufnahmen gibt es zwei Ansichten, mit unterschiedlichen Sortier- und Filterfunktionen. In den Einstellungen kann voreingestellt werden, welche Ansicht standardmäßig aktiv sein soll.
## Gemeinsamkeiten
Für beide Ansichten gelten die gleichen Smbole und Farben für die einzelnen Aufnahmen.

| Icon | Beschreibung |
| --- | :--- |
| ![](images/videofile-new.png) | Jede Aufnahme wird mit diesem Icon gekennzeichnet. Verzeichnisse in der Baumansicht sind ohne Icon.|
| ![](images/videofile-cut.png) | Die Schere zeigt eine geschnittene Aufnahme an. Im Dateinamen durch ein %-Zeichen gekennzeichnet. |

 Die beiden Icons können unterschiedlich eingefärbt sein:
| Farbe | Bedeutung |
| --- | :-- |
| ![](images/weiss.png) | Die Aufnahme wurde schon einmal abgespielt. |
| ![](images/accent.png) | Die Aufnahme wurde vom VDR als neu eingestuft. |
| ![](images/instant.png) | Es handelt sich um eine Sofortaufnahme. Im Dateinamen durch ein @-Zeichen erkennbar. |
| ![](images/error.png) | Die Aufnahme enthält mindestens einen Fehler. Nur sichtbar, wenn in der Kopfzeile *Fehler anzeigen* angekreuzt wurde. Die Anzahl der Fehler zeigt die Detailansicht.

**UPDR:** Setzt den Befehl zum neu Einlesen des Aufnahmeverezeichnisses ab.

|Icon|Beschreibung|
| --- | :-- |
|![](images/icon_updown.png)| Zum Verschieben der Aufnahme in ein anderes Verzeichnis. Kann auch zum Umbenennen benutzt werden.|
|![](images/icon_play.png)| Öffnet ein Popup-Menü zum Abspielen deer Aufname. Entweder direkt auf dem VDR oder lokal auf dem Gerät (streamdev-Plugin notwendig).|
|![](images/icon_trash.png)| Löscht die Aufnahme.| 
#### Die Checkbox:
Zum Löschen mehrere Aufnahmen in einem Rutsch. s. [Sonderseite Liste unten](##Sonderseite)

### Baumansicht
Die Baumansicht zeigt die Aufnahmen so wie der VDR in einer Baumstruktur mit Ordnern und Videodateien. 

![](images/aufnahmen-baum.jpg)

1. Zeigt den Verzeichnisbaum an, in dem man sich gerade befindet. Ab dem ersten Unterverzeichnis  erscheint im Kopfbereich ein Icon (Pfeil nach oben), um wieder eine Ebene höher zu gelangen. Das Icon verschwindet beim Erreichen der höchsten Ebene (Wurzelverzeichnis).
2. Durch das drücken auf einen Verzeichnisnamen gelangt man eine Ebene tiefer in das Verzeichnis hinein.
3. Ein Tippen auf den Dateinamen öffnet die Detailansicht der Aufnahme.

Die Sortierung in der Baumansicht wirkt sich nur auf die Videodateien aus. Die Verzeichnisse werden immer alphabetisch und aufsteigend sortiert.


### Listenansicht
Die Listenansicht zeigt alle Videodateien in einer einzigen Liste an. Sie ist besonders geeignet, um die neuesten Aufnahmen an erster Stelle zu zeigen.

![](images/aufnahmen-liste.jpg)

1. Ein Klick auf die Datumszeile wechselt zwischen zwei verschiedenen Gruppierungen. Zum einen werden die Aufnahmen nach Monaten organisiert, zum anderen erfolgt eine jährliche Einordnung.
2. Ein Tippen auf den Dateinamen öffnet die Detailansicht der Aufnahme.

#### Kopfzeile
Insbesondere bei automatisierten Aufnahmen über Suchtimer werden oft nicht ordentliche Dateinamen angelegt, wie im Bild am zweiten Eintrag zu sehen ist. Hier steht dann meist nur das Aufnahmedatum. Das Icon mit dem Ordnersymbol blendet eine zusätzliche Zeile ein, die das übergeordnete Verzeichnis anzeigt. Also im Prinzip vom Dateinamen der vorletzte Eintrag. So lassen sich solche Aufnahmen schneller besser einordnen. In der Baumansicht fehlt dieses Icon verständlicherweise.

#### Fußzeile
Die Liste kann nach Aufnahmedatum oder alphabetisch nach dem Titel sortiert werden, auch in umgekehrter Reihenfolge und mit Berücksichtigung der Schreibweise. 
Daneben existiert im Fußbereich noch eine zweite Seite mit einem Textfilter. 

![](images/aufnahmen_footer2.jpg)

Er sucht entweder im Titel als auch im Untertitel (*Suche in Titel*) oder im gesamten Dateipfad (*Suche in Pfad*). Für die Berücksichtigung der Schreibweise (groß/klein) aktiviert man das Kästchen **aa**. 


## Sonderseite *Liste*
Wählt man eine oder mehrere Aufnahmen über das Kontrolkästchen aus, wird im Fußbereich **Liste** anklickbar. Darüber lassen sich mehrere Aufnahmen in einem Rutsch löschen.

![](images/aufnahmen-delete.jpg)

Entfernt man das Häkchen, wird auch die dazugehörige Aufnahme aus der Liste entfernt. Nur die sichtbaren Dateien werden letztendlich gelöscht.