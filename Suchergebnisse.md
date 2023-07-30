Als Ergebnis einer Suche über Programm oder bei den Suchtimern erhält man eine neue Seite mit Informationen zu Kanal, Ereignis und Timer.
 
![](images/suchergebnisse.jpg)

Über das Timersymbol kann ein Timer neu angelegt oder bearbeitet werden. Das Timersymbol ändert seine Form und Farbe, je nachdem was das Plugin *epgsearch* zurückgeliefert hat. Als auswertbare Information erhält man nur, ob ein Timer existiert, die dazugehörigen Zeiten und den Kanal. Daraus versucht die App, den passenden Timer in der Timerliste zu finden. War die Suche erfolgreich, färbt sich das Timersymbol in voller Farbe ein (2,3) und läßt sich so direkt hier bearbeiten. Im negativen Fall wird nur ein einfaches Icon mit farbiger Kontur angezeigt (1). Es sollte aber ein passender Timer in der Timerliste zu finden sein. Gründe für diesen Fall sind oft  Verschiebungen bei den Startzeiten.

|Fall|Icon|Beschreibung|
| --- | --- | :-- |
|0|![](images/icon_timer.png)| Keinen Timer gefunden. |
|1|![](images/icon_timer_exists.png)| Es existiert ein Timer, aber die App konnte ihn nicht in der Timerliste finden. |
|2|![](images/icon_timer_inactive.png)| Aktiver Timer.|
|3|![](images/icon_timer_active.png)| Inaktiver Timer |
