Bei den Aufnahmen gibt es zwei Ansichten, mit unterschiedlichen Sortier- und Filterfunktionen. In den Einstellungen kann voreingestellt werden, welche Ansicht standardmäßig aktiv sein soll.

## Gemeinsamkeiten

Vom VDR wird für eine Aufnahme u.a. nur der Dateiname inklusive Pfad geliefert. Beispielsweise *Serien\~Columbo\~Wein ist dicker als Blut*. Der letzte Teil wird hier als Titel interpretiert und so auch in den Listen angezeigt, die anderen Teile als Hierarchie für die Baumansicht verwendet.

Speziell genutzte Zeichen vom VDR wie das "@" oder "%" werden im Titel zwar angezeigt, aber bei der Sortierung nicht berücksichtigt.

**UPDR:** Setzt den Befehl zum neu Einlesen des Aufnahmeverzeichnisses ab.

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

<br>

|Icon|Beschreibung|
| --- | :-- |
|![](images/icon_updown.png)| Zum Verschieben der Aufnahme in ein anderes Verzeichnis. Kann auch zum Umbenennen benutzt werden.|
|![](images/icon_play.png)| Öffnet ein Popup-Menü zum Abspielen deer Aufname. Entweder direkt auf dem VDR oder lokal auf dem Gerät (streamdev-Plugin notwendig).|
|![](images/icon_trash.png)| Löscht die Aufnahme.| 

### Die Checkbox:
Zum Löschen mehrere Aufnahmen in einem Rutsch. (s. Sonderseite *Liste* unten)

## Baumansicht
Die Baumansicht zeigt die Aufnahmen so wie der VDR in einer Baumstruktur mit Ordnern und Videodateien. 

![](images/aufnahmen-baum.jpg)

1. Zeigt den Verzeichnisbaum an, in dem man sich gerade befindet. Ab dem ersten Unterverzeichnis  erscheint im Kopfbereich ein Icon (Pfeil nach oben), um wieder eine Ebene höher zu gelangen. Das Icon verschwindet beim Erreichen der höchsten Ebene (Wurzelverzeichnis).
2. Durch das Drücken auf einen Verzeichnisnamen gelangt man eine Ebene tiefer in das Verzeichnis hinein.
3. Ein Tippen auf den Dateinamen öffnet die Detailansicht der Aufnahme.

Die Sortierung in der Baumansicht wirkt sich nur auf die Videodateien aus. Die Verzeichnisse werden immer alphabetisch und aufsteigend sortiert.


## Listenansicht
Die Listenansicht zeigt alle Videodateien in einer einzigen Liste an. Sie ist besonders geeignet, um die neuesten Aufnahmen an erster Stelle zu zeigen oder nach Aufnahmen zu suchen.

![](images/aufnahmen-liste.jpg)

1. Ein Klick auf die Datumszeile wechselt zwischen zwei verschiedenen Gruppierungen. Zum einen werden die Aufnahmen nach Monaten organisiert, zum anderen erfolgt eine jährliche Einordnung.
2. Ein Tippen auf den Dateinamen öffnet die Detailansicht der Aufnahme.


## Fußzeile
Die Fußzeile besteht aus drei Seiten, die mit einem Wischen nach links bzw. rechts gewechselt werden können. 

Die erste Seite dient zur Sortierung nach Aufnahmedatum oder alphabetisch nach dem Titel. 

Auf der zweiten Seite kann die Suche mit einem Textfilter eingeschränkt werden. 

![](images/aufnahmen_footer2.jpg)

Für die Berücksichtigung der Schreibweise (groß/klein) aktiviert man das Kästchen **aa**. 

**Suche in Titel/Pfad:** Die Rückgabe vom VDR enthält nur den kompletten Pfad einer Aufnahme. **Suche in Titel** durchsucht nur den letzten Eintrag im Dateinamen, während bei **Suche in Pfad** sich die Suche über den kompletten Dateinamen erstreckt. Lautet der Pfad z.B. *Serien\~Columbo\~Wein ist dicker als Blut* und sucht man nach "Columbo" werden nur Einträge bei **Suche in Pfad** gefunden. 

Über die dritte Seite lassen sich die angezeigten Aufnahmen auf einmal markieren, anstatt sie einzeln anzutippen.

**Hinweis:** Alle hier getätigten Textfilterungen und Markierungen wirken sich auf beide Ansichten (Baum/Liste) aus. 

## Sonderseite *Liste*
Wählt man eine oder mehrere Aufnahmen über das Kontrollkästchen aus, wird im Fußbereich **Liste** anklickbar. Darüber lassen sich mehrere Aufnahmen in einem Rutsch löschen.

![](images/aufnahmen-delete.jpg)

Entfernt man das Häkchen, wird auch die dazugehörige Aufnahme aus der Liste entfernt. Nur die sichtbaren Dateien werden letztendlich gelöscht.