Die Timerliste unterscheidet sich in einem wichtigen Punkt von den anderen Programmbereichen: Sie wird lediglich beim Programmstart einmal abgerufen. Vom VDR gelöschte Timer sind weiterhin in der Liste abgedimmt sichtbar und werden nicht automatisch gelöscht. Über den Button **Aktualisieren** im Fußbereich holt man sich die aktuelle Timerliste. Bitte auch die Warnung am Ende des Artikels beachten.

![](images/timer.jpg)



1. Über die Kanalnummer wird das EPG des Kanals angezeigt.
2. Ein Klick auf den Timertitel zeigt die ausführliche Beschreibung an.


### Hinweis zu den Titeln

Der VDR liefert lediglich den vollen Dateinamen für die Aufnahme. Einen passenden EPG-Eintrag zum Timer lässt sich nicht so einfach abfragen. Es wird angenommen das zwischen Beginn und Ende der Aufnahmezeit das passende Ereignis liegt. Vorlauf- und Nachlaufzeiten werden dabei berücksichtigt. Insbesondere bei sehr kurzen Aufnahmen oder bei Sendungsverschiebungen passiert es sehr oft, daß der ermittelte EPG-Eintrag nicht mit dem Timer übereinstimmt. 


|Icon|Beschreibung|
| --- | :-- |
|![](images/icon_timer_manual_inactive.png)|Ein manuell angelegter inaktiver Timer. Entweder ein einmaliger oder wiederholender Timer, wie sie der VDR zur Verfügung stellt.
|![](images/icon_timer_manual_active.png)|Ein aktiver, manuell angelegter Timer.|
|![](images/icon_searchtimer_inactive.png)|Ein von einer Suche automatisch angelegter inaktiver Timer. Solche Suchtimer werden über das Plugin *epgearch* zur Verfügung gestellt und werden über den Programmteil Suchtimer verwaltet.|
|![](images/icon_searchtimer_active.png)|Ein aktiver Timer vom Plugin *epgsearch* erzeugt.|
|![](images/icon_edit.png)|Timer bearbeiten|
|![](images/icon_trash.png)|Timer löschen|

**Hinweis**: Die Timericons schalten den jeweiligen Status sofort um. So wird ein aktiver Timer sofort deaktiviert und umgekehrt.

![](images/icon_warning.png)  
**Was bedeutet das gelbe Dreieck?**

Diese Prüfung lässt sich in den Einstellungen ändern und ist standardmäßig ausgeschaltet.

Die App vergleicht die Anfangszeit vom Timer mit der Anfangszeit vom EPG unter der Berücksichtigung der Vorlaufzeit vom Timer. Stimmen die Zeiten nicht überein, erscheint ein gelbes Warndreieck. Bei Programmänderung seitens der Sender kommt dieser Fall durchaus häufiger vor. Über die ausführliche Beschreibung (2) kann die neue Programmzeit ermittelt und der Timer ggf. korrigiert werden. 

**+++Warnung+++**: Die App verläßt sich auf die vom VDR intern erstellten id-Nummern. Wird der VDR neu gestartet, erstellt er die id-Nummern neu. In diesem Fall sollten die Timer über **Aktualisieren** neu eingelesen werden. Stimmen VDR-id und App-id nicht überein wird im ungünstigsten Fall der falsche Timer bearbeitet oder gelöscht. 